# Nubis Weather

Nubis Weather is a fictive weather company. This is a demo organization for Flux and Flux Operator; it provides no real weather service.

## Delivery

- A merge to a service’s `main` publishes a signed container image; dev follows its new digest automatically.
- `k8s-apps` and `k8s-fleet` publish signed OCI artifacts for Flux to verify and reconcile.
- Three clusters run the application: dev, staging and production. A merge to `k8s-apps` or `k8s-fleet` reaches dev; staging takes the same signed artifact when it is promoted, and production changes only with a version tag.

## Repositories

- [`.github`](https://github.com/nubis-weather/.github) — Organization profile and reusable GitHub Actions workflows.
- [`service-template`](https://github.com/nubis-weather/service-template) — Starting point for all seven service repositories.
- [`nubis`](https://github.com/nubis-weather/nubis) — Weather application with a web UI and mobile API.
- [`nowcast`](https://github.com/nubis-weather/nowcast) — Nowcast backend service image.
- [`forecast`](https://github.com/nubis-weather/forecast) — Forecast backend service image.
- [`climate`](https://github.com/nubis-weather/climate) — Climate backend service image.
- [`station`](https://github.com/nubis-weather/station) — Weather station backend service image.
- [`satellite`](https://github.com/nubis-weather/satellite) — Satellite backend service image.
- [`radar`](https://github.com/nubis-weather/radar) — Radar backend service image.
- [`k8s-charts`](https://github.com/nubis-weather/k8s-charts) — Shared `microservice` Helm chart for deploying the services.
- [`k8s-apps`](https://github.com/nubis-weather/k8s-apps) — Nubis tenant configuration and per-environment overlays.
- [`k8s-fleet`](https://github.com/nubis-weather/k8s-fleet) — Cluster definitions, shared infrastructure and tenant registration.
- [`k8s-policies`](https://github.com/nubis-weather/k8s-policies) — Security decisions of the platform: VEX statements and accepted risks.
- [`org-admin`](https://github.com/nubis-weather/org-admin) — Repository rulesets and the bootstrap of the clusters; the baseline and reset of the organization are planned.
