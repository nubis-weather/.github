# Nubis Weather shared workflows

The [organization profile](profile/README.md) describes the demo and its repositories. The workflows here run against the **caller's checkout**. Publishing jobs return a digest; a separate job in the caller's workflow signs that digest, so the signing certificate names the service, chart or GitOps workflow.

| Reusable workflow | What it does | Outputs | Permissions on the calling job |
|---|---|---|---|
| [`build-push-image.yaml`](.github/workflows/build-push-image.yaml) | Publishes a multi-platform image tagged `main` and `main-<full commit SHA>`, or, given a `version`, tagged `X.Y.Z` only, refusing a version that is already published. Uses the Dockerfile's last commit time for the build timestamp. Passes the commit SHA as the `REVISION` build arg. | `digest`: published image index digest | `contents: read`, `packages: write` |
| [`package-push-chart.yaml`](.github/workflows/package-push-chart.yaml) | Packages one Helm chart and pushes it to GHCR at the requested version. | `digest`: chart manifest digest | `contents: read`, `packages: write` |
| [`push-artifact.yaml`](.github/workflows/push-artifact.yaml) | Pushes a directory as an OCI artifact to `tag`, a tag unique to the commit. Pushes nothing when the directory matches the artifact at `diff-tag`, or when a rerun finds `tag` with the same content; refuses to overwrite `tag` with other content. Moves no other tag. | `pushed`: `'true'` or `'false'`; `digest`: new or unchanged artifact digest | `contents: read`, `packages: write` |
| [`tag-artifact.yaml`](.github/workflows/tag-artifact.yaml) | Verifies that the calling workflow signed the digest, then points each `tags` tag at it, and each `seed-tags` tag when that tag does not exist yet. | None | `contents: read`, `packages: write` |
| [`promote-artifact.yaml`](.github/workflows/promote-artifact.yaml) | Verifies the cosign signature of the artifact at `from`, then points `to` at the same digest. Runs in the caller's GitHub Environment named `to`. | `digest`: the promoted digest | `contents: read`, `packages: write` |
| [`validate.yaml`](.github/workflows/validate.yaml) | Lints Actions workflows, builds images without pushing, validates Helm charts, or validates every Kubernetes manifest and kustomize overlay in the repository. | None | `contents: read` |

Grant `id-token: write` and `packages: write` to the caller's **sign** job. It logs in to GHCR on its own job token.

These workflows publish to and log in to GHCR only; `image` and `registry` overrides must stay on `ghcr.io`.

This repository is released on `vX.Y.Z` tags. Callers pin a release by its full commit SHA, with the tag as a comment, and Dependabot bumps the pins with the other actions.

## Inputs

- **Image:** `image` is the untagged image name (empty defaults to `ghcr.io/${{ github.repository }}`). `context` is the build context (default `.`); `dockerfile` is relative to the repository root (default `Dockerfile`). `platforms` defaults to `linux/amd64,linux/arm64`. `version`, `MAJOR.MINOR.PATCH` without `v`, publishes a release instead of `main`.
- **Chart:** `path` is the chart directory. `version` must be numeric `MAJOR.MINOR.PATCH`, without `v`. Both are required. Versions are immutable. `registry` defaults to `oci://ghcr.io/${{ github.repository_owner }}/charts`; Helm appends the chart name.
- **Push artifact:** `path` is the directory to package using Flux's default exclusions. `repository` is the lowercase OCI repository, without `oci://`, tag or digest. `tag` is the tag to push to: `main-<full commit SHA>` on `main`, `vX.Y.Z` for a release. All three are required. `diff-tag`, for example `dev`, is the artifact to compare with.
- **Tag artifact:** `repository` and `digest` are required. The digest must carry a signature whose certificate names the calling workflow at the calling ref, as the caller's sign job makes it. `tags`, one per line, are moved to the digest, for example `dev` or `production`. `seed-tags`, one per line, are created when they do not exist, so that a later environment has a tag to follow, and never moved afterwards.
- **Promote:** `repository`, `from` and `to` are required. `digest`, when set, must be the digest `from` points at, so a promotion fails instead of taking a newer artifact than the one that was checked. `signer` is the caller's workflow file that signs on `main` (default `push.yaml`); the signature must name it.
- **Validate:** `kind` is required. `actions` runs actionlint over the repository's workflows. `image` builds for `linux/amd64,linux/arm64` without pushing and accepts the same `context` and `dockerfile` inputs as the publisher. `chart` runs `helm lint` and validates `helm template --include-crds` output against the `ecosystem` schema set; it requires `paths`, one chart directory per line, and optional `values` is a single values file relative to the repository root, passed to both lint and template for each directory. `manifests` runs the Flux Schema validate action over the whole repository: it finds every kustomize overlay and standalone manifest, renders the overlays and validates everything; it takes no `paths`.

The required check context is `<caller job> / validate`, for example `manifests / validate`. This repository's [`lint.yaml`](.github/workflows/lint.yaml) uses `kind: actions` on pull requests and pushes to `main`, producing `lint / validate`.

## Callers

The org's own workflows are the examples:

| Flow | Caller |
|---|---|
| Service: check the image on pull requests | [`service-template/.github/workflows/validate.yaml`](https://github.com/nubis-weather/service-template/blob/main/.github/workflows/validate.yaml) |
| Service: publish and sign on `main` | [`service-template/.github/workflows/publish.yaml`](https://github.com/nubis-weather/service-template/blob/main/.github/workflows/publish.yaml) |
| Service: release a version on a tag | [`service-template/.github/workflows/release.yaml`](https://github.com/nubis-weather/service-template/blob/main/.github/workflows/release.yaml) |
| Chart: validate, release and sign | [`k8s-charts/.github/workflows`](https://github.com/nubis-weather/k8s-charts/tree/main/.github/workflows) |
| GitOps: push, sign, then move `dev` | [`k8s-apps/.github/workflows/push.yaml`](https://github.com/nubis-weather/k8s-apps/blob/main/.github/workflows/push.yaml) |
| GitOps: promote `dev` to `staging` | [`k8s-apps/.github/workflows/promote.yaml`](https://github.com/nubis-weather/k8s-apps/blob/main/.github/workflows/promote.yaml) |
| GitOps: release, sign, then move `production` | [`k8s-apps/.github/workflows/release.yaml`](https://github.com/nubis-weather/k8s-apps/blob/main/.github/workflows/release.yaml) |

## Publishing order

A GitOps artifact is pushed to a tag unique to its commit, signed by the caller, and only then is an environment tag moved to it, so a cluster never follows an unsigned digest. A rerun after a failed sign or tag job takes the same digest.

Callers serialize their own runs:
- `push.yaml` holds one concurrency group per repository for the whole workflow, so tags move in the order of the commits; a newer push replaces a queued one.
- `release.yaml` has no group: each tag is its own run, and no push to `main` can cancel it.
- The publishing jobs here group by repository and ref, so a run on `main` never queues behind or cancels a release.
- Release workflows check that the tagged commit is on `main`, and the `protect-releases` ruleset lets only admins create `v*` tags.
