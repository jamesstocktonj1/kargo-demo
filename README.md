# kargo-demo

A demo of progressive delivery with [Kargo](https://kargo.io) and Argo CD. Each new image tag of a small Go API is promoted automatically through `dev` → `staging` → `prod`. Before it can reach prod, it must pass SLO checks in staging (p95 latency, error ratio and minimum traffic, queried from Prometheus) and stay there for 5 minutes.

![Kargo pipeline](docs/KargoPipeline.png)

## The app

A [Gin](https://gin-gonic.com) server on `:8080` with one endpoint:

```sh
curl -X POST localhost:8080/greet -d '{"name":"James"}'
# {"message":"Hello, James!"}
```

Prometheus metrics (request count and latency, labelled with `environment` and `service_version`) are served on `:9090/metrics`.

```sh
go run ./cmd/kargo-demo   # run locally
go test ./...             # run tests
```

## How promotion works

Pushing a `v*` tag publishes an image to GHCR. The Kargo Warehouse picks up the new tag, and each Stage writes the chart and its `deploy/<env>/values.yaml` (with the new tag) to a `stage/<env>` branch. It then syncs the matching Argo CD app.

## Layout

| Path | Contents |
| --- | --- |
| `cmd/`, `app/`, `internal/` | Go source |
| `charts/kargo-demo/` | Helm chart |
| `deploy/<env>/` | Per-environment Helm values |
| `kargo/` | Kargo Warehouse, Stages, PromotionTask and AnalysisTemplate |
