# Advanced Conversion

Beyond annotation translation, the engine and controller handle four things
that need more than a single Ingress in isolation to get right.

## Named Service backend ports

An Ingress backend can reference a Service port by name instead of number
(`backend.service.port.name: http` instead of `port.number: 80`). The
controller resolves this via a live lookup of the backend Service, matching
the named port to its actual number, instead of failing the conversion
outright. If the Service or the named port doesn't exist, that one path fails
with a specific error rather than silently producing a broken `HTTPRoute`.

This lookup is injected as a `conversion.PortResolver` — the controller wires
one backed by a real `client.Client` Service lookup; the `preview` command
wires an equivalent standalone one against whatever kubeconfig it's pointed
at.

## `backend-protocol: GRPC` → `GRPCRoute`

If any backend on an Ingress sets `nginx.ingress.kubernetes.io/backend-protocol`
or `appgw.ingress.kubernetes.io/backend-protocol` to `GRPC` (case-insensitive),
the whole Ingress is converted to a `GRPCRoute` instead of an `HTTPRoute` —
structurally, before any annotation translation runs.

The generated route has **no `matches`** on its rule. Per the Gateway API
spec, an absent `matches` list means "match every request," which is the
closest honest equivalent to an Ingress path that was never gRPC-method-aware
in the first place — there's no reliable way to turn an Ingress path like
`/mypackage.MyService` into a `GRPCMethodMatch{service, method}` pair without
guessing. When the original path isn't empty or `/`, an info issue notes that
the path wasn't preserved, so nothing is silently dropped.

`GRPCRoute`s are pruned on cleanup the same way `HTTPRoute`s are, via the
same `transfergw.t-1.dev/managed-by` label.

## nginx canary Ingress pairs

nginx expresses a canary rollout as **two Ingresses**: a primary, and a
second one annotated `nginx.ingress.kubernetes.io/canary: "true"` plus
`canary-weight: "N"`, sharing the same host and path. Gateway API expresses
the same effect as **one `HTTPRoute`** with two weighted `backendRefs`.

When the selected Ingress set contains such a pair — same namespace, same
single host, same single path, a valid `canary-weight` between 0 and 100 —
the controller merges them into one `HTTPRoute`: the canary backend gets
`weight: N`, the primary backend gets `weight: 100-N`. The canary Ingress is
not converted on its own.

This merge is deliberately narrow. Anything more complex than a single
host/path pair — multiple paths, no valid weight, more than one candidate
pairing — falls back to converting the canary Ingress normally, which
produces the pre-existing "no core equivalent for `canary`" warning instead
of a silent partial merge.

## Overlapping host+path detection

If two or more selected Ingresses declare the same `host` + `path` +
`pathType` but point at *different* backends, that's very likely a
misconfiguration (whichever Ingress the underlying LB happens to evaluate
last wins, silently). The controller reports this as a warning-severity
`ConversionIssue` on the `TransferGW` status, naming the conflicting
Ingresses.

Canary pairs (see above) are exempted from this check — a primary and its
paired canary deliberately share host+path, and that's the *reason* they're
mergeable, not a conflict.
