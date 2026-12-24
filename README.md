# hello-gitops

GitOps repository for the `hello` service: the Helm chart, per-environment values,
the Argo CD ApplicationSet and the Kyverno policies. Argo CD watches this repository
and makes the cluster match it.

The application source code and CI pipeline are in
[shtemeron/hello-app](https://github.com/shtemeron/hello-app).

## Local cluster

Requires Docker Desktop and kind.

```sh
kind create cluster --config cluster/kind-config.yaml
kubectl get nodes
```
