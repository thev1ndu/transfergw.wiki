# Installation

## Prerequisites

- Kubernetes 1.26+
- Helm 3+
- [Gateway API CRDs](https://gateway-api.sigs.k8s.io/guides/#installing-gateway-api) installed
- A Gateway API implementation running with a `GatewayClass` already registered (e.g.
  [Envoy Gateway](https://gateway.envoyproxy.io/), Istio)

## Install via the classic Helm repo

```bash
helm repo add transfergw https://thev1ndu.github.io/transfergw
helm repo update

helm install transfergw transfergw/transfergw \
  --namespace transfergw --create-namespace
```

## Install via OCI

```bash
helm install transfergw oci://ghcr.io/thev1ndu/helm-charts/transfergw \
  --version 1.0.0 --namespace transfergw --create-namespace
```

## Verify

```bash
kubectl rollout status deployment/transfergw-controller -n transfergw
kubectl get crd transfergws.transfergw.t-1.dev
kubectl logs -n transfergw deployment/transfergw-controller --tail=20
```

The log should end with `starting manager`. Two replicas are expected by default
(leader election is on, so only one is actively reconciling at a time).

## Values

| Key | Default | Description |
|---|---|---|
| `namespace` | `transfergw` | Namespace the chart installs into |
| `createNamespace` | `true` | Create that namespace |
| `image.repository` | `thev1ndu/transfergw` | Controller image (Docker Hub) |
| `image.tag` | `latest` | Image tag — pin to a `sha-<commit>` tag for reproducible installs |
| `image.pullPolicy` | `IfNotPresent` | |
| `replicaCount` | `2` | Controller replicas |
| `resources.requests` / `resources.limits` | 100m/128Mi, 500m/512Mi | |
| `logLevel` | `info` | |
| `enableWebhooks` | `true` | |
| `alerting.enabled` | `false` | Cluster-wide default rollback webhook — see [Alerting](Alerting) |
| `alerting.webhookUrl` | `""` | |
| `metricsBindAddress` | `:8080` | |
| `healthProbeBindAddress` | `:8081` | |
| `webhookPort` | `9443` | |
| `leaderElection.enabled` | `true` | |
| `podDisruptionBudget.enabled` | `true` | |
| `rbac.create` | `true` | |
| `serviceAccount.create` | `true` | |
| `crd.install` | `true` | Install the `TransferGW` CRD |

Override with `--set` or `-f custom-values.yaml`:

```bash
helm install transfergw transfergw/transfergw \
  --namespace transfergw --create-namespace \
  --set image.tag=sha-a8fe786 \
  --set replicaCount=3
```

## Enabling health-based rollback (optional)

Health-based automatic rollback (see [Health-Based Rollback](Health-Based-Rollback))
needs a Prometheus endpoint, which is not exposed as a Helm value yet — pass it as a
controller flag or environment variable directly:

```bash
kubectl set env deployment/transfergw-controller -n transfergw \
  TRANSFERGW_PROMETHEUS_URL=http://prometheus.monitoring.svc:9090
```

or set `--prometheus-url` if you're templating the Deployment yourself. Leaving it
unset disables health-based rollback entirely — everything else works the same.

## Uninstall

```bash
helm uninstall transfergw -n transfergw
```

This does not delete any `TransferGW` resources or the `Gateway`/`HTTPRoute` objects
they generated. Remove those first for a clean teardown:

```bash
kubectl delete transfergw --all -A
```
