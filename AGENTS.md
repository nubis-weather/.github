# Nubis Weather shared workflows

The workflows here run against the **caller's checkout**. Publishing jobs return a digest; a separate job in the caller's workflow signs that digest, so the signing certificate names the service, chart or GitOps workflow. The composite action [`tag-artifact`](actions/tag-artifact/action.yaml) runs as a step of that job.

| Reusable workflow | What it does | Outputs | Permissions on the calling job |
|---|---|---|---|
| [`build-push-image.yaml`](.github/workflows/build-push-image.yaml) | Publishes a multi-platform image tagged `main` and `main-<full commit SHA>`, or, given a `version`, tagged `X.Y.Z` only, refusing a version that is already published. Uses the Dockerfile's last commit time for the build timestamp. Passes the commit SHA as the `REVISION` build arg. | `digest`: published image index digest | `contents: read`, `packages: write` |
| [`package-push-chart.yaml`](.github/workflows/package-push-chart.yaml) | Packages one Helm chart and pushes it to GHCR at the requested version. | `digest`: chart manifest digest | `contents: read`, `packages: write` |
| [`push-artifact.yaml`](.github/workflows/push-artifact.yaml) | Pushes a directory, without `promotions/` and `.github/` at its root, as an OCI artifact to `tag`, a tag unique to the commit. Pushes nothing when the directory matches the artifact at `diff-tag`, or when a rerun finds `tag` with the same content; refuses to overwrite `tag` with other content. Moves no other tag. Fails on any branch but `main`, and when `main` has a later change outside those two directories. | `pushed`: `'true'` or `'false'`; `digest`: new or unchanged artifact digest; `outstanding`: `'false'` when the calling workflow signed the digest with `environment=<diff-tag>` and `diff-tag` points at it, `'true'` otherwise | `contents: read`, `packages: write` |
| [`check-promotion.yaml`](.github/workflows/check-promotion.yaml) | On a pull request that changes `promotions/`: checks that it changes one environment's pin and nothing else, verifies that the previous environment's workflow signed the pinned digest, and comments the diff of the two artifacts. Passes on any other pull request and on a push. | None | `contents: read`, `packages: read`, `pull-requests: write` |
| [`request-promotion.yaml`](.github/workflows/request-promotion.yaml) | Opens or updates the pull request that pins the digest of the previous environment's tag, on the branch `promote-<environment>`. Closes it when that digest is already pinned, was promoted to the environment before, or is not newer than the pinned one. | None | `contents: read`, `packages: read` |
| [`verify-promotion.yaml`](.github/workflows/verify-promotion.yaml) | Reads the environment's pin at the head of `main`, verifies its signature as the check does, and finds the pull request that set it. Signs and tags nothing. Fails on any branch but `main`. | `digest`: the pinned digest, empty when there is no pin; `request`: URL of the merged pull request; `approved-by`: logins separated by a space, or `none`; `replaces`: the digest the environment's tag points at, or `none`; `outstanding`: `'false'` when the calling workflow signed the digest for the request and the tag points at it, `'true'` otherwise, empty when there is no pin | `contents: read`, `packages: read`, `pull-requests: read` |
| [`validate.yaml`](.github/workflows/validate.yaml) | Lints Actions workflows, builds images without pushing, validates Helm charts, and validates every Kubernetes manifest and kustomize overlay in the repository: the kinds asked for, as parallel steps of one job. | None | `contents: read` |

| Composite action | What it does | Permissions on the calling job |
|---|---|---|
| [`tag-artifact`](actions/tag-artifact/action.yaml) | Verifies that the calling workflow signed the digest, for the given `request` when set, then points each `tags` tag at it. Checks out `main` into the workspace. The job must have installed cosign and logged in to GHCR, as it does to sign. | `contents: read`, `packages: write` |

Grant `id-token: write` and `packages: write` to the caller's job that signs. It logs in to GHCR on its own job token.

Run the job that signs and tags a GitOps artifact only when `outstanding` is `'true'`: a job with nothing to do would still take a place in the queue of its digest, where a third job cancels the waiting one. An `outstanding` that could not be read is `'true'`, so the job verifies again before it signs. The jobs that call `request-promotion.yaml` run also when that job was skipped, and need an `if` that says so.

These workflows publish to and log in to GHCR only; `image` and `registry` overrides must stay on `ghcr.io`.

This repository is released on `vX.Y.Z` tags. Callers pin a release by its full commit SHA, with the tag as a comment, and Dependabot bumps the pins with the other actions.

## Inputs

