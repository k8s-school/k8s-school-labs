---
title: 'Gateway API: canary release and A/B testing'
date: 2026-10-21T08:00:00+02:00
draft: false
weight: 153
tags: ["kubernetes", "Gateway API", "canary", "A/B testing", "OpenShift"]
---

## Objective

The [Gateway API](https://gateway-api.sigs.k8s.io/) is the successor of `Ingress`: traffic splitting and header-based routing are part of the standard API, with no controller-specific annotation. In this lab you will:

- Expose an application with a `Gateway` and an `HTTPRoute`
- Run a canary release, by sending a percentage of the traffic to a new version
- Run an A/B test, by routing the requests on an HTTP header

Complete this lab in 45 minutes.

{{% notice info %}}
**Part 1, the core of the lab: Setup and Exercises 1 to 3, on kind.** They cover the Gateway API: `GatewayClass`, `Gateway`, `HTTPRoute`, canary release and A/B testing. On OpenShift, the `HTTPRoute`s are the same.
**Part 2 (optional): [On OpenShift](#part-2-optional-on-openshift)**, how OpenShift manages the Gateway API.
{{% /notice %}}

Each trainee works in a namespace of their own, `gateway-<user>`: `setup.sh` creates it.

## Prerequisites

- A Kubernetes cluster (kind is fine), version 1.31 or later, with `kubectl` and `helm`: older API servers reject the Gateway API CRDs installed by Envoy Gateway (`undeclared reference to 'isIP'`)
- The slides `D_08_openshift_ingress-gateway.pdf`, section *Gateway API*

| `Ingress` | Gateway API | Managed by |
|---|---|---|
| `IngressClass` | `GatewayClass`: the controller implementation | cluster admin |
| ingress controller Service, `spec.tls` | `Gateway`: listeners (ports, hostnames, TLS) | cluster admin |
| `spec.rules` | `HTTPRoute`: routing rules and backends | application team |

## Setup

{{% notice info %}}
Trainer only, once per cluster, before the lab: run `./setup.sh` below. It installs the Envoy Gateway controller shared by all the trainees. Otherwise, trainees starting `setup.sh` at the same time install it concurrently, and Helm fails with `cannot re-use a name that is still in use`.
{{% /notice %}}

Install the [Envoy Gateway](https://gateway.envoyproxy.io/) controller (skipped if already installed), its `GatewayClass` `eg`, and version 1 of the application.

**`setup.sh` creates your namespace `gateway-<user>`, and deploys the application in it: do not create it yourself.** Run again, `setup.sh` deletes this namespace and creates it again, empty. A namespace created by hand, without the label `demo=gateway-api-<user>` of `setup.sh`, is not deleted: `setup.sh` then fails with `AlreadyExists`.

```bash
git clone https://github.com/k8s-school/demo-apigateway
cd demo-apigateway
./setup.sh

# Your namespace, created by setup.sh: work in it
NS=gateway-$(whoami)
kubectl config set-context --current --namespace=$NS
# GatewayClass is a cluster-wide resource (no namespace): the "eg" class is shared by all the trainees
kubectl get gatewayclass
kubectl get deployment,service
```

{{% notice note %}}
The Envoy Gateway controller and the `GatewayClass` `eg` are shared by all the trainees of the cluster: `setup.sh` only resets your own namespace.
The `GatewayClass` is configured to expose each `Gateway` with a `NodePort` Service, since kind has no cloud LoadBalancer: see `gatewayclass.yaml`.
{{% /notice %}}

## Exercise 1: expose the application

Create a `Gateway` `example-gateway` with an HTTP listener on port 80 for the host `hello-world.info`, and an `HTTPRoute` `example-httproute` which sends all the requests to the Service `web`. Then call the application.

{{%expand "Solution" %}}
```bash
cat <<EOF | kubectl apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: example-gateway
spec:
  gatewayClassName: eg
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      hostname: hello-world.info
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: example-httproute
spec:
  parentRefs:
    - name: example-gateway
  hostnames:
    - hello-world.info
  rules:
    - backendRefs:
        - name: web
          port: 8080
EOF
kubectl wait --for=condition=Programmed gateway/example-gateway --timeout=2m
kubectl get gateway,httproute
```

The Envoy Gateway controller creates an Envoy Deployment and its Service for the `Gateway`, in the namespace `envoy-gateway-system`:

<!-- ci-exec
# Non-interactive bash: enable the aliases of the lab
shopt -s expand_aliases
-->
```bash
# Each trainee has a Gateway named example-gateway: select yours by namespace too
GW_LABELS=gateway.envoyproxy.io/owning-gateway-namespace=$NS,gateway.envoyproxy.io/owning-gateway-name=example-gateway
kubectl get pods,services -n envoy-gateway-system -l $GW_LABELS

NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[0].address}')
NODE_PORT=$(kubectl get svc -n envoy-gateway-system -l $GW_LABELS \
  -o jsonpath='{.items[0].spec.ports[?(@.port==80)].nodePort}')
# --resolve sends the request to the node, with the Host header the Gateway expects
alias curl-gw="curl -s --resolve hello-world.info:$NODE_PORT:$NODE_IP"
curl-gw hello-world.info:$NODE_PORT
# Hello, world!
# Version: 1.0.0
```
{{% /expand%}}

## Exercise 2: canary release

A **canary release** sends a small share of the real traffic to a new version, checks that it behaves well, then increases the share step by step until the new version gets all the traffic. If something goes wrong, the traffic goes back to the old version: only a few users were exposed.

1. Deploy version 2 of the application: Deployment and Service `web-v2`, image `gcr.io/google-samples/hello-app:2.0`, port 8080
2. Update the `HTTPRoute` to send 10% of the traffic to `web-v2`
3. Send 100 requests and count the answers of each version
4. Promote the canary: 50%, then 100% of the traffic to `web-v2`

{{%expand "Solution" %}}
```bash
kubectl create deployment web-v2 --image=gcr.io/google-samples/hello-app:2.0
kubectl expose deployment web-v2 --port=8080
kubectl wait --for=condition=available deployment web-v2

kubectl apply -f httproute-canary.yaml
sleep 5
cat httproute-canary.yaml

for i in $(seq 100); do curl-gw hello-world.info:$NODE_PORT | grep Version; done | sort | uniq -c
#      89 Version: 1.0.0
#      11 Version: 2.0.0
```

The `weight` of each `backendRef` sets its share of the traffic: 90/(90+10).
The controller pushes the new configuration to Envoy within a few seconds, hence the `sleep` before counting.
Without the Gateway API, a canary puts two Deployments behind one Service: the Service balances between pods, so the share is set by the number of replicas (9 pods of v1 and 1 pod of v2 for 10%). With the Gateway API, the share does **not** depend on the number of replicas: 1 pod of `web-v2` can receive 50% of the traffic.

Promote the canary:

```bash
kubectl patch httproute example-httproute --type=json \
  -p '[{"op": "replace", "path": "/spec/rules/0/backendRefs/0/weight", "value": 50},
       {"op": "replace", "path": "/spec/rules/0/backendRefs/1/weight", "value": 50}]'
sleep 5
for i in $(seq 100); do curl-gw hello-world.info:$NODE_PORT | grep Version; done | sort | uniq -c

kubectl patch httproute example-httproute --type=json \
  -p '[{"op": "replace", "path": "/spec/rules/0/backendRefs/0/weight", "value": 0},
       {"op": "replace", "path": "/spec/rules/0/backendRefs/1/weight", "value": 100}]'
sleep 5
for i in $(seq 100); do curl-gw hello-world.info:$NODE_PORT | grep Version; done | sort | uniq -c
#     100 Version: 2.0.0
```

A weight of 0 keeps the backend in the `HTTPRoute` without sending it any traffic: rolling back is a single patch.
{{% /expand%}}

## Exercise 3: A/B testing

A canary picks the users at random. An A/B test chooses them: here, the requests with the header `x-version: v2`, for example the beta testers, go to version 2.

Update the `HTTPRoute` so that:

- the requests with the header `x-version: v2` go to `web-v2`
- all the other requests go to `web`

{{%expand "Solution" %}}
```bash
kubectl apply -f httproute-ab.yaml
sleep 5
cat httproute-ab.yaml

for i in $(seq 20); do curl-gw hello-world.info:$NODE_PORT | grep Version; done | sort | uniq -c
#      20 Version: 1.0.0
for i in $(seq 20); do curl-gw -H "x-version: v2" hello-world.info:$NODE_PORT | grep Version; done | sort | uniq -c
#      20 Version: 2.0.0
```

When several rules match a request, the rule with the most specific match wins, whatever the order of the rules: the header rule takes precedence over the rule without match.
An `HTTPRoute` can also match on the path, the method or a query parameter, and combine matches with weights.
{{% /expand%}}

## Part 2 (optional): on OpenShift

### Gateway API on OpenShift

From OpenShift 4.19, the Ingress Operator manages the Gateway API, with an Envoy-based implementation (OpenShift Service Mesh 3). Tested on OpenShift 4.21 (CRC): Exercises 1 to 3 work the same, with the same `HTTPRoute`s.

**Cluster admin, once per cluster:** create the `GatewayClass`, then a `Gateway` in the namespace `openshift-ingress`, which accepts the `HTTPRoute`s of all the namespaces:

<!-- ci-skip -->
```bash
cat <<EOF | oc apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: openshift-default
spec:
  controllerName: openshift.io/gateway-controller/v1
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: example-gateway
  namespace: openshift-ingress
spec:
  gatewayClassName: openshift-default
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      hostname: "*.hello-world.info"
      allowedRoutes:
        namespaces:
          from: All
EOF
```

**Each trainee:** the application and the `HTTPRoute` of Exercise 1, in a namespace of their own. Copy and paste, no YAML to edit: the changes from kind are the `Gateway` of `openshift-ingress` as parent, and a host name of your own.

<!-- ci-skip -->
```bash
NS=gateway-$(whoami)
oc new-project $NS
oc create deployment web --image=gcr.io/google-samples/hello-app:1.0
oc expose deployment web --port=8080
oc create deployment web-v2 --image=gcr.io/google-samples/hello-app:2.0
oc expose deployment web-v2 --port=8080
oc wait --for=condition=available deployment web web-v2

# Call the Envoy of the Gateway. On a cloud: the address of its LoadBalancer Service.
# On CRC (no LoadBalancer): the NodePort of this Service, at the IP of the CRC VM (crc ip)
NODE_IP=192.168.130.11
NODE_PORT=$(oc get svc -n openshift-ingress -l gateway.networking.k8s.io/gateway-name=example-gateway \
  -o jsonpath='{.items[0].spec.ports[?(@.port==80)].nodePort}')
# Your own host name: the Gateway accepts *.hello-world.info
HOST=$NS.hello-world.info
gw() { curl -s --resolve $HOST:$NODE_PORT:$NODE_IP "$@" http://$HOST:$NODE_PORT; }

# Exercise 1: all the requests to web
cat <<EOF | oc apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: example-httproute
spec:
  parentRefs:
    - name: example-gateway
      namespace: openshift-ingress
  hostnames:
    - $NS.hello-world.info
  rules:
    - backendRefs:
        - name: web
          port: 8080
EOF
sleep 5
gw
```

The canary release and the A/B test of Exercises 2 and 3 work the same: the `rules` of the `HTTPRoute` do not change, only its `parentRefs` and its `hostnames`.

All the trainees share the same `Gateway`: each `HTTPRoute` has its own host name, `gateway-<user>.hello-world.info`, so that the routes of the different namespaces do not compete for the same requests.

What happens on the cluster when the `GatewayClass` is created:

<!-- ci-skip -->
```bash
# 1. The Ingress Operator accepts the GatewayClass, and installs OpenShift Service Mesh 3 with OLM
oc get gatewayclass openshift-default
oc get subscription,csv -n openshift-operators | grep servicemesh
# 2. It creates an Istio control plane dedicated to the Gateway API, in openshift-ingress
oc get istio
oc get pods -n openshift-ingress
# istiod-openshift-gateway-...   the control plane
# router-default-...             the HAProxy router, unchanged
# 3. For each Gateway: an Envoy Deployment and its LoadBalancer Service
oc get deployment,service -n openshift-ingress -l gateway.networking.k8s.io/gateway-name=example-gateway
# 4. The status of the Gateway and of the HTTPRoutes
oc get gateway -n openshift-ingress example-gateway -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
oc get httproute -A -o jsonpath='{range .items[*].status.parents[*].conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
# 5. The controllers at work
oc logs -n openshift-ingress-operator deployment/ingress-operator -c ingress-operator | grep -E 'gatewayclass|gateway_labeler|gateway-service-dns'
```

- The Gateway API does not create `Route`s: the `Gateway` has its own Envoy proxy and LoadBalancer Service, next to the HAProxy router.
- On a cloud, the LoadBalancer gets an address, and the Ingress Operator creates the DNS records of the listener hostnames in the cluster domain (`DNSRecord` objects).
- CRC has no LoadBalancer: the `Gateway` stays `Programmed=False` (`AddressNotAssigned`), but Envoy works. Call it on the `NodePort` of its Service, at the IP of the CRC VM (`crc ip`), with `curl --resolve` as in Exercise 1.

## Clean up

Part 1, on kind:

```bash
kubectl delete namespace gateway-$(whoami)
```

Part 2, on OpenShift:

<!-- ci-skip -->
```bash
oc delete project gateway-$(whoami)
```

## Automated run

The solution of this lab is validated by [setup.sh](https://github.com/k8s-school/demo-apigateway/blob/main/setup.sh): `./setup.sh -a` runs the canary release and the A/B test, and checks the traffic split.
