# Quickstart

This assumes TransferGW is already installed — see [Installation](Installation).

## 1. Find your GatewayClass

```bash
kubectl get gatewayclass
```

## 2. Label the Ingress(es) to migrate

```bash
kubectl label ingress my-ingress -n my-namespace migrate=true
```

## 3. Apply a TransferGW

```yaml
apiVersion: transfergw.t-1.dev/v1beta1
kind: TransferGW
metadata:
  name: my-migration
  namespace: my-namespace
spec:
  selector:
    namespaces: [my-namespace]
    ingressSelector: {matchLabels: {migrate: "true"}}
  conversion:
    gatewayClass: <your-gatewayclass>
    generateGateway: true
  rollout:
    mode: immediate
```

```bash
kubectl apply -f my-migration.yaml
```

`generateGateway: true` (the default) has TransferGW create and own a `Gateway` named
`<migration-name>-gateway`. If you already have a Gateway to attach to instead, see
[Attaching to an Existing Gateway](Attaching-to-an-Existing-Gateway).

## 4. Watch it migrate

```bash
kubectl get transfergw my-migration -n my-namespace -w
```

```
NAME             PHASE      PROGRESS   INGRESS   GATEWAY   AGE
my-migration     Complete   100                  100       8s
```

```bash
kubectl describe transfergw my-migration -n my-namespace
kubectl get httproute -n my-namespace
```

`rollout.mode: immediate` moves straight to 100%. `canary` and `gradual` ramp up over
time instead — see [Rollout Strategies](Rollout-Strategies).

## 5. What actually happened

- One `HTTPRoute` was generated per selected Ingress, translating its rules, backend,
  and (where possible) its annotations — see [Annotation Translation](Annotation-Translation).
- A `Gateway` was created (or reused, if attaching to an existing one) with a listener
  per distinct TLS secret referenced by the selected Ingresses.
- The original Ingress was **not modified or deleted**. Both paths serve the same
  backend side by side; moving real client traffic (DNS or load-balancer change) is a
  deliberate step you take yourself once you're satisfied.

## Before you apply it for real

[Preview Command](Preview-Command) shows you the exact `Gateway`/`HTTPRoute` YAML a
`TransferGW` would generate, against your live cluster's Ingresses, without creating
anything — not even the `TransferGW` itself.