- **Image:** `image` is the untagged image name (empty defaults to `ghcr.io/${{ github.repository }}`). `context` is the build context (default `.`); `dockerfile` is relative to the repository root (default `Dockerfile`). `platforms` defaults to `linux/amd64,linux/arm64`. `version`, `MAJOR.MINOR.PATCH` without `v`, publishes a release instead of `main`.
- **Chart:** `path` is the chart directory. `version` must be numeric `MAJOR.MINOR.PATCH`, without `v`. Both are required. `registry` defaults to `oci://ghcr.io/${{ github.repository_owner }}/charts`; Helm appends the chart name.
- **Push artifact:** `path` is the directory to package using Flux's default exclusions. `repository` is the lowercase OCI repository, without `oci://`, tag or digest. `tag` is the tag to push to: `main-<full commit SHA>`. All three are required. `diff-tag`, for example `dev`, is the environment tag to compare with, the one the caller then moves.
- **Tag artifact:** `repository` and `digest` are required. The digest must carry a signature whose certificate names the calling workflow at the calling ref, as the caller makes it in the same job. With `request`, a pull request URL, that signature must carry the annotation `request=<url>`, and each of `tags` must be an environment that `main` pins to the digest. With `commit`, the commit the artifact was built from, the job fails when `main` has a later change outside `promotions/` and `.github/`; set it for a tag that has no pin, such as `dev`. `tags`, one per line, are moved to the digest, for example `dev` or `production`.
- **Check promotion:** no inputs. It fails on events other than `pull_request` and `push`.
- **Request promotion:** `environment` is required, `staging` or `production`. `labels`, one per line, go on the pull request. The secrets `AGENT_APP_CLIENT_ID` and `AGENT_APP_PRIVATE_KEY` are required: the GitHub App that opens the pull request, with write access to contents and pull requests.
- **Verify promotion:** `environment` is required, `staging` or `production`. Skip the jobs that follow when the `digest` output is empty.
- **Validate:** `kind` is required: one kind, or several, one per line, to run them in one job. `actions` runs arbitre with its default profile over the repository's workflows, composite actions and Dependabot configuration: among its rules, every job with steps needs `timeout-minutes`, every workflow that an event starts a `concurrency` group, and every Dependabot update a `cooldown`. `image` builds for `linux/amd64,linux/arm64` without pushing and accepts the same `context` and `dockerfile` inputs as the publisher. `chart` runs `helm lint` and validates `helm template --include-crds` output against the `ecosystem` schema set; it requires `paths`, one chart directory per line, and optional `values` is a single values file relative to the repository root, passed to both lint and template for each directory. `manifests` runs the Flux Schema validate action over the whole repository: it finds every kustomize overlay and standalone manifest, renders the overlays and validates everything; it takes no `paths`.

An environment's pin is `promotions/<environment>.yaml` in the calling repository, the one line `artifact: ghcr.io/<repository>@sha256:<digest>`. The digest must be signed on `main`, by `push-dev.yaml` for `staging` and by `promote-staging.yaml` for `production`.

The required check context is `<caller job> / validate`, for example `lint / validate` or `promotion / validate`. This repository's [`lint.yaml`](.github/workflows/lint.yaml) uses `kind: actions` on pull requests and pushes to `main`, producing `lint / validate`.

## Callers

The org's own workflows are the examples:

| Flow | Caller |
|---|---|
| Service: check the image on pull requests | [`service-template/.github/workflows/validate.yaml`](https://github.com/nubis-weather/service-template/blob/main/.github/workflows/validate.yaml) |
| Service: publish and sign on `main` | [`service-template/.github/workflows/publish.yaml`](https://github.com/nubis-weather/service-template/blob/main/.github/workflows/publish.yaml) |
| Service: release a version from `main` and tag it | [`service-template/.github/workflows/release.yaml`](https://github.com/nubis-weather/service-template/blob/main/.github/workflows/release.yaml) |
| Chart: validate, release and sign | [`k8s-charts/.github/workflows`](https://github.com/nubis-weather/k8s-charts/tree/main/.github/workflows) |
| GitOps: check the manifests and the promotion on pull requests | [`k8s-apps/.github/workflows/validate.yaml`](https://github.com/nubis-weather/k8s-apps/blob/main/.github/workflows/validate.yaml) |
| GitOps: push, sign, move `dev`, then request `staging` | [`k8s-apps/.github/workflows/push-dev.yaml`](https://github.com/nubis-weather/k8s-apps/blob/main/.github/workflows/push-dev.yaml) |
| GitOps: promote to `staging`, then request `production` | [`k8s-apps/.github/workflows/promote-staging.yaml`](https://github.com/nubis-weather/k8s-apps/blob/main/.github/workflows/promote-staging.yaml) |
| GitOps: promote to `production` | [`k8s-apps/.github/workflows/promote-production.yaml`](https://github.com/nubis-weather/k8s-apps/blob/main/.github/workflows/promote-production.yaml) |

## Publishing order

A GitOps artifact is pushed to a tag unique to its commit, signed by the caller, and only then is an environment tag moved to it, so a cluster never follows an unsigned digest. A rerun after a failed sign or tag takes the same digest.

An image or chart version is released once it is signed, and is then immutable. A version in the registry with no signature is left by a run that stopped between the push and the signing: the next run pushes it again, and the caller signs what that run pushed.

Callers serialize their own runs:
- `push-dev.yaml` holds one concurrency group per repository for the whole workflow, so `dev` moves in the order of the commits; a newer push replaces a queued one.
- `promote-staging.yaml` and `promote-production.yaml` hold one group each, `promote-<environment>`.
- The jobs of these three that sign and tag share the group `sign-<digest>`: two signers of one digest at once lose a signature.
- `request-promotion.yaml` runs in the group `request-<environment>`. A caller must not use that name: it would wait for itself.
- The image and chart jobs here group by repository and ref, so a run on `main` never queues behind or cancels a release.
- Release workflows check that the tagged commit is on `main`, and the `protect-releases` ruleset lets only admins create `v*` tags.
