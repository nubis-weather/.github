# Nubis Weather

Nubis Weather is a fictive weather company. This is a demo organization for Flux and Flux Operator; it provides no real weather service.

## Delivery

- A merge to a service’s `main` publishes a signed container image; dev follows its new digest automatically.
- `k8s-apps` and `k8s-fleet` publish signed OCI artifacts for Flux to verify and reconcile.
- Three clusters run the application: dev, preview and production.

## Repositories

- `.github` — Organization profile and reusable GitHub Actions workflows.
- `service-template` — Starting point for all seven service repositories.
- `nubis` — Weather application with a web UI and mobile API.
- `nowcast` — Nowcast backend service image.
- `forecast` — Forecast backend service image.
- `climate` — Climate backend service image.
- `station` — Weather station backend service image.
- `satellite` — Satellite backend service image.
- `radar` — Radar backend service image.
- `k8s-charts` — Shared `microservice` Helm chart for deploying the services.
- `k8s-apps` — Nubis tenant configuration and per-environment overlays.
- `k8s-fleet` — Cluster definitions, shared infrastructure and tenant registration.
- `org-admin` — Repository rulesets and tools to bootstrap, baseline, reset and switch demo environments.
