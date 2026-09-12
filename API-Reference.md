# API Reference

`apiVersion: transfergw.t-1.dev/v1beta1`, `kind: TransferGW`. Short name: `tgw`.

Fields marked **⚠ schema-only** are accepted by the CRD (kubebuilder validates and
stores them) but are not currently read by the controller — setting them has no
observable effect yet. They're listed so you know exactly what's real today; check the
[README status checklist](https://github.com/thev1ndu/transfergw#project-status) or the
source before relying on one.

## `spec.selector` (required)

| Field | Type | Description |
|---|---|---|
| `namespaces` | `[]string` | Glob patterns matched against namespace names. Empty = every (non-terminating) namespace. |
| `ingressSelector` | `LabelSelector` | Standard Kubernetes label selector for Ingresses. Empty = all. |
| `ingressClasses` | `[]string` | Restrict to these `spec.ingressClassName` values (or the legacy `kubernetes.io/ingress.class` annotation). Empty = all. |

## `spec.conversion` (required)

| Field | Type | Default | Description |
|---|---|---|---|
| `gatewayClass` | `string` | — | **Required.** The `GatewayClass` new/attached Gateways use. |
| `targetNamespace` | `string` | `transfergw` | Namespace the Gateway lives in (and the `HTTPRoute`'s `parentRef` namespace, when it differs from the Ingress's own). |
| `generateGateway` | `bool` | `true` | Create a Gateway named `<TransferGW name>-gateway` if one doesn't already exist. |
| `gatewayName` | `string` | `<TransferGW name>-gateway` | Overrides the Gateway name the generated `HTTPRoute` attaches to. Set this (with `generateGateway: false`) to attach to an existing, independently managed Gateway — see [Attaching to an Existing Gateway](Attaching-to-an-Existing-Gateway). |
| `annotationPolicy.drop` | `[]string` | — | Annotation keys to ignore entirely during conversion (no filter generated, no warning issued). |
| `annotationPolicy.preserve` | `[]string` | — | ⚠ schema-only |
| `annotationPolicy.translate` | `map[string]string` | — | ⚠ schema-only |
| `tlsHandling` | enum: `preserve`\|`regenerate`\|`manual` | `preserve` | ⚠ schema-only |
| `validationMode` | enum: `strict`\|`permissive`\|`disabled` | `strict` | ⚠ schema-only |

## `spec.rollout` (required)

| Field | Type | Default | Description |
|---|---|---|---|
| `mode` | enum: `immediate`\|`gradual`\|`canary` | — | **Required.** `immediate` → 100% on first successful reconcile. `gradual`/`canary` both use the same time-based formula, driven by `canary.*` (see below) — `gradual.*` is currently ⚠ schema-only and has no effect. |
| `strategy` | enum: `percentage`\|`time-based`\|`manual` | `percentage` | ⚠ schema-only |
| `paused` | `bool` | `false` | Skips reconciling entirely while `true` — no conversion, no rollout progress, no health checks. |
| `canary.initialPercentage` | `int32` (0-100) | `25` | Traffic share as soon as the rollout starts. |
| `canary.increment` | `int32` (1-100) | `25` | Added per `stepDuration` elapsed since `metadata.creationTimestamp`. |
| `canary.stepDuration` | duration string | `1h` | |
| `canary.maxDuration` | duration string | — | ⚠ schema-only |
| `gradual.totalDuration` | duration string | `24h` | ⚠ schema-only |
| `gradual.step` | `int32` | `10` | ⚠ schema-only |

Percentage is computed purely from elapsed wall-clock time since creation, not from how
many reconciles have run — see [Rollout Strategies](Rollout-Strategies) for what that
implies.

## `spec.monitoring` (optional)

| Field | Type | Default | Description |
|---|---|---|---|
| `enabled` | `bool` | `true` | Health comparison only runs while this is true **and** a `MetricsSource` is wired into the controller (only `PrometheusSource` exists today, and only if `--prometheus-url`/`TRANSFERGW_PROMETHEUS_URL` was set). |
| `interval` | duration string | `5m` | Minimum time between health checks (health checks are throttled independently of the 30s reconcile loop). |
| `metrics` | `[]string` | — | ⚠ schema-only (every configured threshold is always checked; this doesn't currently filter which ones). |
| `thresholds.errorRate` | `*float64` (0-1) | `0.05` | See [Health-Based Rollback](Health-Based-Rollback) for the exact breach rule. |
| `thresholds.latencyMs` | `int32` | `150` | |
| `thresholds.latencyPercentile` | enum: `p50`\|`p75`\|`p90`\|`p95`\|`p99` | `p95` | |
| `thresholds.connectionResets` | `float64` | `0.01` | |
| `thresholds.throughputDelta` | `*float64` | — | Relative; converted internally to an absolute floor. |
| `comparisonWindow` | duration string | `5m` | ⚠ schema-only (queries use their own `Window` template variable; see [Health-Based Rollback](Health-Based-Rollback)). |
| `alerting.enabled` | `bool` | `false` | See [Alerting](Alerting). |
| `alerting.webhookUrl` | `string` | — | |
| `alerting.slackChannel` | `string` | — | ⚠ schema-only |

## `spec.lifecycle` (optional)

| Field | Type | Description |
|---|---|---|
| `hooks.preConversion.url` | `string` | Blocking. See [Lifecycle Hooks](Lifecycle-Hooks). |
| `hooks.postConversion.url` | `string` | Notify-only. |
| `hooks.preRollout.url` | `string` | Blocking, once. |
| `hooks.postRollout.url` | `string` | Notify-only. |
| `pauseOriginalIngress` | `bool` | ⚠ schema-only |
| `backupOriginal` | `bool` | ⚠ schema-only |
| `validateConversion` | `bool` | ⚠ schema-only |
| `autoComplete` | `bool` | ⚠ schema-only |
| `cleanupOnSuccess` | `bool` | ⚠ schema-only |

## `status`

| Field | Description |
|---|---|
| `phase` | `Pending` (blocked on a hook) \| `Analyzing` \| `Converting` \| `Deploying` \| `Canary` \| `Complete` \| `Failed` \| `RolledBack` |
| `completionPercentage` | Current traffic share on the Gateway path (0-100) |
| `trafficRouting.{ingress,gateway}` | The same percentage, expressed both ways |
| `processed.{total,converted,pending,failed}` | Ingress conversion counts |
| `resources.{gateways,httpRoutes}` | Counts of resources this migration owns. `tlsPolicies`/`backendPolicies` are always 0 — ⚠ schema-only, nothing generates them |
| `metrics.{latency,errorRate,throughput}` | Last health comparison, when monitoring is active |
| `issues[]` | Per-Ingress conversion warnings/errors, capped at 100 |
| `rollbackReady` | `true` once at least one Ingress has converted successfully |
| `rollbackGeneration` | The `metadata.generation` that was rolled back. While it still matches the current generation, the rollout stays held — edit the spec to resume. |
| `lastHealthCheck` / `nextHealthCheck` | |
| `conditions[]` | `Ready`, `RolledBack`, `HookPreConversion`, `HookPreRollout` (each stamped with `observedGeneration`, so it isn't re-evaluated until the spec changes) |

## Printer columns

`kubectl get transfergw` shows `Phase`, `Progress`, `Ingress`, `Gateway`, `Age`.
