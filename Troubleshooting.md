# Troubleshooting

## No HTTPRoute appears

```bash
kubectl describe tgw <name> -n <namespace>
kubectl logs -n transfergw deployment/transfergw-controller --tail=100
```

Usual causes: the Ingress is missing the label `selector.ingressSelector` matches;
its namespace isn't in `selector.namespaces`; its class isn't in
`selector.ingressClasses`; or the backend uses a named Service port (Gateway API
`HTTPBackendRef` requires a port number, not a name).

## `Phase: Failed`

At least one selected Ingress could not be converted — `status.issues` names the
Ingress and the reason. The percentage is deliberately held at 0 rather than advancing
over a partial conversion.

## `Phase: Pending`

A blocking lifecycle hook (`preConversion` or `preRollout`) hasn't approved yet. Check
the `HookPreConversion`/`HookPreRollout` condition's message, and confirm the hook
endpoint is reachable and returning 2xx. See [Lifecycle Hooks](Lifecycle-Hooks).

## `Phase: RolledBack`

A health threshold was breached. The `RolledBack` condition names the metric and its
value vs. threshold. This holds deliberately until you edit the spec — see
[Health-Based Rollback](Health-Based-Rollback).

## Gateway `Programmed: False` with `AddressNotAssigned`

Not necessarily a failure. If the cluster has no LoadBalancer provisioner, the proxy
Service never gets an external IP and the Gateway can't be assigned an address —
routing still works on the cluster IP.

```bash
kubectl get gateway <gateway-name> -n <namespace> \
  -o jsonpath='{range .status.conditions[*]}{.type}={.status} ({.reason}){"\n"}{end}'
```

`Accepted=True` plus a `<pending>` external IP on the underlying proxy Service confirms
this. Test with an in-cluster `curl` instead of a public address, or install a
LoadBalancer provisioner (e.g. MetalLB) if you need a real external IP.

## Gateway `Programmed: False` for any other reason

```bash
kubectl get gateway <gateway-name> -n <namespace> -o yaml | grep -A15 conditions
```

If `Accepted` is also `False`, it's usually a missing or mismatched `GatewayClass` —
confirm `spec.conversion.gatewayClass` matches `kubectl get gatewayclass`.

## Controller pod `ImagePullBackOff`

The image (`thev1ndu/transfergw`) is public on Docker Hub, and the chart itself pulls
from `ghcr.io` (OCI) — an `ImagePullBackOff` usually means egress to one or both is
blocked. Mirror the image into your own registry if so:

```bash
docker pull thev1ndu/transfergw:latest
docker tag thev1ndu/transfergw:latest <your-registry>/transfergw:latest
docker push <your-registry>/transfergw:latest

helm upgrade transfergw oci://ghcr.io/thev1ndu/helm-charts/transfergw \
  --version 1.0.0 -n transfergw \
  --set image.repository=<your-registry>/transfergw \
  --set image.tag=latest
```

## Controller crash-loops on failed liveness probe

Symptom — pods restart every ~30s, events show:

```
Liveness probe failed: Get "http://10.x.x.x:8081/healthz": connect: connection refused
```

If the logs show the manager starting fine (`Successfully acquired lease`, `Starting
workers`, `Serving metrics server`) but **no line about the health probe binding**,
you're running a build from before commit `4842aa2` ("bind the health probe server so
the controller stays up") — the manager works, but nothing answers on `:8081` and the
kubelet kills the pod.

Almost always a stale cached `latest`. Pin to any newer tag:

```bash
helm upgrade transfergw oci://ghcr.io/thev1ndu/helm-charts/transfergw \
  --version 1.0.0 -n transfergw \
  --set image.tag=<a recent sha-* tag>

kubectl rollout status deployment/transfergw-controller -n transfergw
```

Confirm which image the pods actually run:

```bash
kubectl get pods -n transfergw -o jsonpath='{.items[*].spec.containers[*].image}{"\n"}'
```

## `helm install` fails with `docker-credential-desktop: executable file not found`

Helm reads `~/.docker/config.json` for registry credentials. If it sets
`"credsStore": "desktop"` but Docker Desktop isn't installed or on your `PATH`, the pull
fails before reaching the network — even though nothing here needs authentication.
Common on machines that once had Docker Desktop installed.

Unblock without touching your existing config:

```bash
export DOCKER_CONFIG=$(mktemp -d) && echo '{"auths":{}}' > $DOCKER_CONFIG/config.json
```

Or remove the `credsStore` line from `~/.docker/config.json` permanently if `auths` is
otherwise empty.

## In-cluster `curl` checks fail with a NetworkPolicy denial

Clusters with default-deny policies block ad-hoc debug pods. Either add a temporary
egress allowance for the namespace you're testing in, or check with `kubectl
port-forward` against the relevant Services instead of a debug pod.
