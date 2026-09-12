# Validating Webhook

TransferGW ships a `ValidatingWebhookConfiguration` for the `TransferGW`
resource itself. It's **off by default** — enabling it requires you to
provide a CA bundle, since the chart deliberately doesn't generate or manage
a TLS certificate for you (see [Enabling it](#enabling-it) below for why).

## What it checks, on every create/update

- **Unknown `gatewayClass`** — rejected. If `spec.conversion.gatewayClass`
  doesn't reference an existing `GatewayClass`, the migration would just
  build Gateways that never get accepted; better to fail at admission time
  than after reconciliation quietly stalls.
- **`gatewayName` already owned by another `TransferGW`** — rejected. Two
  `TransferGW` resources both set to `generateGateway: true` targeting the
  same `(namespace, name)` Gateway would fight over the same object. This
  check is namespace-aware: the same Gateway *name* in two different target
  namespaces is not a conflict, since Gateways are namespaced resources.
  Skipped entirely when `generateGateway: false` (attaching to an existing
  Gateway you manage yourself is exactly what that mode is for).
- **Empty selector** — warned, not rejected. A `TransferGW` whose selector
  currently matches zero Ingresses is valid (the set can grow later) but
  worth flagging in case it's a typo.

## Enabling it

```yaml
enableWebhooks: true
webhookCABundle: <base64 CA cert>
```

Both values are required — the `ValidatingWebhookConfiguration` template only
renders when *both* are set, so an upgrade never silently starts enforcing
admission control on an existing install. The chart does not generate a
self-signed certificate for you: provision one via cert-manager (recommended)
or your own process and pass its CA bundle in. This was a deliberate choice
over shipping a Helm-generated self-signed bootstrap cert, which raises its
own rotation and hot-reload questions that a first release shouldn't answer
under time pressure.

The controller only starts the webhook server when it's told to via the
`ENABLE_WEBHOOKS` environment variable (the same variable the chart already
provisioned unused, before this feature existed) — set by
`enableWebhooks` in the chart above.
