---
marp: true
theme: custom-theme
paginate: true
backgroundColor: #ffffff
---

# Kubernetes Ingress, OpenShift Routes & API Gateway

<img src="images/logo.svg" alt="K8s School Logo" width="50%">

---

## Overview: Traffic Ingress in Kubernetes Ecosystems

Three generations of solutions for exposing services to the outside world:

| Technology | Origin | Status |
|---|---|---|
| **OpenShift Route** | Red Hat (2014) | Stable, OpenShift only |
| **Kubernetes Ingress** | Kubernetes core (2015) | Stable, frozen (no new features) |
| **Gateway API** | Kubernetes SIG-Network (2022) | GA, recommended |

> **Key Trend**: OpenShift supports the Gateway API since 4.19 (GA), next to Routes. The implementation is based on OpenShift Service Mesh 3 (Istio), managed by the Ingress Operator.

---

<!-- _class: small -->

## OpenShift Route — Concepts

### What is an OpenShift Route?

A **Route** is an OpenShift-specific resource (not part of Kubernetes core) that exposes a Service externally via a hostname.

**Architecture**:

```
Internet ──▶ HAProxy Router (OpenShift) ──▶ Service ──▶ Pods
                    │
              (hostname matching,
               TLS termination,
               weight-based split)
```

- **Router**: An HAProxy-based component deployed by the Ingress Operator as a Deployment (`router-default`), often on infra nodes
- **Namespace-scoped**: Routes live within a project (namespace)
- **TLS modes**: `edge`, `passthrough`, `re-encrypt`
- **Traffic Splitting**: Native `alternateBackends` for A/B or canary deployments

---

## OpenShift Route — YAML Example

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: my-app-route
  namespace: production
spec:
  host: myapp.apps.cluster.example.com
  to:
    kind: Service
    name: my-app-service
    weight: 90
  alternateBackends:
  - kind: Service
    name: my-app-canary
    weight: 10
  port:
    targetPort: 8080
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
    certificate: |
      -----BEGIN CERTIFICATE-----
      ...
    key: |
      -----BEGIN PRIVATE KEY-----
      ...
```

---

## Kubernetes Ingress — Concepts

### What is a Kubernetes Ingress?

**Ingress** is a native Kubernetes API resource that manages external HTTP/HTTPS access to Services based on rules (host, path).

**Architecture**:

```
Internet ──▶ LoadBalancer (cloud) ──▶ Ingress Controller ──▶ Service ──▶ Pods
                                          │
                                   (nginx, traefik,
                                    haproxy, AWS ALB...)
```

- **Controller-agnostic**: The `Ingress` resource is a spec; the implementation is pluggable via **IngressClass**
- **HTTP/HTTPS only**: No TCP/UDP routing natively (requires controller-specific annotations)
- **Annotations-heavy**: Advanced features (rate limiting, auth, rewrites) use implementation-specific annotations

---

## Kubernetes Ingress — YAML Example

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - myapp.example.com
    secretName: myapp-tls-secret
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
```

---

## Kubernetes Ingress — ⚠️ Limitations

- Support only HTTP/HTTPS
- Traffic splitting, retries, circuit breaking, and header-based routing require controller-specific annotations — there is no standard.
- The API is **frozen**: the new features go to the Gateway API
- The most used controller, **ingress-nginx**, was [retired in March 2026](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/): no more releases, nor security fixes

---

## Gateway API — Concepts

### What is the Gateway API?

The **Gateway API** is the next-generation Kubernetes networking API designed to succeed Ingress. On OpenShift, it is also the standard alternative to Routes. It is **role-oriented**, **expressive**, and **extensible**.

---

### Gateway API — Architecture

```
Internet
   │
   ▼
GatewayClass         ← Cluster Admin (defines the implementation)
   │
   ▼
Gateway              ← Infrastructure Team (defines listeners/ports/TLS)
   │
   ▼
HTTPRoute / TCPRoute ← Developer (defines routing rules per app)
   │
   ▼
Service ──▶ Pods
```

- **Role separation**: Three distinct resources map to three organizational roles
- **Expressive routing**: Header matching, traffic weighting, redirects, and rewrites are first-class
- **Multi-protocol**: HTTP, HTTPS, TCP, TLS, GRPC routes
- **Portable**: Annotations no longer needed for advanced features

---

## Gateway API — Resource Model

### The Three Core Resources

