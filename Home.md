# TransferGW Wiki

TransferGW is a Kubernetes operator that migrates `Ingress` resources to the
[Gateway API](https://gateway-api.sigs.k8s.io/) without a rip-and-replace cutover. A
single `TransferGW` custom resource selects a set of Ingresses, converts them into
`Gateway`/`HTTPRoute` objects, and shifts traffic to the new stack at a controlled
percentage — the original Ingress is left untouched throughout, and the actual DNS/LB
cutover is a deliberate step you take yourself when satisfied.

- Source: [github.com/thev1ndu/transfergw](https://github.com/thev1ndu/transfergw)
- Chart: [Artifact Hub](https://artifacthub.io/packages/search?repo=transfergw) ·
  `oci://ghcr.io/thev1ndu/helm-charts/transfergw`
- Image: [Docker Hub](https://hub.docker.com/r/thev1ndu/transfergw) `thev1ndu/transfergw`
- License: Apache 2.0

## Pages

- **[Installation](Installation)** — Helm install, values, verifying the controller is up
- **[Quickstart](Quickstart)** — label an Ingress, apply a `TransferGW`, watch it migrate
- **[API Reference](API-Reference)** — every `spec`/`status` field, and which ones are
  actually wired up versus schema-only today
- **[Rollout Strategies](Rollout-Strategies)** — immediate, canary, gradual
- **[Health-Based Rollback](Health-Based-Rollback)** — Prometheus-backed automatic rollback
- **[Alerting](Alerting)** — webhook notification on rollback
- **[Lifecycle Hooks](Lifecycle-Hooks)** — pre/post conversion and rollout webhooks
- **[Annotation Translation](Annotation-Translation)** — full ingress-nginx and
  cert-manager annotation coverage
- **[Advanced Conversion](Advanced-Conversion)** — named ports, canary merging,
  GRPCRoute generation, overlap detection
- **[Validating Webhook](Validating-Webhook)** — optional admission checks on
  `TransferGW` create/update
- **[Attaching to an Existing Gateway](Attaching-to-an-Existing-Gateway)** — reusing a
  shared Gateway instead of creating a new one
- **[Preview Command](Preview-Command)** — see the generated Gateway/HTTPRoute before
  applying anything
- **[Troubleshooting](Troubleshooting)** — common failure modes and how to read them

## Project status

TransferGW is under active development. See the
[README](https://github.com/thev1ndu/transfergw#project-status) for the current
capability checklist.
