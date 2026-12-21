---
marp: true
theme: custom-theme
paginate: true
backgroundColor: #ffffff
style: |
  section pre { font-size: 0.75em; }
  section.long-code pre { font-size: 0.6em; }
  /* Diagrams alone on their line are centered */
  p:has(> img:only-child) { text-align: center; }
  /* Two code blocks side by side: <!-- _class: cols --> */
  section.cols {
    display: grid;
    grid-template-columns: 1fr 1fr;
    column-gap: 20px;
    align-content: start;
    align-items: start;
  }
  section.cols h2, section.cols p { grid-column: 1 / -1; }
  section.cols p { font-size: 0.7em; margin: 0; }
  section.cols pre { min-width: 0; font-size: 0.53em; }
  /* Python syntax colors */
  code.language-python { color: #24292e; }
  code.language-python .hljs-keyword { color: #c2185b; font-weight: bold; }
  code.language-python .hljs-string { color: #1b7f3b; }
  code.language-python .hljs-number, code.language-python .hljs-literal { color: #b35900; }
  code.language-python .hljs-title { color: #6f42c1; font-weight: bold; }
  code.language-python .hljs-built_in { color: #1a73e8; }
  code.language-python .hljs-meta { color: #8a6100; }
---

# Kubernetes beyond the basics

## Cluster Internals

<img src="images/logo.svg" alt="K8s School Logo" width="40%"> <img src="images/logo-ambient-it.svg" alt="Ambient IT" width="30%">

Fabrice Jammes, Karim Ammous, https://k8s-school.fr

---

# Kubernetes internals

---

## Kubernetes cluster is split into two parts

- The Kubernetes Control Plane
- The (worker) nodes

Plus some add-ons components

Let's look more closely at what these two parts do and what's running inside them.

---

## Agenda

1. What components make up a Kubernetes cluster
2. What each component does and how it does it
3. How creating a Deployment object results in a running pod
4. What a running pod is
5. How the network between pods works
6. How Kubernetes Services work
7. How high-availability is achieved

---

## Components of the control-plane

- The etcd distributed persistent storage
- The API server
- The Scheduler
- The Controller Manager

Store and manage the state of the cluster

Do not run the application containers.

---

## Components running on the worker nodes

- The Kubelet
- The Kubernetes Service Proxy (kube-proxy)
- The Container Runtime:
  - containerd
  - CRI-O (OpenShift)
  - or others (Docker Engine needs the `cri-dockerd` adapter since Kubernetes 1.24)

---

## Add-on components

- The Kubernetes DNS server
- The Dashboard
- An Ingress controller
- metrics-server
- The Container Network Interface (CNI) network plugin

And also: https://github.com/kubernetes/kubernetes/tree/master/cluster/addons/

---

## Components of the Control Plane and the worker nodes

![h:540](images/e01-components.svg)

---

## Check the status of control-plane components

```console
$ kubectl get pods -n kube-system -l tier=control-plane
NAME                                         READY   STATUS    RESTARTS   AGE
etcd-kind-control-plane                      1/1     Running   0          159m
kube-apiserver-kind-control-plane            1/1     Running   0          159m
kube-controller-manager-kind-control-plane   1/1     Running   0          159m
kube-scheduler-kind-control-plane            1/1     Running   0          159m
```

Kubernetes system components communicate only with the API server. They don't talk to each other directly.

---

# Etcd

---

## Top-level entries stored in etcd by Kubernetes

```console
$ etcdctl get /registry --prefix=true
/registry/configmaps
/registry/daemonsets
/registry/deployments
/registry/events
/registry/namespaces
/registry/pods
...
```

---

## Ensuring the consistency and validity of stored objects

- **Optimistic concurrency control** (`metadata.resourceVersion` field)
- All Control Plane components to go through the **API server**
- etcd uses the **RAFT consensus** algorithm: ensures that at any given moment, each node's state is either what the majority of the nodes agrees is the current state or is one of the previously agreed upon states

---

## Etcd split-brain scenario

Only the side which has the quorum accepts state changes.

![h:470](images/e01-etcd-split-brain.svg)

---

## Exercise

- **Launch** `etcdctl` inside the `etcd` pod to list `etcd` data

```console
kubectl exec -n <namespace> <etcd-pod-name> -- etcdctl …
```

- Perform a `etcd` snapshot and check its status *(warn snapshot status is deprecated)*
  - [Lab (Kubernetes, kind): etcd backup and restore](https://k8s-school.fr/labs/k8s/en/1_labs/etcd-backup/index.html)
  - [Lab (OpenShift only): etcd administration](https://k8s-school.fr/labs/k8s/en/1_labs/openshift-etcd/index.html)

---

# API server internals

---

## What the API server does

1. Authenticating the client with authentication plugins
2. Authorizing the client with authorization plugins
3. Validating and / or modifying the resource in the request with admission control plugins
4. Validating the resource and storing it persistently

---

## Operations of the API server

![w:1100](images/e01-api-server-operations.png)

---

## What are Kubernetes admission controllers?

![w:1100](images/e01-admission-controllers.png)

Admission controllers govern and enforce how the cluster is used

See https://kubernetes.io/blog/2019/03/21/a-guide-to-kubernetes-admission-controllers/

---

## Examples of Admission Control plugins

1. **AlwaysPullImages**—Overrides the pod's imagePullPolicy to Always
2. **ServiceAccount**—Applies the default service account to pods that don't specify it explicitly.
3. **NamespaceLifecycle**—Prevents creation of pods in namespaces that are in the process of being deleted, as well as in non-existing namespaces.
4. **ResourceQuota**—Ensures pods in a certain namespace only use as much CPU and memory as has been allotted to the namespace.

Use [Admission Controllers Reference | Kubernetes](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/).

---

# Mutating and ValidatingAdmissionWebhook

---

## Implement custom admission controllers

![w:1100](images/e01-admission-webhooks.png)

---

<!-- _class: cols -->

## Example: python validating hook

See https://learning.oreilly.com/library/view/managing-kubernetes/9781492033905/ch09.html#admission_control, Chapter "**Dynamic Admission Controllers**"

```python
import json
import os
from flask import jsonify, Flask, request
app = Flask(__name__)

@app.route('/', methods=['POST'])
def validation():
    review = request.get_json()
    app.logger.info(
        'Validating AdmissionReview request: %s',
        json.dumps(review, indent=4))
    labels = review['request']['object']['metadata']['labels']
    response = {'uid': review['request']['uid']}
    msg = None
    if 'environment' not in list(labels):
        msg = "Every Pod requires an 'environment' label."
        response['allowed'] = False
```

```python
    elif labels['environment'] not in ('dev', 'prod',):
        msg = "'environment' label must be one of " \
              "'dev' or 'prod'"
        response['allowed'] = False
    else:
        response['allowed'] = True
    status = {
        'metadata': {},
        'message': msg
    }
    response['status'] = status
    review['response'] = response
    return jsonify(review), 200

context = (
    os.environ.get('WEBHOOK_CERT', '/tls/webhook.crt'),
    os.environ.get('WEBHOOK_KEY', '/tls/webhook.key'),
)
app.run(host='0.0.0.0', port='443', debug=True,
        ssl_context=context)
```

---

<!-- _class: cols -->

## Example: related pod and clusterIP service

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: label-validation
  namespace: infrastructure
  labels:
    controller: label-validator
spec:
  containers:
  - name: label-validator
    image: label-validator:latest
    volumeMounts:
    - mountPath: /tls
      name: tls
  volumes:
  - name: tls
    secret:
      secretName: admission-tls
```

```yaml
kind: Service
apiVersion: v1
metadata:
  name: label-validation
  namespace: infrastructure
spec:
  selector:
    controller: label-validator
  ports:
  - protocol: TCP
    port: 443
```

---

<!-- _class: long-code -->

## Example: related ValidatingWebhookConfiguration

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: label-validation
webhooks:
- name: admission-example.k8s-school.fr
  admissionReviewVersions: ["v1"]
  sideEffects: None
  rules:
  - apiGroups:
    - ""
    apiVersions:
    - v1
    operations:
    - CREATE
    resources:
    - pods
  clientConfig:
    service:
      namespace: infrastructure
      name: label-validation
    caBundle: <base64 encoded bundle>
```

---

## How the API server notifies clients of resource changes

When an object is updated, the API server sends the updated object to all interested watchers.

![w:1100](images/e01-api-server-watch.svg)

---

# Understanding the scheduler

---

## The default scheduling algorithm

The Scheduler finds acceptable nodes for a pod and then selects the best node for the pod

![w:1100](images/e01-scheduler-algorithm.svg)

---

<!-- _class: small -->

## Finding acceptable nodes

- Can the node fulfill the pod's **requests** for hardware resources?
- Is the node running out of resources (is it reporting a memory or a disk pressure condition)?
- If the pod requests to be scheduled to a **specific node** (by name)?
- Does the node have a **label** that matches the node selector in the pod specification?
- If the pod requests to be bound to a specific **host port**, is that port already taken on this node?
- If the pod requests a certain type of **volume**, can this volume be mounted for this pod on this node, or is another pod on the node already using the same volume?
- Does the pod **tolerate the taints** of the node?
- Does the pod specify node and/or pod **affinity or anti-affinity** rules?

---

## Selecting the best node for the pod

- Scheduling depends on a multitude of factors.
- The Scheduler can either be configured to suit your specific needs or infrastructure specifics
- It can even be replaced with a custom implementation

**Example:** In a k8s cluster, is it better to schedule 10 pods on 5 nodes or to spread them on 10 worker nodes? (on-prem vs cloud)

---

## Exercise

What is the field in pod specification which is set by the scheduler?

use

```console
kubectl get pods <my-pod> -o yaml
```

---

# The controllers in the Controller Manager

---

![bg right:42% contain](images/e01-control-loop.png)

## Control loops

Drive **current state** -> **desired state**

Act independently

APIs - **no shortcuts** or back doors

Observed state is truth

Recurring pattern in the system

**Example: ReplicaSetController**

---

## A multitude of controllers performing reconciliation tasks

- ReplicaSet, DaemonSet, and Job controllers
- Deployment controller
- StatefulSet controller
- Node controller
- Service controller
- EndpointSlice controller
- Namespace controller
- PersistentVolume controller

---

## The Replicaset controller watches the API objects.

![w:1100](images/e01-replicaset-controller.svg)

---

## The EndpointSlice controller watches Services and Pods, and manages EndpointSlices

![w:1100](images/e01-endpointslice-controller.svg)

---

## Exercise

**Understand the controller:**

https://k8s-school.fr/labs/k8s/en/1_labs/controller/index.html

---

# What the Kubelet does

---

## Kubelet job 1/2

Kubelet is the component **responsible for everything running on a worker node**.

- create a Node resource in the API server
- continuously monitor the API server for Pods that have been scheduled to the node
- start the pod's containers using CRI

---

## Kubelet job 2/2

- monitors running containers and reports their status, events, and resource consumption to the API server.
- runs the container liveness probes, restarting containers when the probes fail.
- terminates containers when their Pod is deleted from the API server and notifies the server that the pod has terminated.

---

## Static pods

**The Kubelet runs pods based on pod specs from the API server and a local file directory.**

![h:480](images/e01-static-pods.svg)

---

## Exercise

**Find yaml file for a static pod on k8s control plane Node**

*on openshift, use:*

```console
oc debug node/<my-node>
```

*on k8s/kind, check the control plane kubelet, use:*

```console
docker exec -it <control-plane> bash
```

---

# Bringing it all together

---

## How controllers cooperate

![w:1100](images/e01-controllers-cooperate.svg)

---

## The chain of events:

![h:520](images/e01-chain-of-events.svg)

---

## Exercise

Create a deployment with 10 pods using '**kubectl create -h**'

Use '**kubectl describe**' on the deployment/replicaset/pod to monitor control plane components actions, thanks to **Events**

---

# Kube Proxy iptables

---

<!-- _class: small -->

![bg right:42% contain](images/e01-service.png)

## Services

A group of **pods that work together**
- grouped by a selector

Defines access policy
- "load balanced" or "headless", external IP, etc.

Can have a stable **virtual IP** and port(s)
- also a DNS name

VIP is managed by *kube-proxy*
- watches all services
- updates iptables/ipvs when backends change
- default implementation - can be replaced!

Hides complexity

---

## Kube Proxy: the big picture

![w:1100](images/e01-kube-proxy-overview.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-01.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-02.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-03.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-04.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-05.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-06.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-07.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-08.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-09.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-10.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-11.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-12.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-13.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-14.png)

---

## iptables kube-proxy

![h:540](images/e01-kube-proxy-15.png)

---

# Kubernetes add-ons

---

## Add-ons

- **Kube-dns**: use API server (Service and EndpointSlice), and set /etc/resolv.conf inside pods
- **Ingress controller**: use API server (Ingress, Service, EndpointSlice) to set reverse proxy configuration
- **Dashboard**
- **Network: [Kubernetes: pod networking](https://youtu.be/-2McCsqQXck)**

See https://kubernetes.io/docs/concepts/cluster-administration/addons/

---

# What is a running pod?

---

## The infrastructure container

![w:1100](images/e01-infrastructure-container.svg)

---

## Exercise

1. Connect to a kind node (*docker exec -it …*)
2. use 'crictl' to list pods and containers
3. Investigate relationship between pod and container using `crictl inspect`, `ps -auxf`
4. What is the role of the "pause" process?
5. Investigate `/var/log` and `/var/lib/kubelet`

See [Debugging Kubernetes nodes with crictl](https://kubernetes.io/docs/tasks/debug/debug-cluster/crictl/)

---

<!-- _class: small -->

## Exercise: Automated kubeadm

**Official procedure**
https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/

**Simplified procedure:**
https://k8s-school.fr/labs/k8s/en/1_labs/kubeadm/index.html

**Automated procedure:**
https://github.com/k8s-school/k8s-advanced/blob/master/labs/0_kubeadm/exercice-kubeadm.md

```console
ssh student<ID>@<server-ip>
# WARN use empty passphrase
ssh student<ID>-1
# root access
sudo su
```

---

## Create a cluster with kubeadm

![h:540](images/e01-kubeadm-cluster.png)

---

## Exercise: Upgrade with kubeadm

**Official procedure:**
[Upgrading kubeadm clusters](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)

```console
ssh student<ID>@<server-ip>
clone-school.sh
cd ./k8s-advanced/0_kubeadm/
# WARNING: edit env.sh
./create.sh
# Create a nginx deployment
# Upgrade to latest Kubernetes
```

---

# Networking

---

## Docker networking (default)

![h:530](images/e01-docker-networking.png)

---

## Docker networking (default)

![h:530](images/e01-docker-networking-nat.png)

---

## Port mapping

![w:1100](images/e01-port-mapping.png)

---

![bg right:42% contain](images/e01-kubernetes-networking.png)

## Kubernetes networking

IPs are **cluster-scoped**

Pods can reach each other directly
- even across nodes

**No brokering** of port numbers
- too complex, why bother?

**This is a fundamental requirement**
- can be L3 routed
- can be underlayed (cloud)
- can be overlayed (SDN)

---

## Kubernetes networking

podSubNet: 10.1.0.0/16

![h:480](images/e01-pod-subnets.png)

---

![bg right:38% contain](images/e01-network-plugins.png)

## Network Plugins

Network plugin not included

Uses **CNI**:
- Simple exec interface
- Not using Docker libnetwork

Cluster admins can customize their installs

[Benchmark results of Kubernetes network plugins (CNI) over 40Gbit/s network [2024] | by Alexis Ducastel | ITNEXT](https://itnext.io/benchmark-results-of-kubernetes-network-plugins-cni-over-40gbit-s-network-2024-156f085a5e4e)

---

# Running highly available clusters

---

## Making your apps highly available

- Run multiples instances in parallel
- Use leader-election for non-horizontally scalable app

---

## Making Kubernetes Control Plane components highly available

![h:490](images/e01-ha-control-plane.svg)

---

## Only a single Controller Manager and a single Scheduler are active

![h:255](images/e01-ha-leader-election.svg)

```console
$ kubectl get lease kube-scheduler -n kube-system -o yaml
apiVersion: coordination.k8s.io/v1
kind: Lease
...
spec:
  # <node name>_<random UUID, generated when the scheduler starts>
  holderIdentity: kind-control-plane_8ed3cc18-4893-4c68-b252-6b932c3188d4
  leaseDurationSeconds: 15
```

---

# Summary

---

## What we have seen:

- Components of a Kubernetes cluster
- How the Control Plane component and the Kubelet work together to bring a pod to life
- The infrastructure container
- How the kube-proxy performs load balancing
- How pods communicate through the network
- How to make the cluster highly available
