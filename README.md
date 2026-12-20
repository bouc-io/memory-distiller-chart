# memory-distiller-chart

Helm chart for **memory-distiller**, the Python/FastAPI pipeline that agent-api-server calls after
a run: it sends the conversation to an LLM, keeps the memory candidates worth storing, and writes
them to `memory-api-server`.

## What it deploys

A stateless Deployment plus a ClusterIP Service. No database and no subchart dependencies: the
distiller calls out to Ollama and to `memory-api-server`.

| Object | Name |
|---|---|
| Deployment | `memory-distiller-chart` |
| Service | `memory-distiller-chart` (port 80 to `service.targetPort`) |
| ServiceAccount | `memory-distiller-chart` (when `serviceAccount.create`) |
| PodDisruptionBudget | `memory-distiller-chart-pdb` (when `pdb.create`) |
| Ingress | `memory-distiller-chart` (when `ingress.enabled`) |

Names assume FluxCD's `releaseName: memory-distiller-chart`, which is also the Service name other
workloads and Istio route to; any other release name `<release>` gives
`<release>-memory-distiller-chart`. The container is named `memory-distiller-chart` either way, so
use `-c memory-distiller-chart` with `kubectl exec`.

The PodDisruptionBudget covers the app pods and allows one unavailable pod by default, so a node
drain can always evict a single-replica pod.

## Values

Values live in three files. There is no plain `values.yaml`, so always pass `base` plus exactly
one environment file, `helm lint` included.

| File | Purpose |
|---|---|
| `base.values.yaml` | Defaults shared by every environment |
| `lcl.values.yaml` | Local cluster overrides |
| `snbx.values.yaml` | Sandbox cluster overrides |

> In the cluster, FluxCD supplies values from generated ConfigMaps via `valuesFrom:`, not from these
> files directly. They are the source the ConfigMaps are generated from.

### Image

`image.registry` and `image.repository` are separate values, joined by the
`memory-distiller-chart.image` helper, so a relocating operator overrides only the registry half,
per release or through `global.imageRegistry`. A `repository` whose first path segment already looks
like a host is used verbatim. An empty `image.tag` falls back to the chart's `appVersion`. In the
cluster, FluxCD image automation sets the tag on the HelmRelease in `fluxcdboucio`, so the tag in
these files only matters for a manual install.

### App configuration

Non-secret settings are the `environment` block, rendered into the Deployment. What each variable
means is in `memory-distiller/.env.example`. The ones that shape the pipeline:

| Key | Description |
|---|---|
| `environment.OLLAMA_BASE_URL` | LLM backend, set per environment |
| `environment.OLLAMA_MODEL` | Fallback model when no admin assignment applies, set per environment |
| `environment.MEMORY_API_URL` | Where distilled memories are stored |
| `environment.PIPELINE_MODE` | `combined` for 8B+ models, `sequential` for small ones |
| `environment.MEMORY_MODE` | `distiller`, `neuralese`, `neuralese-distiller`, or `off` |

### Port

The container port is fixed at 8000 in the Deployment template. `service.targetPort` and the
`prometheus.io/port` pod annotation must both stay on it, or the Service sends traffic nowhere and
the metrics are silently never collected.

## Probes

`livenessProbe` and `readinessProbe` come from values, and the shipped values set none, so pods
count as ready as soon as the container starts. Set them per environment for real health gating.

## Local usage

```bash
helm lint . -f base.values.yaml -f lcl.values.yaml
helm template memory-distiller-chart . -f base.values.yaml -f lcl.values.yaml
helm install memory-distiller-chart . -f base.values.yaml -f lcl.values.yaml
```

Swap `lcl.values.yaml` for `snbx.values.yaml` on the sandbox cluster. A bare `helm lint .` fails,
because there is no `values.yaml` to fall back on.

> The chart must be published to the chart registry by CI before FluxCD can reconcile it. Pushing
> chart source to git is not enough.

## License

[Elastic License 2.0](./LICENSE) — source-available; not OSI open source.
