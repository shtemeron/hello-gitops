# Evidence

All evidence comes from real runs on the local kind cluster (Kubernetes v1.36.4, Argo CD v3.6.7,
Kyverno v1.20.0) and refers to one image:

| | |
|---|---|
| Source commit | [`shtemeron/hello-app@c959de9`](https://github.com/shtemeron/hello-app/commit/c959de952c8c3b153b87270ad4eaa56d2621028a) |
| Pipeline run | [ci #51603523631](https://github.com/shtemeron/hello-app/actions/runs/51603523631) |
| Image | `ghcr.io/shtemeron/hello-app@sha256:8ee94680a705b0bcfcc080bc9526a34d26f44aee2aaffae942619b0e9f7ccef3` |
| GitOps commit | [`shtemeron/hello-gitops@f64f914`](https://github.com/shtemeron/hello-gitops/commit/f64f914916dac76eb67941ca7944767b04ed1a0c), by `shtemeron-gitops-deployer[bot]` |

| # | Required evidence | Section |
|---|---|---|
| 1 | A successful pipeline run | [1. Successful pipeline run](#1-successful-pipeline-run) |
| 2 | `cosign verify` output for the image | [2. cosign verify](#2-cosign-verify-output-for-the-image) |
| 3 | The signed image running in dev | [3. Signed image running in dev](#3-the-signed-image-running-in-dev) |
| 4 | An unsigned image rejected by the cluster | [4. Rejected images](#4-images-rejected-by-the-cluster) |

## 1. Successful pipeline run

All three jobs passed: tests; build → smoke test → Trivy scan → push → sign → verify; and the
GitOps commit to hello-gitops. Full logs:
[ci #51603523631](https://github.com/shtemeron/hello-app/actions/runs/51603523631).

```
$ gh run view 51603523631 -R shtemeron/hello-app

✓ main ci · 51603523631
Triggered via push about 1 hour ago

JOBS
✓ test in 21s (ID 159497888197)
✓ build-scan-push-sign in 1m18s (ID 159498139447)
✓ deploy-dev in 9s (ID 159498943679)

ARTIFACTS
shtemeron~hello-app~TM7F19.dockerbuild
```

## 2. `cosign verify` output for the image

The image is taken from the running pod (`imageID` is the digest the node actually pulled) and
verified against the pipeline's identity: the `ci.yaml` workflow on `main`, issued by GitHub
Actions OIDC.

```
$ kubectl -n hello-dev get pods -l app.kubernetes.io/name=hello \
    -o jsonpath="{.items[0].status.containerStatuses[0].imageID}"
ghcr.io/shtemeron/hello-app@sha256:8ee94680a705b0bcfcc080bc9526a34d26f44aee2aaffae942619b0e9f7ccef3
```

```
$ cosign verify \
    --certificate-identity "https://github.com/shtemeron/hello-app/.github/workflows/ci.yaml@refs/heads/main" \
    --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
    ghcr.io/shtemeron/hello-app@sha256:8ee94680a705b0bcfcc080bc9526a34d26f44aee2aaffae942619b0e9f7ccef3

Verification for ghcr.io/shtemeron/hello-app@sha256:8ee94680a705b0bcfcc080bc9526a34d26f44aee2aaffae942619b0e9f7ccef3 --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates

[{"critical":{"identity":{"docker-reference":"ghcr.io/shtemeron/hello-app@sha256:8ee94680a705b0bcfcc080bc9526a34d26f44aee2aaffae942619b0e9f7ccef3"},"image":{"docker-manifest-digest":"sha256:8ee94680a705b0bcfcc080bc9526a34d26f44aee2aaffae942619b0e9f7ccef3"},"type":"https://sigstore.dev/cosign/sign/v1"},"optional":{}}]
```

## 3. The signed image running in dev

Argo CD has synced every application from Git:

```
$ kubectl -n argocd get applications
NAME               SYNC STATUS   HEALTH STATUS
hello-dev          Synced        Healthy
kyverno            Synced        Healthy
kyverno-policies   Synced        Healthy
root               Synced        Healthy
```

The verified image from section 2 runs in `hello-dev`:

```
$ kubectl -n hello-dev get pods
NAME                     READY   STATUS    RESTARTS   AGE
hello-77756ff577-4cnk7   1/1     Running   0          53m
```

Kyverno's policy reports: the pod, its ReplicaSets and the Deployment pass both policies
(`verify-image-signature` and `restrict-image-registries`). The pod was created after the policies
were switched to Enforce, so it passed admission under enforcement.

```
$ kubectl -n hello-dev get policyreports
NAME                                   KIND         NAME                     PASS   FAIL   WARN   ERROR   SKIP   AGE
4665c7d6-1ce9-4517-b650-b4d4159f849d   ReplicaSet   hello-77756ff577         2      0      0      0       0      93m
5881b670-a4e3-4122-ae48-b160a6ab4fcc   Deployment   hello                    2      0      0      0       0      93m
9917a533-1bb0-4219-972c-6317f62e8c21   ReplicaSet   hello-7bc665c7b7         2      0      0      0       0      92m
c5466c3a-d70f-470b-8051-909b85e235ff   Pod          hello-77756ff577-4cnk7   2      0      0      0       0      52m
```

The service answers through the NodePort (`localhost:8080` → NodePort 30080 → Service → pod) with
the commit it was built from, the same as the source commit at the top:

```
$ curl http://localhost:8080/
{"commit":"c959de952c8c3b153b87270ad4eaa56d2621028a","message":"hello world"}
```

## 4. Images rejected by the cluster

The test pods are in [tests/admission/](../../tests/admission/). Each one meets the restricted Pod
Security Standard, so the image is the only reason for rejection. They were applied for real, not
as a dry run.

| Test pod | Image | Rejected by | Reason |
|---|---|---|---|
| `unsigned` | `ghcr.io/shtemeron/hello-app:test-unsigned`, pushed without a signature | `verify-image-signature` | no signatures found |
| `other-signer` | `ghcr.io/shtemeron/hello-app:test-other-signer`, signed with a throwaway Cosign key, not by the pipeline | `verify-image-signature` | the signature does not match the pipeline's certificate |
| `other-registry` | `nginx:1.29` from Docker Hub | `restrict-image-registries` and `verify-image-signature` | wrong registry; not signed |

### Unsigned image

```
$ kubectl apply -f tests/admission/unsigned.yaml
Error from server: error when creating "tests/admission/unsigned.yaml": admission webhook "ivpol.validate.kyverno.svc-fail" denied the request: Policy verify-image-signature failed: image is not signed by the shtemeron CI pipeline on main; verification details: image "ghcr.io/shtemeron/hello-app:test-unsigned@sha256:a89b52b6033bdf8de3ad521372ceb0eab340b80c848de0bf8e6ecef70b889e5e", attestor "pipeline": failed to verify cosign signatures: no signatures found
```

### Image signed by someone else

```
$ kubectl apply -f tests/admission/other-signer.yaml
Error from server: error when creating "tests/admission/other-signer.yaml": admission webhook "ivpol.validate.kyverno.svc-fail" denied the request: Policy verify-image-signature failed: image is not signed by the shtemeron CI pipeline on main; verification details: image "ghcr.io/shtemeron/hello-app:test-other-signer@sha256:729f1519b9b7cbba84d86dba39dbda96272b1886e7eff8e52538b864636e728b", attestor "pipeline": failed to verify cosign signatures: no matching attestations: failed to verify log inclusion: transparency log certificate does not match
```

### Image from another registry

```
$ kubectl apply -f tests/admission/other-registry.yaml
Error from server: error when creating "tests/admission/other-registry.yaml": admission webhook "vpol.validate.kyverno.svc-fail" denied the request: Policy restrict-image-registries failed: images must come from ghcr.io/shtemeron/, got: docker.io/nginx:1.29@sha256:1881968aff6f7cdcc4b888c00a11f4ce241ad7ec957e0cb4a9e19e93a3ff87ea
```

### Nothing was created

After the three attempts, only the signed pod is running:

```
$ kubectl -n hello-dev get pods
NAME                     READY   STATUS    RESTARTS   AGE
hello-77756ff577-4cnk7   1/1     Running   0          47m
```

### Kyverno's own record

Kyverno records every blocked request as a `PolicyViolation` event. The latest test round below
shows that `nginx` was blocked by **both** policies independently: the registry rule and the
signature rule. (`kubectl` only prints the first denial it receives.)

```
$ kubectl get events -A --field-selector reason=PolicyViolation --sort-by=.lastTimestamp
NAMESPACE   LAST SEEN   TYPE      REASON            OBJECT                                         MESSAGE
default     3m47s       Warning   PolicyViolation   imagevalidatingpolicy/verify-image-signature   Pod hello-dev/unsigned: [verify-image-signature] fail (blocked); image is not signed by the shtemeron CI pipeline on main; verification details: image "ghcr.io/shtemeron/hello-app:test-unsigned@sha256:a89b52b6033bdf8de3ad521372ceb0eab340b80c848de0bf8e6ecef70b889e5e", attestor "pipeline": failed to verify cosign signatures: no signatures found
default     2m48s       Warning   PolicyViolation   imagevalidatingpolicy/verify-image-signature   Pod hello-dev/other-signer: [verify-image-signature] fail (blocked); image is not signed by the shtemeron CI pipeline on main; verification details: image "ghcr.io/shtemeron/hello-app:test-other-signer@sha256:729f1519b9b7cbba84d86dba39dbda96272b1886e7eff8e52538b864636e728b", attestor "pipeline": failed to verify cosign signatures: no matching attestations: failed to verify log inclusion: transparency log certificate does not match
default     2m8s        Warning   PolicyViolation   validatingpolicy/restrict-image-registries     Pod hello-dev/other-registry: [validation] fail (blocked); images must come from ghcr.io/shtemeron/, got: docker.io/nginx:1.29@sha256:1881968aff6f7cdcc4b888c00a11f4ce241ad7ec957e0cb4a9e19e93a3ff87ea
default     2m5s        Warning   PolicyViolation   imagevalidatingpolicy/verify-image-signature   Pod hello-dev/other-registry: [verify-image-signature] fail (blocked); image is not signed by the shtemeron CI pipeline on main; verification details: image "docker.io/nginx:1.29@sha256:1881968aff6f7cdcc4b888c00a11f4ce241ad7ec957e0cb4a9e19e93a3ff87ea", attestor "pipeline": failed to verify cosign signatures: no signatures found
```
