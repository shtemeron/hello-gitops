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

## Environment and assumptions

**Environment:** local, no cloud account.

| Component | Version / detail |
|---|---|
| Host | Windows 11, Docker Desktop (WSL2) |
| Cluster | kind v0.33.0, cluster `hello`: one control-plane and one worker node, Kubernetes v1.36.4 (node image pinned by digest) |
| GitOps | Argo CD v3.6.7 (Helm chart 10.20.14) |
| Admission | Kyverno v1.20.0 (Helm chart 3.10.0) |
| CI and registry | GitHub Actions, GHCR |
| Signing | Cosign keyless with the public Sigstore services (Fulcio, Rekor) |

**Assumptions**

- The cluster has outbound internet access: nodes pull from GHCR, and Kyverno reaches GHCR and
  Sigstore to verify signatures.
- Both repositories and the image are public, so Argo CD and the nodes need no credentials.
- One cluster stands in for every environment; environments are separated by namespace
  (`hello-<env>`).
- One owner: any `ci.yaml` workflow on `main` in a `shtemeron` repository is a trusted signer.
- GitHub cannot reach the local cluster, so Argo CD polls Git instead of receiving a webhook.

**On AWS** the design stays the same; the pieces change:

| Here | On AWS |
|---|---|
| kind | EKS, managed node groups across availability zones |
| GHCR, public | ECR, private; nodes pull with their IAM role |
| Pipeline pushes with `GITHUB_TOKEN` | GitHub OIDC assumes an IAM role to push to ECR; no stored AWS keys |
| Kyverno reads a public registry | Kyverno reads ECR through IRSA or EKS Pod Identity |
| NodePort on `localhost:8080` | `ClusterIP` service behind the Gateway API (AWS Load Balancer Controller, ALB), TLS certificate from ACM |
| Keyless signing with public Sigstore | Keyless still works; regulated or offline setups sign with an AWS KMS key (`cosign sign --key awskms://...`) |

## Design decisions and rejected alternatives

### Delivery

| Decision | Rejected | Why |
|---|---|---|
| Two repositories: `hello-app` (code, CI) and `hello-gitops` (deploy config, policies) | One repository with path filters | Different write access: the pipeline bot can write only to `hello-gitops`, and application changes cannot touch the policies. Bot commits do not retrigger CI. Argo CD watches a repository that holds only desired state. |
| Pull-based deploy: the pipeline commits the digest, Argo CD applies it | Pipeline runs `helm upgrade` or `kubectl` | No cluster credentials in CI. Git is the audit log and `git revert` is the rollback. Argo CD reverts manual drift (`selfHeal`). |
| GitHub App token for the cross-repository commit | Personal access token; deploy key; `GITHUB_TOKEN` | A PAT belongs to a person and is long-lived. A deploy key never expires and cannot call the API. `GITHUB_TOKEN` cannot write to another repository. The App token lasts 1 hour and is limited to one repository and `contents: write`. |
| ApplicationSet with a Git directory generator over `apps/*/envs/*` | One Application per environment; list generator | A new environment or service is a new folder. There is no list to keep in sync. |
| App of apps with sync waves (projects, Kyverno, policies, ApplicationSet) | Installing Kyverno and the policies by hand | Everything except Argo CD itself comes from Git, in a fixed order: the policies exist before any application is deployed. |
| Deploy by digest only | Tags | A tag can be moved to a different image; a digest cannot. The chart refuses to render without a valid digest. |

### Build, scan and signing

