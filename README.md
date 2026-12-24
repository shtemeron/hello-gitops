# hello-gitops

GitOps repository for the `hello` service: the Helm chart, per-environment values,
the Argo CD ApplicationSet and the Kyverno policies. Argo CD watches this repository
and makes the cluster match it.

The application source code and CI pipeline are in
[shtemeron/hello-app](https://github.com/shtemeron/hello-app).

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
| `argocd/platform/` | Platform Applications, ordered by sync wave: Kyverno (wave 0) |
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

## Chart security defaults

- Image by digest only: rendering fails if `image.digest` is missing or not `sha256:<64 hex>`.
- Non-root UID 65532, `readOnlyRootFilesystem`, all capabilities dropped, no privilege escalation,
  `RuntimeDefault` seccomp, no service account token.
- Port 80 without `NET_BIND_SERVICE`: the pod sets the safe sysctl
  `net.ipv4.ip_unprivileged_port_start=0`.
- Liveness and readiness probes on `/healthz`; CPU and memory requests and limits.
