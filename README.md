# hello-gitops

GitOps repository for the `hello` service: the Helm chart, per-environment values,
the Argo CD ApplicationSet and the Kyverno policies. Argo CD watches this repository
and makes the cluster match it.

The application source code and CI pipeline are in
[shtemeron/hello-app](https://github.com/shtemeron/hello-app).

## Flow from commit to pod

```mermaid
flowchart LR
    A[Push to main<br>hello-app] --> B[test]
    B --> C[build +<br>smoke test]
    C --> D[Trivy scan]
    D --> E[push to GHCR]
    E --> F[cosign sign<br>keyless]
    F --> G[deploy-dev:<br>commit digest to<br>hello-gitops]
    G --> H[Argo CD sync]
    H --> I[Kyverno admission]
    I --> J[Pod running<br>in hello-dev]
```

1. **Commit.** A push to `main` in [hello-app](https://github.com/shtemeron/hello-app) starts the
   pipeline. A pull request runs only the tests; nothing is built, signed or deployed.
2. **Test.** `gofmt`, `go vet`, `go test -race` and hadolint.
3. **Build and smoke test.** The image is built into the runner's Docker, not pushed yet. A smoke
   test checks that it runs as UID 65532, that `/` returns the commit and that `/healthz` answers.
4. **Scan.** Trivy fails the run on any CRITICAL or HIGH vulnerability that has a fix. The scan
   runs before the push, so a failing image never reaches the registry.
5. **Push.** The image goes to `ghcr.io/shtemeron/hello-app:<commit>`, and the pipeline records
   its digest. From here on everything refers to the digest, never the tag.
6. **Sign.** Cosign signs the digest keyless. GitHub OIDC proves the identity
   `…/hello-app/.github/workflows/ci.yaml@refs/heads/main`, Fulcio issues a short-lived
   certificate for it, the signature is stored next to the image in GHCR, and the entry is logged
   in the Rekor transparency log. The pipeline then runs `cosign verify` on its own signature.
7. **Deploy to dev.** The pipeline writes the digest and commit to
   `apps/hello/envs/dev/values.yaml` in this repository and commits as a GitHub App bot. The
   token lasts 1 hour and can only write to `hello-gitops`. The pipeline has no cluster
   credentials.
8. **Sync.** Argo CD notices the commit (it polls about every 3 minutes). The `services`
   ApplicationSet has generated the `hello-dev` Application from the folder name; it renders
   `charts/hello` with the dev values into a Deployment that references the image by digest.
9. **Admission.** Each new pod passes Pod Security (`restricted`) and then two Kyverno policies:
   the image must come from `ghcr.io/shtemeron/`, and it must carry a Rekor-logged keyless
   signature from `ci.yaml` on `main`. If either check fails, the pod is rejected and the
   previous version keeps running.
10. **Running.** The pod serves on port 80 in `hello-dev`, reachable at `http://localhost:8080`
    (kind port mapping → NodePort 30080 → pod port 80). The response includes the commit, which
    ties the running pod back to step 1.

The digest connects every step: Trivy scanned it, Cosign signed it, the pipeline wrote it to Git,
Kyverno verified it, and the pod runs it.

## How to run

Requires Docker Desktop, kind, kubectl and Helm.

1. Create the cluster (Kubernetes v1.36.4; `localhost:8080` is mapped to NodePort 30080):

   ```sh
   kind create cluster --config cluster/kind-config.yaml
   ```

2. Install Argo CD. This and the next step are the only manual installs; everything
   else is synced from this repository.

   ```sh
   helm repo add argo https://argoproj.github.io/argo-helm
   helm install argocd argo/argo-cd --version 10.20.14 \
     -n argocd --create-namespace -f bootstrap/argocd-values.yaml
   ```

3. Apply the root application (app of apps over `argocd/`):

   ```sh
   kubectl apply -f bootstrap/root-app.yaml
   ```

4. Open the Argo CD UI at https://localhost:8443 (user `admin`):

   ```sh
   kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
   kubectl -n argocd port-forward svc/argocd-server 8443:443
   ```

## Repository layout

| Path | Purpose |
|---|---|
| `cluster/` | kind cluster definition |
| `bootstrap/` | Argo CD Helm values and the root application |
| `argocd/projects/` | AppProjects: `platform` (cluster-wide components) and `hello` (team, limited to its `hello-<env>` namespaces, e.g. `hello-dev`) |
| `argocd/platform/` | Platform Applications, ordered by sync wave: Kyverno (wave 0), Kyverno policies (wave 1) |
| `policies/` | Kyverno admission policies (see below) |
| `argocd/applicationsets/` | `services` ApplicationSet (wave 2): one Application per `apps/<service>/envs/<env>` folder |
| `charts/hello/` | Helm chart: Deployment by image digest, Service, ServiceAccount |
| `apps/hello/envs/dev/` | dev values: image digest and commit (written by the pipeline), NodePort 30080 |

## How environments and services are added

The `services` ApplicationSet uses a Git directory generator over `apps/*/envs/*`:

| Folder | Application | Chart | Namespace | AppProject |
|---|---|---|---|---|
| `apps/hello/envs/dev` | `hello-dev` | `charts/hello` | `hello-dev` | `hello` |

- **New environment:** add `apps/hello/envs/<env>/values.yaml`.
- **New service:** add `charts/<service>/` and `apps/<service>/envs/<env>/values.yaml`, plus an
  AppProject named after the service (the team's onboarding step, which sets its allowed namespaces).

Every generated namespace enforces the `restricted` Pod Security Standard.

## Admission policies

Kyverno 1.20 accepts only the CEL-based `policies.kyverno.io` types; the legacy `ClusterPolicy`
is rejected at creation.

| Policy | Type | Rule |
|---|---|---|
| [verify-image-signature](policies/verify-image-signature.yaml) | `ImageValidatingPolicy` | Every image must have a Cosign keyless signature from a GitHub Actions workflow `ci.yaml` on `main` in a `shtemeron` repository (issuer `token.actions.githubusercontent.com`), recorded in Rekor. Tags are pinned to the verified digest. |
| [restrict-image-registries](policies/restrict-image-registries.yaml) | `ValidatingPolicy` | Every image must come from `ghcr.io/shtemeron/`. Offline and fast; also checked on Deployments, Jobs and other controllers. |

- **Scope:** all namespaces except `kube-system`, `kube-public`, `kube-node-lease`,
  `local-path-storage`, `argocd` and `kyverno`. A new namespace is covered by default.
- **Failure mode:** `failurePolicy: Fail`. If Kyverno cannot reach the registry or Sigstore,
  pods are rejected rather than admitted unchecked.

## Chart security defaults

- Image by digest only: rendering fails if `image.digest` is missing or not `sha256:<64 hex>`.
- Non-root UID 65532, `readOnlyRootFilesystem`, all capabilities dropped, no privilege escalation,
  `RuntimeDefault` seccomp, no service account token.
- Port 80 without `NET_BIND_SERVICE`: the pod sets the safe sysctl
  `net.ipv4.ip_unprivileged_port_start=0`.
- Liveness and readiness probes on `/healthz`; CPU and memory requests and limits.
