---
title: 'Service accounts, tokens and kubectl proxy'
date: 2025-11-18T14:15:26+10:00
draft: false
weight: 64
tags: ["kubernetes", "service account", "JWT token", "kubectl", "api server", "curl", "OpenShift"]
aliases:
  - /en/1_labs/kubectl-proxy/
---

**Author:** Fabrice JAMMES ([LinkedIn](https://www.linkedin.com/in/fabrice-jammes-5b29b042/)).

## Objective

Understand how a pod authenticates to the API server with the token of its service account, then use `kubectl proxy` and `curl` to explore the API. This lab comes before the [RBAC lab]({{% ref "/1_Labs/rbac" %}}): here the API server **authenticates** the requests, RBAC will **authorize** them.

## Prerequisites

- A running Kubernetes cluster
- `kubectl`, `curl` and `jq` installed

## Setup

The cluster is shared by the trainees: work in a namespace of your own.

```bash
# The shared kind cluster (on the CKS training server: kind export kubeconfig, then kubectx kind-kind)
kubectx kind-kind
NS=sa-$(whoami)
kubectl create namespace $NS
kubectl config set-context --current --namespace=$NS
```

{{% notice info %}}
**On OpenShift** the lab works the same (tested on OpenShift 4.21), with a few differences:
- Switch to your OpenShift context instead of `kind-kind`.
- Part 1: the `default` service account lists a Secret `default-dockercfg-xxxxx`, in `secrets` and `imagePullSecrets`: it pulls the images of the internal registry, it is not a token.
- The pods print a warning `would violate PodSecurity "restricted:latest"`: it does not block them, they run with the `restricted-v2` SCC.
- Part 3: the volume holds a fourth file, `service-ca.crt`: the CA of OpenShift which signs the certificates of the Services.
- Part 7: the proxy calls the API server as `system:admin`, or as your user after `oc login` (for example `kubeadmin`), instead of `kubernetes-admin`.
{{% /notice %}}

## Part 1: The default service account

Every namespace gets a `default` service account, and a pod which does not set `serviceAccountName` uses it.

```bash
kubectl get serviceaccount
# No Secret: since Kubernetes 1.24, the tokens are not stored in Secrets any more
kubectl get serviceaccount default -o yaml

cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: default-sa-pod
spec:
  containers:
  - name: client
    image: curlimages/curl:8.11.1
    command: ["sleep", "infinity"]
EOF
kubectl wait --for=condition=Ready pod/default-sa-pod
kubectl get pod default-sa-pod -o jsonpath='{.spec.serviceAccountName}{"\n"}'
# default
```

## Part 2: A service account of your own

Create a service account named `api-reader`, then a pod named `client` which runs with this service account (image `curlimages/curl:8.11.1`, command `sleep infinity`).

{{%expand "Solution" %}}
```bash
kubectl create serviceaccount api-reader

cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: client
spec:
  serviceAccountName: api-reader
  containers:
  - name: client
    image: curlimages/curl:8.11.1
    command: ["sleep", "infinity"]
EOF
kubectl wait --for=condition=Ready pod/client
```
{{% /expand%}}

## Part 3: The token inside the pod

Where is the token mounted in the container? Display it.

{{%expand "Solution" %}}
```bash
# Where: the volume mounted at the well-known path of the service account
SA_DIR=/var/run/secrets/kubernetes.io/serviceaccount
VOLUME=$(kubectl get pod client -o jsonpath="{.spec.containers[0].volumeMounts[?(@.mountPath=='$SA_DIR')].name}")
echo $VOLUME
# kube-api-access-xxxxx
# What: this volume, found by its name (token + CA + namespace)
kubectl get pod client -o jsonpath="{.spec.volumes[?(@.name=='$VOLUME')]}{'\n'}"
kubectl exec client -- ls /var/run/secrets/kubernetes.io/serviceaccount
# ca.crt  namespace  token
kubectl exec client -- cat /var/run/secrets/kubernetes.io/serviceaccount/token; echo
```

The kubelet mounts a `projected` volume with three files: the token, the CA certificate of the API server, and the namespace of the pod.
{{% /expand%}}

## Part 4: Analyze the token

Copy the token and paste it in the debugger of [jwt.io](https://jwt.io/).

{{% notice warning %}}
A token is a credential: only paste the token of a lab cluster in a website, never a production one.
{{% /notice %}}

To decode the payload locally instead (a JWT is `header.payload.signature`, each part in base64url):

```bash
kubectl exec client -- cat /var/run/secrets/kubernetes.io/serviceaccount/token |
  jq -R 'split(".")[1] | gsub("-";"+") | gsub("_";"/") | @base64d | fromjson'
```

- Which identity does the API server see for this pod?
- Who issued the token, and for which audience?
- How long is the token valid?
- What happens to the token if the pod is deleted?

{{%expand "Answers" %}}
- `sub`: `system:serviceaccount:<namespace>:api-reader`, this is the user name the RBAC rules apply to. The pod also belongs to the groups `system:serviceaccounts` and `system:serviceaccounts:<namespace>`.
- `iss` is the issuer (the API server), `aud` the audience: the token is only accepted by the API server.
- The pod requests a one-hour token (`expirationSeconds: 3607` in the projected volume), and the kubelet renews the file before it expires. But `exp - iat` is one year: the API server extends the tokens mounted in pods (`--service-account-extend-token-expiration`, default `true`), so that old clients which never re-read the file keep working. `kubernetes.io.warnafter` is the real one-hour limit: after it, the API server still accepts the token but flags it as stale (audit annotation and metric).
- The `kubernetes.io` claim binds the token to the pod and to its node (name and `uid`), and to the service account: the token becomes invalid when the pod is deleted.
- Bound to the pod does not mean usable only from the pod: the API server checks that the pod still exists, not where the request comes from. Until the pod is deleted or the token expires, whichever comes first, the token works from anywhere: this is why a stolen token is dangerous (see the bonus part).
- The token is signed by the API server (`alg: RS256`), it is not encrypted: anybody can read it, nobody can modify it.
{{% /expand%}}

Compare the identity carried by the token of each pod. The first characters of the tokens do not tell them apart: they encode the header of the JWT (algorithm and key id), the same for all the tokens of the cluster.

{{%expand "Solution" %}}
```bash
# The sub claim of a pod's token
sub() {
  kubectl exec $1 -- cat /var/run/secrets/kubernetes.io/serviceaccount/token \
    | jq -rR 'split(".")[1] | gsub("-";"+") | gsub("_";"/") | @base64d | fromjson | .sub'
}
sub default-sa-pod
# system:serviceaccount:sa-<user>:default
sub client
# system:serviceaccount:sa-<user>:api-reader
```

Each pod gets a token of its own, which carries its service account.
{{% /expand%}}

## Part 5: Call the API server with the token

Use the token to list the pods of your namespace. What is the answer? Why?

{{%expand "Solution" %}}
```bash
kubectl exec client -- sh -c '
SA=/var/run/secrets/kubernetes.io/serviceaccount
curl -s --cacert $SA/ca.crt -H "Authorization: Bearer $(cat $SA/token)" \
  https://kubernetes.default.svc/api/v1/namespaces/$(cat $SA/namespace)/pods'
```

The API server answers `403 Forbidden`: the token **authenticates** the pod as `system:serviceaccount:<namespace>:api-reader`, but no RBAC rule **authorizes** this identity to list pods. The [RBAC lab]({{% ref "/1_Labs/rbac" %}}) grants these permissions.
{{% /expand%}}

## Part 6: A pod without a token

A pod which does not call the API server does not need a token: a mounted token is of no use to it, but an attacker who compromises the pod (through a flaw of the application) can steal it and call the API server. Create a pod `no-token` which runs with the service account `api-reader`, but does not get its token. Check it.

{{%expand "Solution" %}}
```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: no-token
spec:
  serviceAccountName: api-reader
  automountServiceAccountToken: false
  containers:
  - name: client
    image: curlimages/curl:8.11.1
    command: ["sleep", "infinity"]
EOF
kubectl wait --for=condition=Ready pod/no-token
kubectl exec no-token -- ls /var/run/secrets/kubernetes.io/serviceaccount || echo "EXPECTED ERROR"
# ls: /var/run/secrets/kubernetes.io/serviceaccount: No such file or directory
```

`automountServiceAccountToken: false` can also be set in the service account: then no pod of this service account gets the token, unless the pod sets `automountServiceAccountToken: true`. The pod setting wins.
{{% /expand%}}

## Part 7: kubectl proxy

`kubectl proxy` opens a local HTTP port, and forwards the requests to the API server with the credentials of your kubeconfig: `curl` can then call the API without a token or a certificate.

In a pod, `kubectl proxy` uses the token of the service account of the pod instead: the [RBAC lab]({{% ref "/1_Labs/rbac" %}}) runs it in an `ambassador` container, so that the main container calls the API on `localhost:8001` with the rights of the service account.

### Step 1: Start `kubectl proxy`

The server is shared by the trainees: each one uses a port of their own, computed from their user id.

```bash
PORT=$((8000 + $(id -u) % 1000))
kubectl proxy --port=$PORT &
PROXY_PID=$!
sleep 2
```

### Step 2: List the Services of a namespace with `curl`

List the Services of the `default` namespace through the proxy, and display only their names.

{{%expand "Answer" %}}
```bash
curl -s http://localhost:$PORT/api/v1/namespaces/default/services | jq -r '.items[].metadata.name'
# kubernetes
```

The path of a resource is `/api/v1/namespaces/<namespace>/<resource>` for the core API group, and `/apis/<group>/<version>/namespaces/<namespace>/<resource>` for the others, for example `/apis/apps/v1/namespaces/default/deployments`.
{{% /expand%}}

### Step 3: Which rights?

With which identity does the proxy call the API server? What would happen with `kubectl proxy --address=0.0.0.0`?

{{%expand "Answer" %}}
```bash
curl -s http://localhost:$PORT/apis/authentication.k8s.io/v1/selfsubjectreviews -X POST \
  -H "Content-Type: application/json" \
  -d '{"apiVersion":"authentication.k8s.io/v1","kind":"SelfSubjectReview"}' | jq '.status.userInfo.username'
# "kubernetes-admin"
```

The proxy uses your identity, here the administrator of the cluster: every process which can reach the port has your rights, without authentication. By default, the proxy only listens on `127.0.0.1`. With `--address=0.0.0.0`, anybody on the network would be administrator of the cluster: never expose it.
{{% /expand%}}

### Step 4: Stop the proxy

```bash
kill $PROXY_PID
```

Only stop your own proxy: `pkill kubectl` would also stop your other `kubectl` commands, like a `port-forward`.

## Bonus: call the API server with a stolen token

An alternative to `kubectl proxy` to call the API server from your terminal, but with another identity: `kubectl proxy` uses the credentials of your kubeconfig (the administrator), here you only send the token of `client`. A stolen token works outside the pod too.

{{% notice warning %}}
`kubectl --token` alone is not enough: kubectl still sends the client certificate of your kubeconfig, and the API server authenticates you as the administrator. `--kubeconfig=/dev/null` leaves out all the credentials of your kubeconfig.
{{% /notice %}}

{{%expand "Solution" %}}
```bash
# Get the token, and the CA certificate which signed the certificate of the API server
TOKEN=$(kubectl exec client -- cat /var/run/secrets/kubernetes.io/serviceaccount/token)
kubectl exec client -- cat /var/run/secrets/kubernetes.io/serviceaccount/ca.crt > /tmp/ca-$NS.crt
APISERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')

# Only the token: which identity does the API server see?
kubectl --kubeconfig=/dev/null --server="$APISERVER" --certificate-authority=/tmp/ca-$NS.crt \
  --token="$TOKEN" auth whoami
# Username   system:serviceaccount:sa-<user>:api-reader

kubectl --kubeconfig=/dev/null --server="$APISERVER" --certificate-authority=/tmp/ca-$NS.crt \
  --token="$TOKEN" get pods -n $NS || echo "EXPECTED ERROR"
# Error from server (Forbidden): pods is forbidden: User "system:serviceaccount:sa-<user>:api-reader" cannot list resource "pods" ...
rm /tmp/ca-$NS.crt
```
{{% /expand%}}

## Cleanup

```bash
kubectl delete namespace $NS
kubectl config set-context --current --namespace=default
```

## Key takeaways

1. Every pod runs with a service account: `default` if it does not set `serviceAccountName`.
2. The kubelet mounts the token, the CA certificate and the namespace in `/var/run/secrets/kubernetes.io/serviceaccount/`, in every container of the pod: all the containers of a pod share its token.
3. The token is a JWT signed by the API server, bound to the pod and to its service account: readable by anybody, usable by anybody who steals it.
4. **The token authenticates, RBAC authorizes**: without a RoleBinding, the API server answers `403 Forbidden`.
5. A pod which does not call the API server should not get a token: `automountServiceAccountToken: false`.
6. `kubectl proxy` gives a local, unauthenticated access to the API with your own rights: useful to explore the API with `curl`, dangerous if exposed.

Next: the [RBAC lab]({{% ref "/1_Labs/rbac" %}}) gives permissions to service accounts.
