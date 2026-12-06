# Memory Distiller Helm Chart

A Helm chart for deploying the Memory Distiller application on Kubernetes. This chart manages the deployment, service, and ingress resources required to run the Memory Distiller service.

## What it deploys

A stateless Deployment plus a ClusterIP Service. No database and no subchart dependencies: the
distiller is a Python/FastAPI pipeline that calls out to Ollama and to `memory-api-server`.

| Object | Name |
|---|---|
| Deployment | `<release>-memory-distiller-chart` |
| Service | `<release>-memory-distiller-chart` (ClusterIP, port 80) |
| ServiceAccount | `<release>-memory-distiller-chart` (when `serviceAccount.create`) |
| HorizontalPodAutoscaler | `<release>-memory-distiller-chart` (when `autoscaling.enabled`) |
| Ingress | `<release>-memory-distiller-chart` (when `ingress.enabled`) |

## Values

Values live in three files. There is no plain `values.yaml`.

| File | Purpose |
|---|---|
| `base.values.yaml` | Common defaults shared across environments |
| `lcl.values.yaml` | Local overlay |
| `snbx.values.yaml` | Sandbox overlay (ingress enabled) |

> In the cluster, FluxCD supplies values from generated ConfigMaps via `valuesFrom:`, not from these
> files directly. They are the source the ConfigMaps are generated from.

### Key values

| Key | Default | Description |
|---|---|---|
| `image.registry` / `image.repository` | `ghcr.io/bouc-io` / `application/memory/memory-distiller` | Joined by the `memory-distiller-chart.image` helper |
| `service.type` / `service.port` | `ClusterIP` / `80` | Service exposure |
| `environment.OLLAMA_BASE_URL` | `http://localhost:11434` | LLM backend, overridden per environment |
| `environment.OLLAMA_MODEL` | `ministral-3:3b` | Model driving the distillation pipeline |
| `environment.MEMORY_API_URL` | `http://localhost:8080` | Where distilled memories are stored |
| `environment.PIPELINE_MODE` | `combined` | `combined` for 8B+ models, `sequential` for small ones |
| `environment.MEMORY_MODE` | `distiller` | `distiller`, `neuralese`, `neuralese-distiller`, or `off` |
| `ingress.enabled` | `false` | Ingress resource toggle |

The full environment reference lives in `memory-distiller/.env.example`.

## Probes

`livenessProbe` and `readinessProbe` render only when set in values, and the shipped values leave
both unset. Pods count as ready as soon as the container starts.

## Local usage

```bash
helm lint . -f base.values.yaml -f lcl.values.yaml
helm template test . -f base.values.yaml -f lcl.values.yaml
helm install memory-distiller . -f base.values.yaml -f lcl.values.yaml
helm uninstall memory-distiller
```

The values files layer: `base` first, then exactly one environment file.

> The chart must be published to the chart registry by CI before FluxCD can reconcile it. Pushing
> chart source to git is not enough.

## License

[Elastic License 2.0](./LICENSE) — source-available; not OSI open source.
