# Preview Command

`kubectl apply --dry-run` cannot show you the `Gateway`/`HTTPRoute` a `TransferGW`
would generate:

- **Client-side dry-run** never contacts the API server at all.
- **Server-side dry-run** validates the object but never persists it — and with
  nothing persisted, there's no watch event, so the controller's `Reconcile` (which
  only fires on watch events) never runs. The generated resources only exist because
  `Reconcile` ran; no dry-run of the `TransferGW` itself can trigger that logic.

`cmd/preview` is the actual dry-run: it runs the exact same Ingress-selection and
conversion logic the controller uses, directly against your cluster's real Ingresses,
and prints the result — without creating anything, not even the `TransferGW`.

## Usage

Requires a checkout of the [source repository](https://github.com/thev1ndu/transfergw)
(it's a Go command, not part of the Helm chart) and a working `kubectl` context:

```bash
git clone https://github.com/thev1ndu/transfergw.git
cd transfergw

go run ./cmd/preview -f path/to/my-migration.yaml
```

or, using the Makefile target:

```bash
make preview FILE=path/to/my-migration.yaml
```

`my-migration.yaml` is a `TransferGW` manifest you're considering — write it, but
don't `kubectl apply` it yet.

## What it prints

- To **stdout**: the `Gateway` (if `generateGateway: true`) and one `HTTPRoute` per
  matched Ingress, as real YAML.
- To **stderr**: how many Ingresses matched the selector, and every conversion issue
  (warnings, info notes) that would be recorded on `status.issues` — see
  [Annotation Translation](Annotation-Translation) for what generates these.

```
# 1 Ingress(es) matched the selector
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: sample-nginx
  namespace: demo
spec:
  hostnames: [testing.example.com]
  parentRefs:
    - name: main
      namespace: envoy-gateway-system
  rules:
    - backendRefs: [{name: sample-nginx, port: 80}]
      matches: [{path: {type: PathPrefix, value: /}}]
```

## What it respects

It reads the manifest's `spec.conversion` exactly as the controller would, including
`gatewayName`/`generateGateway: false` for [attaching to an existing
Gateway](Attaching-to-an-Existing-Gateway) — the preview's `parentRefs` will correctly
show the existing Gateway's name, not a made-up one.