| Decision | Rejected | Why |
|---|---|---|
| Scan before push | Scan after push, or registry scanning only | An image that fails the scan never reaches the registry. |
| Failure rule: CRITICAL or HIGH with a fix available | Fail on every severity; fail on unfixed vulnerabilities | Every failure must be actionable. A vulnerability without a fix would block all builds with nothing to do. Exceptions go in `.trivyignore` with a reason and an expiry date. |
| Sign after push | Sign before push | Cosign signs the registry digest and stores the signature in the registry, so the image must be there first. An image that is pushed but not signed is rejected by Kyverno. |
| Keyless signing (GitHub OIDC, Fulcio, Rekor) | Key pair stored as a secret | No key to store, rotate or leak. The signature names the workflow and branch that built the image, and every signature is in a public log. Trade-off: depends on Sigstore being reachable. |
| Trusted signer: `ci.yaml` on `main` in any `shtemeron` repository (regular expression) | One exact repository | A second service can be signed and admitted without changing the policy. |
| Go, static binary | Python | No interpreter in the image: 17 MB, fewer packages to patch. |
| `distroless/static:nonroot` | `scratch`; Alpine | `scratch` has no CA certificates or non-root user. Alpine has a shell and a package manager an attacker could use. |
| Port 80 as non-root through the `net.ipv4.ip_unprivileged_port_start=0` sysctl | `NET_BIND_SERVICE` capability; listening on 8080 | Keeps all capabilities dropped and is allowed by the `restricted` Pod Security Standard, while meeting the port 80 requirement. |

### Cluster and access

| Decision | Rejected | Why |
|---|---|---|
| kind | minikube; EKS | kind runs multi-node clusters from a config file kept in Git and starts in a minute. minikube is similar but heavier. EKS costs money and setup time and is not needed to show the design. |
| GHCR | A local registry container | Kyverno and the nodes need a registry they can reach over TLS. A local registry needs extra TLS or insecure-registry setup in kind and Kyverno. GHCR works with the pipeline's `GITHUB_TOKEN`. |
| NodePort mapped to `localhost:8080` | `kubectl port-forward`; Ingress or Gateway | Real cluster networking without a tunnel to keep open. An Ingress or Gateway controller adds a component whose images would have to be exempted from the image policies, for a single HTTP service. |

### Admission policies

| Decision | Rejected | Why |
|---|---|---|
| `ImageValidatingPolicy` and `ValidatingPolicy` (CEL) | Legacy `ClusterPolicy` | Kyverno 1.20 rejects new `ClusterPolicy` resources. |
| Opt-out scope: all namespaces except the system and platform ones | Opt-in by namespace label | A new namespace is covered by default; forgetting a label cannot disable the policy. |
| `failurePolicy: Fail` | `Ignore` | If Kyverno cannot verify, the pod is rejected instead of admitted unchecked. |
| Two policies: registry allow-list and signature | Signature only | The registry check runs offline, gives a clear message and also rejects Deployments and other controllers before any pod is created. |
| Pod Security `restricted` on every generated namespace | Policy checks for security context | Built into Kubernetes, no extra policy to maintain. |
| Rolled out in `Audit` first, then `Deny` | `Deny` from the start | Showed that the running workload passes before enforcement could block it. |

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

5. Check that everything is synced and the service answers:

   ```sh
   kubectl -n argocd get applications   # root, kyverno, kyverno-policies, hello-dev: Synced, Healthy
   curl http://localhost:8080/          # {"message":"hello world","commit":"<sha>"}
   ```

6. Check the admission policies. Each test pod meets the `restricted` Pod Security Standard, so
   only its image can cause the rejection:

   ```sh
   kubectl apply -f tests/admission/
   ```

   | Test pod | Image | Expected rejection |
   |---|---|---|
   | `unsigned` | `ghcr.io/shtemeron/hello-app:test-unsigned` | `verify-image-signature`: no signatures found |
   | `other-signer` | `ghcr.io/shtemeron/hello-app:test-other-signer`, signed with a different key | `verify-image-signature`: no matching attestations |
   | `other-registry` | `nginx:1.29` | `restrict-image-registries` and `verify-image-signature` |

7. Verify the deployed image's signature (requires Cosign). The digest is in
   `apps/hello/envs/dev/values.yaml`:

   ```sh
   cosign verify ghcr.io/shtemeron/hello-app@<digest> \
     --certificate-identity https://github.com/shtemeron/hello-app/.github/workflows/ci.yaml@refs/heads/main \
     --certificate-oidc-issuer https://token.actions.githubusercontent.com
   ```

