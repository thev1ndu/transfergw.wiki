# Attaching to an Existing Gateway

By default (`generateGateway: true`), TransferGW creates and owns its own `Gateway`
named `<TransferGW name>-gateway`. Many clusters instead run **one shared Gateway**
holding the only public LoadBalancer IP, with many `HTTPRoute`s from different teams
attached to it. Creating a second Gateway there would sit at a `<pending>` address
forever — there's no spare LoadBalancer IP, and DNS is already pointed at the existing
one.

## The fields

```yaml
spec:
  conversion:
    gatewayClass: envoy-gateway
    gatewayName: main                    # the existing Gateway's name
    targetNamespace: envoy-gateway-system # the existing Gateway's namespace
    generateGateway: false                # never create or touch it
```

- `gatewayName` overrides the name TransferGW uses for the generated `HTTPRoute`'s
  `parentRef`. Without it, this defaults to `<TransferGW name>-gateway`.
- `generateGateway: false` means TransferGW never creates, updates, or takes ownership
  of that Gateway — it only creates the `HTTPRoute` that references it.
- `targetNamespace` must be the existing Gateway's actual namespace, since it also
  becomes the `HTTPRoute`'s `parentRef.namespace` when it differs from the Ingress's
  own namespace.

## Prerequisite: the Gateway must allow it

The existing Gateway's listener needs `allowedRoutes` permissive enough for your
Ingress's namespace and hostname:

```yaml
listeners:
  - name: http
    port: 80
    hostname: '*.example.com'
    allowedRoutes:
      namespaces: {from: All}   # or Selector, matching your Ingress's namespace
```

`from: All` authorizes any namespace's `HTTPRoute` to attach — **no `ReferenceGrant` is
needed** for this direction. `ReferenceGrant` is only required when an `HTTPRoute`'s
*backendRef* crosses namespaces, which doesn't happen here; the Gateway → Route
direction is authorized entirely by the listener's `allowedRoutes`.

## Verifying it worked

```bash
kubectl get httproute <name> -n <namespace> -o yaml
```

Check `spec.parentRefs` names the existing Gateway, and
`status.parents[].conditions` shows `Accepted: True` and `ResolvedRefs: True`.

## A worked example

See [`docs/RUNBOOK.md`](https://github.com/thev1ndu/transfergw/blob/main/docs/RUNBOOK.md)
in the repository for this exact scenario run end-to-end against a real cluster —
migrating an nginx-backed Ingress onto a shared Envoy Gateway holding the only public
IP, verified over a real domain.
