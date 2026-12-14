# Nubis Weather shared workflows

The [organization profile](profile/README.md) describes the demo and its repositories. The workflows here run against the **caller's checkout**. Publishing jobs return a digest; a separate job in the caller’s workflow signs that digest so the signing certificate identifies the service, chart or GitOps workflow.

| Reusable workflow | What it does | Outputs | Permissions on the calling job |
|---|---|---|---|
| [`build-push-image.yaml`](.github/workflows/build-push-image.yaml) | Publishes a multi-platform image tagged `main` and `main-<full commit SHA>`, or, given a `version`, tagged `X.Y.Z` only, refusing a version that is already published. Uses the Dockerfile’s last commit time for the build timestamp. Passes the commit SHA as the `REVISION` build arg. | `digest`: published image index digest | `contents: read`, `packages: write` |
| [`package-push-chart.yaml`](.github/workflows/package-push-chart.yaml) | Packages one Helm chart and pushes it to GHCR at the requested version. | `digest`: chart manifest digest | `contents: read`, `packages: write` |
| [`push-artifact.yaml`](.github/workflows/push-artifact.yaml) | Compares a directory with the artifact at `tag` and pushes to that tag only if it changed or is new. Points each `tags` tag at the artifact as well, and each `seed-tags` tag when that tag does not exist yet. | `pushed`: `'true'` or `'false'`; `digest`: new or unchanged artifact digest | `contents: read`, `packages: write` |
| [`promote-artifact.yaml`](.github/workflows/promote-artifact.yaml) | Verifies the cosign signature of the artifact at `from`, then points `to` at the same digest. Runs in the caller's GitHub Environment named `to`. | `digest`: the promoted digest | `contents: read`, `packages: write` |
| [`validate.yaml`](.github/workflows/validate.yaml) | Lints Actions workflows, builds images without pushing, validates Helm charts, or validates every Kubernetes manifest and kustomize overlay in the repository. | None | `contents: read` |

Grant `id-token: write` and `packages: write` to the caller’s **sign** job. It logs in to GHCR independently using its own job token.

These workflows publish to and log in to GHCR only; `image` and `registry` overrides must stay on `ghcr.io`.

This repository is released on `vX.Y.Z` tags; replace `<release commit SHA>` in each example with the full SHA for that release. The caller’s grouped Dependabot PR bumps these pins with the other actions.

## Inputs

- **Image:** `image` is the untagged image name (empty defaults to `ghcr.io/${{ github.repository }}`). `context` is the build context (default `.`); `dockerfile` is relative to the repository root (default `Dockerfile`). `platforms` defaults to `linux/amd64,linux/arm64`. `version`, `MAJOR.MINOR.PATCH` without `v`, publishes a release instead of `main`.
- **Chart:** `path` is the chart directory. `version` must be numeric `MAJOR.MINOR.PATCH`, without `v`. Both are required. Versions are immutable. `registry` defaults to `oci://ghcr.io/${{ github.repository_owner }}/charts`; Helm appends the chart name.
- **Artifact:** `path` is the directory to package using Flux’s default exclusions. `repository` is the lowercase OCI repository, without `oci://`, tag or digest. `tag` is the tag to compare with and push to, for example `dev`, or `vX.Y.Z` for a release. All three are required. `tags`, one per line, are moved to the artifact as well, for example `production` on a release. `seed-tags`, one per line, are created from the first push when they do not exist, so that a later environment has a tag to follow, and never moved afterwards.
- **Promote:** `repository`, `from` and `to` are required. `digest`, when set, must be the digest `from` points at, so a promotion fails instead of taking a newer artifact than the one that was checked. `signer` is the caller's workflow file that signs on `main` (default `push.yaml`); the signature must name it.
- **Validate:** `kind` is required. `actions` runs actionlint v1.7.12 over the repository’s workflows. `image` builds for `linux/amd64,linux/arm64` without pushing and accepts the same `context` and `dockerfile` inputs as the publisher. `chart` runs `helm lint` and validates `helm template --include-crds` output against the `ecosystem` schema set; it requires `paths`, one chart directory per line, and optional `values` is a single values file relative to the repository root, passed to both lint and template for each directory. `manifests` runs the Flux Schema validate action over the whole repository: it finds every kustomize overlay and standalone manifest, renders the overlays and validates everything; it takes no `paths`.

## Service: check the image on pull requests

```yaml
name: Check image
on: pull_request

jobs:
  image:
    uses: nubis-weather/.github/.github/workflows/validate.yaml@<release commit SHA> # v3.2.0
    permissions:
      contents: read
    with:
      kind: image
```

## Service: publish and sign on main

```yaml
name: Publish image
on:
  push:
    branches: [main]

jobs:
  image:
    uses: nubis-weather/.github/.github/workflows/build-push-image.yaml@<release commit SHA> # v3.2.0
    permissions:
      contents: read
      packages: write

  sign:
    needs: image
    concurrency:
      group: sign-image-${{ github.repository }}
      cancel-in-progress: false
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      packages: write
    steps:
      - uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ github.token }}
      - uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
      - env:
          IMAGE: ghcr.io/${{ github.repository }}
          DIGEST: ${{ needs.image.outputs.digest }}
        run: cosign sign --yes "$IMAGE@$DIGEST"
```

## Service: release a version on a tag

A `vX.Y.Z` tag publishes `ghcr.io/nubis-weather/<service>:X.Y.Z`, signed by `release.yaml` on that tag. The tag must match `APP_VERSION` in the Dockerfile, and a version is published once: the workflow fails if the tag already exists in the registry.

