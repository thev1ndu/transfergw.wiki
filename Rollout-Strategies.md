# Rollout Strategies

`spec.rollout.mode` is one of `immediate`, `canary`, or `gradual`.

## `immediate`

```yaml
rollout:
  mode: immediate
```

100% on the first reconcile after at least one Ingress converts successfully.

## `canary` (and `gradual` — currently identical)

```yaml
rollout:
  mode: canary
  canary:
    initialPercentage: 25   # default 25
    increment: 25            # default 25
    stepDuration: 1h          # default 1h
```

Percentage is computed as:

```
percentage = initialPercentage + increment × floor(time since creation / stepDuration)
```

capped at 100. **This is purely time-based**, not step-based or reconcile-based: if the
controller is down for 3 hours, or a lifecycle hook holds the rollout for 3 hours (see
[Lifecycle Hooks](Lifecycle-Hooks)), the percentage jumps straight to whatever the
formula computes for the elapsed wall-clock time the moment reconciling resumes — it
does not replay each intermediate step.

`spec.rollout.gradual.{totalDuration,step}` exists in the schema but is currently
**not read** — setting `mode: gradual` runs the exact same formula as `canary`, using
`spec.rollout.canary.*` (or its defaults) regardless.

## Pausing

```yaml
rollout:
  paused: true
```

Reconciling is skipped entirely — no conversion, no rollout progress, no health
checks, no lifecycle hooks. Nothing about the migration changes while paused.

## Holding vs. pausing

A few other things also stop the rollout from advancing, distinct from `paused`:

- **`Pending`** phase: a blocking lifecycle hook (`PreConversion` or `PreRollout`)
  hasn't approved yet. Retries every reconcile. See [Lifecycle Hooks](Lifecycle-Hooks).
- **`RolledBack`** phase: a health threshold was breached. Held at 0% until you edit
  the spec (bumping `metadata.generation`) — see [Health-Based Rollback](Health-Based-Rollback).

Both resolve automatically once their condition is satisfied (hook approves, or you
edit the spec after a rollback); you don't need to toggle `paused` for either.
