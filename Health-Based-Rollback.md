# Health-Based Rollback

While a migration is between 1% and 99% (there's nothing to compare below or above
that), TransferGW can compare error rate, latency, connection resets, and throughput
between the Ingress path and the Gateway path, and automatically roll back if the
Gateway path looks worse.

## Enabling it

Health checks only run when **both** are true:

1. `spec.monitoring.enabled` (default `true`) and `spec.monitoring.thresholds` are set.
2. The controller has a `MetricsSource` wired in — today that means
   `--prometheus-url` / `TRANSFERGW_PROMETHEUS_URL` was set at startup (see
   [Installation](Installation)). Without it, health checks are silently skipped (logged
   once) and a migration behaves exactly as if monitoring were unconfigured.

```yaml
spec:
  monitoring:
    enabled: true
    interval: 5m
    thresholds:
      errorRate: 0.05          # 5%
      latencyMs: 150
      latencyPercentile: p95
      connectionResets: 0.01
```

## What actually gets queried

The built-in `PrometheusSource` ships PromQL defaults for **ingress-nginx** (Ingress
path) and **Envoy Gateway** (Gateway path) only — there's no metric naming convention
shared across every Ingress controller and every Gateway implementation, so anything
else needs custom query templates (`health.Queries`, set programmatically — not yet a
Helm value). Connection resets have **no default** on either side: neither project
exposes a directly comparable counter, so guessing one would silently compare unrelated
numbers. Configure `connectionResets` and it will simply never fire without a custom
query wired in.

## The actual breach rule

A metric only counts as a breach if **both**:

- the Gateway path is over the configured absolute threshold, **and**
- the Gateway path is worse than the Ingress path right now.

```
breach = (gateway > threshold) AND (gateway > ingress)
```

(Throughput is the exception: it's a floor, not a ceiling — `thresholds.throughputDelta`
is a relative drop, converted to `ingress_throughput × (1 - delta)`, and the Gateway
path breaches if it falls under that floor.)

The second condition matters: if the Ingress path is *already* unhealthy (e.g. already
at 8% errors before any traffic even reaches the Gateway), rolling back wouldn't fix
anything — it would just move users back onto a backend that was already broken. The
rollback only triggers when moving traffic onto the Gateway made things measurably
worse.

A Prometheus query error never moves traffic on its own — it's logged, and the rollout
is left exactly where it was.

## What happens on a breach

- `status.completionPercentage` resets to **0**, not to `canary.initialPercentage`.
  The initial step is itself a percentage the migration already passed through, so it
  carries no evidence of being safe — 0% is the only share known to have worked
  (it's where the migration started).
- `status.phase` becomes `RolledBack`, with a `RolledBack` condition and a `Ready:
  False` condition, both naming the breached metric and its value vs. threshold.
- `status.rollbackGeneration` is stamped with `metadata.generation`. **While it
  matches**, the migration holds — Reconcile returns immediately, no further health
  checks, no retries. This is deliberate: re-running the rollout would put the canary
  right back on the percentage that just failed, and the next check would roll it back
  again, flapping user traffic on and off a broken path every few minutes.
- If [alerting](Alerting) is configured, the rollback fires a webhook notification.

## Resuming after a rollback

Edit the spec (anything that bumps `metadata.generation` — even a no-op label change
works, though fixing whatever actually broke is the point). The next reconcile clears
`rollbackGeneration`, flips the `RolledBack` condition to `False`/`Resumed`, and the
rollout restarts from wherever the time-based formula says it should be (see
[Rollout Strategies](Rollout-Strategies) — it does not restart from 0%; it computes
from elapsed time since `metadata.creationTimestamp`, which does not reset).
