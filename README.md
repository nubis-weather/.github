# Nubis Weather shared workflows

The [organization profile](profile/README.md) describes the demo and its repositories. The workflows here run against the **caller's checkout**. Publishing jobs return a digest; a separate job in the caller’s workflow signs that digest so the signing certificate identifies the service, chart or GitOps workflow.

| Reusable workflow | What it does | Outputs | Permissions on the calling job |
|---|---|---|---|
| [`build-push-image.yaml`](.github/workflows/build-push-image.yaml) | Publishes a multi-platform image tagged `main` and `main-<full commit SHA>`. Uses the Dockerfile’s last commit time for the build timestamp. Passes the commit SHA as the `REVISION` build arg. | `digest`: published image index digest | `contents: read`, `packages: write` |
| [`package-push-chart.yaml`](.github/workflows/package-push-chart.yaml) | Packages one Helm chart and pushes it to GHCR at the requested version. | `digest`: chart manifest digest | `contents: read`, `packages: write` |
| [`push-artifact.yaml`](.github/workflows/push-artifact.yaml) | Compares a directory with the `latest` Flux OCI artifact and pushes only if it changed or is new. | `pushed`: `'true'` or `'false'`; `digest`: new or unchanged artifact digest | `contents: read`, `packages: write` |
| [`validate.yaml`](.github/workflows/validate.yaml) | Lints Actions workflows, builds images without pushing, validates Helm charts, or validates every Kubernetes manifest and kustomize overlay in the repository. | None | `contents: read` |

Grant `id-token: write` and `packages: write` to the caller’s **sign** job. It logs in to GHCR independently using its own job token.

These workflows publish to and log in to GHCR only; `image` and `registry` overrides must stay on `ghcr.io`.

This repository is released on `vX.Y.Z` tags; replace `<release commit SHA>` in each example with the full SHA for that release. The caller’s grouped Dependabot PR bumps these pins with the other actions.

## Inputs

- **Image:** `image` is the untagged image name (empty defaults to `ghcr.io/${{ github.repository }}`). `context` is the build context (default `.`); `dockerfile` is relative to the repository root (default `Dockerfile`). `platforms` defaults to `linux/amd64,linux/arm64`.
- **Chart:** `path` is the chart directory. `version` must be numeric `MAJOR.MINOR.PATCH`, without `v`. Both are required. Versions are immutable. `registry` defaults to `oci://ghcr.io/${{ github.repository_owner }}/charts`; Helm appends the chart name.
- **Artifact:** `path` is the directory to package using Flux’s default exclusions. `repository` is the lowercase OCI repository, without `oci://`, tag or digest. Both are required.
- **Validate:** `kind` is required. `actions` runs actionlint v1.7.12 over the repository’s workflows. `image` builds for `linux/amd64,linux/arm64` without pushing and accepts the same `context` and `dockerfile` inputs as the publisher. `chart` runs `helm lint` and validates `helm template --include-crds` output against the `ecosystem` schema set; it requires `paths`, one chart directory per line, and optional `values` is a single values file relative to the repository root, passed to both lint and template for each directory. `manifests` runs the Flux Schema validate action over the whole repository: it finds every kustomize overlay and standalone manifest, renders the overlays and validates everything; it takes no `paths`.

## Service: check the image on pull requests

```yaml
name: Check image
on: pull_request

jobs:
  image:
    uses: nubis-weather/.github/.github/workflows/validate.yaml@<release commit SHA> # v2.0.0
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
    uses: nubis-weather/.github/.github/workflows/build-push-image.yaml@<release commit SHA> # v2.0.0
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
    uses: nubis-weather/.github/.github/workflows/package-push-chart.yaml@<release commit SHA> # v2.0.0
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

## k8s-apps: publish changes and verify or sign the artifact

The sign job also runs for an unchanged artifact so a rerun after a signing failure can still sign the digest.

```yaml
name: Push artifact
on:
  push:
    branches: [main]

jobs:
  artifact:
    uses: nubis-weather/.github/.github/workflows/push-artifact.yaml@<release commit SHA> # v2.0.0
    permissions:
      contents: read
      packages: write
    with:
      path: components/nubis
      repository: ghcr.io/${{ github.repository }}/nubis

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
          REPOSITORY: ghcr.io/${{ github.repository }}/nubis
          DIGEST: ${{ needs.artifact.outputs.digest }}
        run: |
          if ! cosign verify \
            --certificate-oidc-issuer https://token.actions.githubusercontent.com \
            --certificate-identity "https://github.com/${GITHUB_WORKFLOW_REF}" \
            "$REPOSITORY@$DIGEST"; then
            cosign sign --yes "$REPOSITORY@$DIGEST"
          fi
```

## k8s-apps: validate manifests on pull requests

```yaml
name: Validate
on: pull_request

jobs:
  manifests:
    uses: nubis-weather/.github/.github/workflows/validate.yaml@<release commit SHA> # v2.0.0
    permissions:
      contents: read
    with:
      kind: manifests
```

The required check context is `<caller job> / validate`: `manifests / validate` in this example. This repository’s [`lint.yaml`](.github/workflows/lint.yaml) uses `kind: actions` on pull requests and pushes to `main`, producing `lint / validate`.
