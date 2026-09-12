# Annotation Translation

Every annotation registered here gets an explicit outcome — a real Gateway API filter,
or a specific warning explaining why there isn't one. Nothing falls through as a
generic "unknown annotation" message; an annotation under one of the vendor prefixes
below with no entry in its table is the only case that produces the generic warning.

`spec.conversion.annotationPolicy.drop` (a list of exact annotation keys) suppresses
translation and the warning entirely for that key.

## `nginx.ingress.kubernetes.io/*`

### Translated to a real Gateway API filter

| Annotation | Becomes |
|---|---|
| `rewrite-target` | `URLRewrite` (prefix replace). Capture groups (`$1`, `()`) can't be expressed — warns instead. |
| `ssl-redirect`, `force-ssl-redirect` | `RequestRedirect{scheme: https}` when `"true"`. `"false"` needs no filter — not redirecting is already the default. |
| `permanent-redirect` | `RequestRedirect`, status 301, to the parsed target URL. |
| `temporal-redirect` | `RequestRedirect`, status 302. |
| `app-root` | `RequestRedirect` (full-path). Approximated across every path on the rule, not just `/` — an info issue notes this. |
| `x-forwarded-prefix` | `RequestHeaderModifier` (sets the header). |

### No safe automatic translation — explicit warning with guidance

| Annotation | Why |
|---|---|
| `auth-type`, `auth-url`, `auth-secret`, `auth-realm`, `auth-signin`, `auth-response-headers`, `auth-snippet` | No core Gateway API auth filter equivalent |
| `limit-rps`, `limit-rpm`, `limit-burst-multiplier`, `limit-connections` | Rate limiting needs your implementation's policy CRD |
| `whitelist-source-range` | IP allowlisting needs your implementation's policy CRD |
| `enable-cors`, `cors-allow-origin`, `cors-allow-methods`, `cors-allow-headers`, `cors-allow-credentials`, `cors-expose-headers`, `cors-max-age` | Gateway API has a core `CORS` filter — configure it directly on the `HTTPRoute` |
| `proxy-body-size`, `proxy-connect-timeout` | Needs your implementation's traffic policy CRD |
| `proxy-read-timeout`, `proxy-send-timeout` | `HTTPRouteRule.timeouts.backendRequest` is the Gateway API equivalent |
| `backend-protocol` | Set the backend Service's `appProtocol` instead |
| `canary`, `canary-weight`, `canary-by-header`, `canary-by-cookie` | Gateway API expresses canaries as weighted `backendRefs` on one route, not a second annotated Ingress |
| `affinity`, `session-cookie-name`, `session-cookie-hash` | Needs your implementation's session-affinity policy CRD |
| `configuration-snippet`, `server-snippet`, `stream-snippet` | No raw-config escape hatch in Gateway API |
| `custom-http-errors` | Needs your implementation's custom-error-response policy CRD |
| `default-backend` | Add an explicit catch-all `HTTPRoute` rule (path prefix `/`) instead |
| `service-upstream` | Gateway API always routes through the Service; has no effect |
| `upstream-vhost` | Gateway API filters can't rewrite the Host header |
| `ssl-passthrough` | Configure a `protocol: TLS` listener on the Gateway instead |

## `cert-manager.io/*`

| Annotation | Outcome |
|---|---|
| `cluster-issuer`, `issuer` | Info issue: this applies to the Gateway listener, not the `HTTPRoute` — move it onto the Gateway resource |

## `appgw.ingress.kubernetes.io/*` (Azure Application Gateway Ingress Controller)

This is the Azure-specific ingress controller (AGIC). An AKS cluster running plain
ingress-nginx instead uses `nginx.ingress.kubernetes.io/*`, already covered above,
regardless of cloud provider.

**No rate-limit annotation exists here on purpose.** Application Gateway has no
per-Ingress request-rate-limit knob — rate limiting there is done via a WAF_v2 policy
or Azure Front Door, neither of which is expressible as an Ingress annotation, so there
is nothing to translate.

### Translated to a real Gateway API filter

| Annotation | Becomes |
|---|---|
| `ssl-redirect` | `RequestRedirect{scheme: https}` when `"true"` |
| `backend-path-prefix` | `URLRewrite` (prefix replace) — a plain literal path, unlike nginx's capture-group `rewrite-target`, so no extra validation is needed |

### No safe automatic translation — explicit warning with guidance

| Annotation | Why |
|---|---|
| `backend-hostname` | Gateway API filters can't rewrite the Host header |
| `backend-protocol` | Set the backend Service's `appProtocol` instead |
| `request-timeout` | `HTTPRouteRule.timeouts.backendRequest` is the Gateway API equivalent |
| `appgw-ssl-certificate`, `appgw-ssl-profile`, `appgw-trusted-root-certificate` | TLS applies to the Gateway listener, not the `HTTPRoute` |
| `health-probe-hostname`, `health-probe-port`, `health-probe-path`, `health-probe-status-codes`, `health-probe-interval`, `health-probe-timeout`, `health-probe-unhealthy-threshold` | Needs your implementation's health-check policy CRD |
| `cookie-based-affinity`, `cookie-based-affinity-distinct-name` | Needs your implementation's session-affinity policy CRD |
| `connection-draining`, `connection-draining-timeout` | Needs your implementation's traffic policy CRD |
| `use-private-ip` | Gateway/infrastructure-level concern, not an `HTTPRoute` one |
| `override-frontend-port` | Gateway listener port concern, not an `HTTPRoute` one |
| `waf-policy-for-path` | Needs your implementation's WAF/security policy CRD |
| `rewrite-rule-set`, `rewrite-rule-set-custom-resource` | Can express arbitrary rewrites that don't map to one filter — reproduce the specific rule(s) with `URLRewrite`/`RequestHeaderModifier` instead |
| `hostname-extension` | Add the extra hostname(s) directly to the generated `HTTPRoute`'s `spec.hostnames` instead |

## Adding support for another annotation

Each vendor is its own Go package under `internal/conversion/annotations/`
(`nginx/`, `certmanager/`, `appgw/`), each exporting a `Prefix` and a flat
`Translators` map from annotation key to `annotation.Translator` (the shared
interface lives in `internal/conversion/annotation/`, a small leaf package
both the engine and every vendor package import — this is what avoids an
import cycle between the engine and its vendor packages). Adding a new vendor
or annotation is a self-contained change to that one package's directory — a
good first PR into this project.
