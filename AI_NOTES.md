# AI notes

How AI was used to build this solution, what it got wrong, and what I decided.

## Tools and models

| Tool | Model | Used for |
|---|---|---|
| Claude Code (VS Code extension) | Claude Opus 5.5 | Design discussion, writing code and configuration, running local checks, drafting documentation |

The AI ran commands on my machine (builds, linters, `kubectl` dry-runs) with my approval for each
action. I ran the cluster bootstrap, the pushes, the GitHub setup and every evidence command
myself.

## How I worked with it

1. **Design first, code second.** The first session was a technical discussion with no code: the
   options for each part, best practice versus the shortcut, and what production would use. I
   agreed on the design before any file was written.
2. **One step at a time.** Each part (cluster, image, pipeline, chart, Argo CD, policies) was
   written, checked locally, pushed by me and verified on the cluster before the next began.
3. **Nothing taken on trust.** Every step was verified before the next one began:
   - **In the pipeline, on every run:** gofmt, `go vet`, `go test -race`, hadolint, a smoke test
     of the built image, a Trivy scan, and `cosign verify` right after signing.
   - **Before each commit:** server-side dry-runs (`kubectl apply --dry-run=server`), `helm lint`,
     `actionlint` and `docker build --check`.
   - **On the cluster:** policies rolled out in `Audit` and checked in the policy reports before
     `Deny`; three negative admission tests; the pod's image digest compared with Git;
     `cosign verify` on the running image; `curl` returning the source commit.
4. **I wrote the evidence myself.** The AI gave me the verification steps; I ran them, read the
   output and wrote [docs/evidence](docs/evidence/README.md). The AI only reformatted it at the
   end, using my output.

## AI use per part

| Part | AI did | I did |
|---|---|---|
| Hello service and Dockerfile | Wrote the Go service, tests and multi-stage Dockerfile; checked them with `docker build --check` and hadolint | Chose Go over Python after comparing image size and attack surface; required a stage named `builder`; checked the image runs as non-root with no shell |
| Pipeline | Wrote `ci.yaml`: jobs, failure rules, SHA-pinned actions, least-privilege permissions; checked it with `actionlint` | Chose GitHub Actions and GHCR; created the GitHub App, its key, the secret and the variable; ran and checked the pipeline |
| Helm chart | Wrote the chart with digest-only images and restricted security defaults | Required NodePort access instead of port-forward |
| Argo CD and ApplicationSet | Wrote the app of apps, AppProjects, sync waves and the ApplicationSet | Installed Argo CD, bootstrapped the root app, found it OutOfSync, verified what was wrong and how to fix it |
| Kyverno policies | Wrote the two policies and the PSS-compliant test pods | Rolled them out in `Audit` first, checked the reports, then switched to `Deny`; built and pushed the unsigned and other-signer test images |
| Documentation | Drafted the READMEs | Reviewed and approved every section; demanded only relevant technical information |

## Main prompts (summary)

**Planning.** I opened with the full assignment and my constraints: a local cluster, a public
repository in my GitHub account and GitHub Actions. I asked for a best-practice design in which
every shortcut is paired with what production should use, and for a comparison of AWS with a
local cluster. This set the structure of the README's design and production sections.

**Challenging the proposal.** I did not accept the first design as is. I questioned the two
repositories, since GitHub Actions can trigger on a single directory, and asked for a comparison
with one repository using the gitops-project reference. I asked why GHCR rather than a local
registry container, and why kind rather than minikube. I started from Python and asked for a
comparison with Go for a minimal, non-root image. Each answer had to name the alternatives and
the trade-off before I decided.

**Security reasoning.** When the deploy step needed to write to the GitOps repository, I asked
what was wrong with the `GITHUB_TOKEN` approach we had used. That led to a GitHub App with a
short-lived token limited to one repository. I followed the same approach for signing after the
push and Kyverno's dependency on the internet, and mapped the assignment's
self-signed-certificate example to my setup: the service is plain HTTP, but the Argo CD UI and
the Kyverno webhook use self-signed certificates.

**Verification.** I asked for proof from the running system instead of claims: negative
admission tests, each rejected for the intended reason, and verification steps for every
evidence item, which I ran and documented myself.

## What the AI got wrong, and how it was found and fixed

| # | Mistake | How it was found | Fix |
|---|---|---|---|
| 1 | Wrote the signature policy as a legacy `ClusterPolicy` (`verifyImages`) | Server-side dry-run before committing: Kyverno 1.20 rejects new `ClusterPolicy` resources | Rewrote both policies as `ImageValidatingPolicy` and `ValidatingPolicy` (CEL) and tested them in a temporary namespace |
| 2 | Root application stayed OutOfSync | I saw it in `kubectl get applications` after bootstrap | Argo CD 3.6 adds finalizers to Applications at runtime; added `ignoreDifferences` for `/metadata/finalizers` with `RespectIgnoreDifferences` |
| 3 | Suggested `cosign sign --tlog-upload=false` for a test image | The command failed when I ran it: Cosign v3 removed the flag from the default signing configuration | Dropped the flag. The test key is a throwaway, and a key-based Rekor entry holds no personal data |
| 4 | Described an outdated location for the GitHub App private key | I could not find it on the page described and sent screenshots | The key is now under **Credentials → Key pairs** |
| 5 | First "other registry" test used a plain `nginx` pod | It was rejected by Pod Security, not Kyverno, so it proved nothing about the policy | Wrote test pods that meet the `restricted` standard, so only the image can be rejected |
| 6 | Reported the app pod missing after a restart | It checked too soon; the new pod was already being created | Waited for the rollout before checking |
| 7 | Used a wrong `actionlint` flag | The command failed | Used the correct flag |

The lesson: the AI's knowledge lags behind fast-moving tools (Kyverno 1.20, Argo CD 3.6,
Cosign v3, the GitHub UI). Most of these were caught by running them, not by reading them.

## What I decided

- **Local kind cluster, public GitHub repositories and GitHub Actions**, stated at the start.
- **Two repositories.** I first challenged this, since one repository with path filters could
  work. I accepted two for the separate write access: the pipeline bot can write only to the
  gitops repository, and application code cannot change the policies.
- **Go instead of Python**, after comparing a static binary on distroless with a Python
  interpreter image.
- **GHCR and kind**, after asking about a local registry and minikube.
- **NodePort on `localhost:8080`** instead of port-forward.
- **GitHub App** for the cross-repository commit, after asking what was wrong with `GITHUB_TOKEN`.
- **Names:** cluster `hello`, namespace `hello-dev`, build stage `builder`.
- **Policy rollout in `Audit` before `Deny`.**
- **Evidence collected at the end and written by me.**
- **Documentation:** only relevant technical information.