```yaml
name: Release image
on:
  push:
    tags: ['v*']

jobs:
  version:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    outputs:
      version: ${{ steps.check.outputs.version }}
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - id: check
        run: |
          version="${GITHUB_REF_NAME#v}"
          app_version=$(sed -n 's/^ARG APP_VERSION=//p' Dockerfile)
          if [[ "$version" != "$app_version" ]]; then
            echo "Tag $GITHUB_REF_NAME does not match APP_VERSION=$app_version" >&2
            exit 1
          fi
          echo "version=$version" >> "$GITHUB_OUTPUT"

  image:
    needs: version
    uses: nubis-weather/.github/.github/workflows/build-push-image.yaml@<release commit SHA> # v3.2.0
    permissions:
      contents: read
      packages: write
    with:
      version: ${{ needs.version.outputs.version }}

  sign:
    needs: image
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      packages: write
    steps:
      - uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ github.token }}
      - uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
      - env:
          IMAGE: ghcr.io/${{ github.repository }}
          DIGEST: ${{ needs.image.outputs.digest }}
        run: cosign sign --yes "$IMAGE@$DIGEST"
```

## k8s-charts: release and sign a versioned chart

```yaml
name: Release chart
on:
  push:
    tags: ['v*']

jobs:
  version:
    runs-on: ubuntu-latest
    permissions: {}
    outputs:
      version: ${{ steps.tag.outputs.version }}
    steps:
      - id: tag
        run: |
          if [[ ! "$GITHUB_REF_NAME" =~ ^v[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
            echo "Expected a tag like v1.2.3" >&2
            exit 1
          fi
          echo "version=${GITHUB_REF_NAME#v}" >> "$GITHUB_OUTPUT"

  chart:
    needs: version
    uses: nubis-weather/.github/.github/workflows/package-push-chart.yaml@<release commit SHA> # v3.2.0
    permissions:
      contents: read
      packages: write
    with:
      path: charts/microservice
      version: ${{ needs.version.outputs.version }}

  sign:
    needs: chart
    concurrency:
      group: sign-chart-${{ github.repository }}
      cancel-in-progress: false
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      packages: write
    steps:
      - uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ github.token }}
      - uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
      - env:
          CHART: ghcr.io/${{ github.repository_owner }}/charts/microservice
          DIGEST: ${{ needs.chart.outputs.digest }}
        run: cosign sign --yes "$CHART@$DIGEST"
```

## k8s-apps and k8s-fleet: publish to dev and verify or sign the artifact

Every push to `main` moves the `dev` tag. The first push also creates `staging`, which only the promote workflow moves after that. The sign job also runs for an unchanged artifact so a rerun after a signing failure can still sign the digest.

```yaml
name: Push artifact
on:
  push:
    branches: [main]

jobs:
  artifact:
    uses: nubis-weather/.github/.github/workflows/push-artifact.yaml@<release commit SHA> # v3.2.0
    permissions:
      contents: read
      packages: write
    with:
      path: apps
      repository: ghcr.io/${{ github.repository }}
      tag: dev
      seed-tags: staging

  sign:
    needs: artifact
    concurrency:
      group: sign-artifact-${{ github.repository }}
      cancel-in-progress: false
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      packages: write
    steps:
      - uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ github.token }}
      - uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
      - env:
          REPOSITORY: ghcr.io/${{ github.repository }}
          DIGEST: ${{ needs.artifact.outputs.digest }}
        run: |
          if ! cosign verify \
            --certificate-oidc-issuer https://token.actions.githubusercontent.com \
            --certificate-identity "https://github.com/${GITHUB_WORKFLOW_REF}" \
            "$REPOSITORY@$DIGEST"; then
            cosign sign --yes "$REPOSITORY@$DIGEST"
          fi
```

## k8s-apps and k8s-fleet: promote dev to staging

Staging takes what dev runs: the same digest, signed by `push.yaml` on `main`. The caller's repository has a GitHub Environment named `staging`.

```yaml
name: Promote
on:
  workflow_dispatch:
    inputs:
      digest:
        description: The digest checked in dev (optional)
        type: string
        default: ''

jobs:
  artifact:
    uses: nubis-weather/.github/.github/workflows/promote-artifact.yaml@<release commit SHA> # v3.2.0
    permissions:
      contents: read
      packages: write
    with:
      repository: ghcr.io/${{ github.repository }}
      from: dev
      to: staging
      digest: ${{ inputs.digest }}
```

## k8s-apps and k8s-fleet: release to production on a version tag

Production changes only through a `vX.Y.Z` tag. The release pushes the tagged commit as a new artifact at `vX.Y.Z`, points `production` at it, and signs it, so its certificate names `release.yaml` and the tag. Tag the commit that staging runs.

```yaml
name: Release
on:
  push:
    tags: ['v*']

jobs:
  artifact:
    uses: nubis-weather/.github/.github/workflows/push-artifact.yaml@<release commit SHA> # v3.2.0
    permissions:
      contents: read
      packages: write
    with:
      path: apps
      repository: ghcr.io/${{ github.repository }}
      tag: ${{ github.ref_name }}
      tags: production

  sign:
    needs: artifact
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      packages: write
    steps:
      - uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ github.token }}
      - uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
      - env:
          REPOSITORY: ghcr.io/${{ github.repository }}
          DIGEST: ${{ needs.artifact.outputs.digest }}
        run: cosign sign --yes "$REPOSITORY@$DIGEST"
```

## k8s-apps: validate manifests on pull requests

```yaml
name: Validate
on: pull_request

jobs:
  manifests:
    uses: nubis-weather/.github/.github/workflows/validate.yaml@<release commit SHA> # v3.2.0
    permissions:
      contents: read
    with:
      kind: manifests
```

The required check context is `<caller job> / validate`: `manifests / validate` in this example. This repository’s [`lint.yaml`](.github/workflows/lint.yaml) uses `kind: actions` on pull requests and pushes to `main`, producing `lint / validate`.