| Resource | Owner | Responsibility |
|---|---|---|
| `GatewayClass` | Cluster Admin | Selects the controller implementation (e.g., `nginx`, `istio`, `envoy`) |
| `Gateway` | Platform Team | Defines entry points: listeners, ports, TLS certificates |
| `HTTPRoute` | Developer | Defines routing rules: hosts, paths, headers, weights |

---

## Gateway API — Key Advantages over Ingress

- **No more annotation sprawl**: Advanced features are in the spec, not annotations
- **Traffic splitting**: Native `weight` field on `backendRefs`
- **Header manipulation**: Add/remove/modify request/response headers
- **Cross-namespace routing**: `HTTPRoute` in namespace A can attach to a `Gateway` in namespace B, if its `allowedRoutes` accept it. A `ReferenceGrant` is needed to target a Service or a Secret of another namespace

---

## Gateway API — YAML Example (1/3): GatewayClass

```yaml
# Cluster Admin: defines the implementation
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: envoy-gateway
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

---

## Gateway API — YAML Example (2/3): Gateway

```yaml
# Platform Team: defines the entry point
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: prod-gateway
  namespace: infra
spec:
  gatewayClassName: envoy-gateway
  listeners:
  - name: https
    port: 443
    protocol: HTTPS
    tls:
      mode: Terminate
      certificateRefs:
      - name: wildcard-tls-secret
        namespace: infra
    allowedRoutes:
      namespaces:
        from: All
```

---

<!-- _class: small -->

## Gateway API — YAML Example (3/3): HTTPRoute with Traffic Splitting

```yaml
# Developer: defines routing rules for their application
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: my-app-route
  namespace: production
spec:
  parentRefs:
  - name: prod-gateway
    namespace: infra
  hostnames:
  - "myapp.example.com"
  rules:
  # Canary: 10% traffic to v2
  - matches:
    - path:
        type: PathPrefix
        value: /api
    backendRefs:
    - name: api-service-v1
      port: 8080
      weight: 90
    - name: api-service-v2
      port: 8080
      weight: 10
```

---

## Gateway API on OpenShift

### Next to Routes, not instead of them

Red Hat now supports the standard Gateway API next to the proprietary `Route` resource:

- **Standardization**: Avoid vendor lock-in; align with the upstream Kubernetes ecosystem
- **OpenShift Service Mesh v3**: Built on **Istio** + Gateway API (ingress and mesh traffic)
- **Routes are not deprecated**: they remain supported, no forced migration
- **To enable it**: create a `GatewayClass` with the controller `openshift.io/gateway-controller/v1`, the Ingress Operator installs the rest

### Timeline

```
Before OpenShift 4.19  ──▶ Routes + Ingress
OpenShift 4.19+        ──▶ Gateway API GA, next to Routes + Ingress
```

---

<!-- _class: small -->

## Comparison Summary

| Feature | OpenShift Route | Kubernetes Ingress | Gateway API |
|---|---|---|---|
| **Scope** | OpenShift only | All Kubernetes | All Kubernetes |
| **API group** | `route.openshift.io` | `networking.k8s.io` | `gateway.networking.k8s.io` |
| **Role separation** | No | No | Yes (3 resources) |
| **Traffic splitting** | Yes (native) | Annotation-based | Yes (native) |
| **TCP/UDP routing** | Passthrough only | No (core spec) | Yes (TCPRoute) |
| **Header routing** | Limited | Annotation-based | Yes (native) |
| **gRPC support** | No | No | Yes (GRPCRoute) |
| **Portability** | None | Medium | High |
| **Maturity** | Stable | Stable | GA (v1.0, 2023) |
| **Future** | Maintained | Frozen | **Recommended** |

---

## Summary

### Key Takeaways

- **OpenShift Route**: Powerful but proprietary. TLS modes (`edge`, `passthrough`, `re-encrypt`) and native traffic splitting. Still supported, next to the Gateway API (GA since OpenShift 4.19).

- **Kubernetes Ingress**: Widely supported, but limited and frozen. Relies on controller-specific annotations for advanced features, leading to portability issues between implementations.

- **Gateway API**: The future of Kubernetes ingress. Role-oriented design separates concerns between cluster admins, platform teams, and developers. Expressive, portable, and multi-protocol.

### Recommended Path

> For new deployments, use the **Gateway API**. On OpenShift, existing Routes can stay: no forced migration. If you run ingress-nginx, plan a migration now.
