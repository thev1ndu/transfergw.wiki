# Lifecycle Hooks

`spec.lifecycle.hooks` lets an external system gate or observe specific points in a
migration — useful when Ingress selectors and rollout percentages alone can't express
"a human or another system needs to sign off here."

```yaml
spec:
  lifecycle:
    hooks:
      preConversion: {url: "https://approvals.example.com/pre-conversion"}
      postConversion: {url: "https://notify.example.com/converted"}
      preRollout: {url: "https://approvals.example.com/pre-rollout"}
      postRollout: {url: "https://notify.example.com/complete"}
```

Each is independent — set any subset.

## The four stages

| Stage | Blocking? | Fires |
|---|---|---|
| `preConversion` | **Yes** | Before selecting or converting any Ingress. Nothing touches the cluster until it approves. |
| `postConversion` | No | Once `HTTPRoute`s exist. Notify-only — there's nothing left to hold back. |
| `preRollout` | **Yes, once** | Before the first move off 0% traffic. |
| `postRollout` | No | Once the migration reaches 100%. Notify-only. |

### `preConversion`

Blocks everything. A non-2xx response holds the migration in a new `Pending` phase and
retries every reconcile (~30s) until it gets a 2xx.

Use cases: reject a migration whose selected Ingresses use a banned annotation, or
whose target namespace isn't on an approved list, before generating anything.

### `preRollout`

Blocks the *first* move away from 0% traffic only. Once it approves, it is **not
re-checked on every subsequent canary/gradual step** — the time-based rollout schedule
in [Rollout Strategies](Rollout-Strategies) takes over unattended for the rest of the
migration.

Use case: "don't send real traffic to the Gateway until on-call acks it," without
needing a human to ack every single percentage increment afterward.

### `postConversion` / `postRollout`

Fire-and-forget notifications. Use cases: log the event to an audit system, kick off a
smoke-test suite once routes exist, update a status page once rollout completes.

## How the webhook is called

A single HTTP POST, JSON body:

```json
{"migration": "namespace/name", "stage": "PreConversion", "time": "2026-01-01T00:00:00Z"}
```

- **2xx response → proceed.**
- **Anything else (including an unreachable endpoint) → hold**, logged, retried next
  reconcile.
- 10 second request timeout. **A hook gating on human approval must respond
  immediately** with "not yet" (any non-2xx) and let TransferGW poll again — it must
  not hold the HTTP request open waiting for a person to click something, since that
  would stall the reconciler.

## Not re-invoked every reconcile

Once a hook approves, its outcome is recorded as a condition
(`HookPreConversion`/`HookPreRollout`) stamped with the `metadata.generation` it was
evaluated against. As long as the generation hasn't changed, the hook is **not called
again** — only once the spec is edited does it re-fire. This is what keeps `preRollout`
from re-checking on every canary step, and keeps an approved `preConversion` from
hammering the same endpoint every 30 seconds for the life of the migration.

## If no HookCaller is wired

The controller binary always wires a real webhook caller, so this only matters for
custom builds/tests: a hook configured with nothing to call it **fails open** (treated
as approved, logged once) rather than blocking a migration nobody intended to gate —
the same fail-open choice made for [health-based rollback](Health-Based-Rollback)
without a metrics source configured.
