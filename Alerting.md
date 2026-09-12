# Alerting

TransferGW notifies a webhook when a [health-based rollback](Health-Based-Rollback)
happens. This is the only alerting channel currently implemented — Slack integration is
listed in the README as planned, not built.

## Per-migration

```yaml
spec:
  monitoring:
    alerting:
      enabled: true
      webhookUrl: https://hooks.example.com/rollback
```

An explicit `enabled: false` always suppresses alerting for that migration, even if a
cluster-wide default webhook (below) is configured.

## Cluster-wide default

Set a default webhook at the chart level for any migration that leaves
`spec.monitoring.alerting` unset entirely:

```yaml
# values.yaml
alerting:
  enabled: true
  webhookUrl: "https://hooks.example.com/rollback"
```

A migration's own `spec.monitoring.alerting` — including an explicit `enabled: false`
— always overrides this default.

## Payload

A single JSON POST, `Content-Type: application/json`:

```json
{
  "migration": "namespace/name",
  "phase": "RolledBack",
  "reason": "ThresholdBreached",
  "message": "Rolled back to 0%: error rate 0.42 exceeds 0.05",
  "time": "2026-01-01T00:00:00Z"
}
```

## Delivery semantics

- 5 second request timeout.
- A delivery failure (timeout, connection error, non-2xx response) is logged, never
  returned as a reconcile error — the rollback already happened and is already recorded
  in `status`, so a webhook being down shouldn't trigger reconcile backoff over
  something reconciling can't fix. There's no retry beyond that single attempt per
  rollback event.