### Running the pipeline in another account

The steps above use the published image. To run the pipeline yourself, fork both repositories,
replace `shtemeron` in `hello-app/.github/workflows/ci.yaml` and in this repository's `argocd/`,
`bootstrap/`, `charts/hello/values.yaml`, `policies/` and `tests/admission/`, then set up the deploy
credentials once:

1. Create a GitHub App (**Settings → Developer settings → GitHub Apps → New GitHub App**) with
   webhooks disabled and the single repository permission **Contents: Read and write**.
2. Generate a private key for the App and install the App on the gitops repository only.
3. In the app repository (**Settings → Secrets and variables → Actions**), add the variable
   `GITOPS_APP_CLIENT_ID` (the App's client ID) and the secret `GITOPS_APP_PRIVATE_KEY` (the
   contents of the `.pem` file). Then delete the local `.pem` file.
4. Push to `main`. After the first run, make the `hello-app` package in GHCR public so the cluster
   can pull it without credentials.

## What was left out, and what production would add

**Left out within the time box**

- Only a `dev` environment; no staging or production, and no promotion between them.
- No SBOM, vulnerability-scan or build-provenance attestations; only the image signature is
  verified.
- No automatic smoke test after Argo CD syncs (for example a PostSync hook).
- No branch protection on `main` in either repository.
- No monitoring, alerting or notifications.

**What production would add**

| Area | Here | Production |
|---|---|---|
| Promotion | Pipeline deploys to dev directly | dev updated automatically; staging and production by a pull request to the gitops repository that promotes the same digest, with required review (CODEOWNERS) |
| Repository rules | None | Rulesets on `main` in both repositories: pull request, passing checks and review required; signed commits |
| Signer identity | Any `ci.yaml` on `main` in the account | A reusable signing workflow owned by the platform team; the policy trusts only that workflow's identity |
| Supply chain | Signature only | SBOM (Syft) and Trivy results attached with `cosign attest`, SLSA build provenance, and Kyverno policies that require them |
| Image publishing | Pushed to the release repository, then signed | Push to a staging repository, scan and sign there, then copy the signed digest to the repository clusters pull from |
| Sigstore | Public Fulcio and Rekor | Public Sigstore is fine for most; air-gapped or regulated setups use a private Sigstore or a KMS key |
| Platform images | Argo CD, Kyverno and system images are excluded from the policies | Mirror and sign them in our own registry, so the policies can cover their namespaces too |
| Argo CD access | Self-signed certificate, `admin` password, port-forward | Certificate from a real CA behind the Gateway, SSO through OIDC, admin account disabled, RBAC per AppProject |
| Argo CD operation | Installed by hand with Helm, polls Git | Manages its own installation from Git, receives GitHub webhooks, runs in HA mode, sends notifications |
| Kyverno availability | One replica each | Three admission controller replicas with a PodDisruptionBudget. With `failurePolicy: Fail`, a Kyverno outage blocks every new pod |
| Application exposure | NodePort, plain HTTP | `ClusterIP` service behind the Gateway API, TLS certificate from cert-manager or ACM; mTLS between services through a service mesh if required |
| Workload | One replica | At least two replicas, PodDisruptionBudget, autoscaling, default-deny NetworkPolicies, ResourceQuota per namespace |
| Secrets | None needed in the cluster | External Secrets Operator with AWS Secrets Manager or Vault |
| Observability | `kubectl` and logs | Metrics, log aggregation and alerts on failed syncs and rejected pods (Kyverno policy reports) |

## Evidence

[docs/evidence/README.md](docs/evidence/README.md) shows, for one image built from one commit:

1. A successful pipeline run.
2. `cosign verify` output for the image.
3. The signed image running in `hello-dev`.
4. An unsigned image, an image signed by someone else and an image from another registry, each
   rejected by the cluster.

## AI notes

[AI_NOTES.md](AI_NOTES.md): the tools used, AI use per part, the main prompts, what the AI got
wrong and how it was fixed, and what I decided.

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
