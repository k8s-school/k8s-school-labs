---
marp: true
theme: custom-theme
paginate: true
backgroundColor: #ffffff
---

# Kubernetes beyond the basics

## Securing the nodes and the network

<img src="images/logo.svg" alt="K8s School Logo" width="40%"> <img src="images/logo-ambient-it.svg" alt="Ambient IT" width="30%">

Fabrice Jammes, Karim Ammous, https://k8s-school.fr

---

## Securing cluster nodes and the network

- Using the node's default Linux namespaces in pods
- Running containers as different users
- Running privileged containers
- Adding or dropping a container's kernel capabilities
- Defining security policies to limit what pods can do
- Securing the pod network

---

## Using the node's network namespace in a pod

A pod with `hostNetwork: true` uses the node's network interfaces instead of its own.

![width:900px](images/e03-host-network.png)

---

## pod-with-host-network.yaml

<pre><code>apiVersion: v1
kind: Pod
metadata:
  name: pod-with-host-network
spec:
<b>  hostNetwork: true</b>
  containers:
  - name: main
    image: alpine
    command: ["/bin/sleep", "infinity"]
</code></pre>

```console
$ kubectl exec pod-with-host-network -- ip addr
```

---

## Binding to a host port without using the host's network namespace

`hostPort` property: defined in the `spec.containers.ports` field

- **Top**: two pods using `hostPort`, only their node forwards port 9000
- **Bottom**: two pods behind the same `NodePort` service, every node forwards port 30088

![height:400px](images/e03-host-port.png)

---

## The NodePort Service

Simplest way to access a Pod from outside the cluster

![width:450px](images/e03-nodeport.png)

---

## Host port: only a single pod instance can be scheduled to a node

![width:1000px](images/e03-host-port-single-pod.png)

---

## Binding a pod to a port in the node's port space

<pre><code>apiVersion: v1
kind: Pod
metadata:
  name: kubia-hostport
spec:
  containers:
  - image: luksa/kubia
    name: kubia
    ports:
    - containerPort: 8080
<b>      hostPort: 9000</b>
      protocol: TCP
</code></pre>

---

## Using the host's PID and IPC namespaces

<pre><code>apiVersion: v1
kind: Pod
metadata:
  name: pod-with-host-pid-and-ipc
spec:
<b>  hostPID: true</b>
<b>  hostIPC: true</b>
  containers:
  - name: main
    image: alpine
    command: ["/bin/sleep", "infinity"]
</code></pre>

---

## Processes visible in a pod with `hostPID: true`

```console
$ kubectl exec pod-with-host-pid-and-ipc -- ps aux
PID   USER     TIME  COMMAND
    1 root      0:01 /usr/lib/systemd/systemd --switched-root --system ...
    2 root      0:00 [kthreadd]
    3 root      0:00 [ksoftirqd/0]
    5 root      0:00 [kworker/0:0H]
    6 root      0:00 [kworker/u2:0]
    7 root      0:00 [migration/0]
  ...
```

⚠️ The pod sees every process of the node, and can kill them.

---

# SecurityContext

---

## Understanding what's configurable in the security context

⭐ **The two main practices, for every container:**

- **Prevent the container from running as root**: `runAsNonRoot: true`
- **Prevent writing to the container's filesystem**: `readOnlyRootFilesystem: true`

Also configurable:

- Specify the user ID under which the process in the container will run
- Drop all the capabilities, add back only those needed: `drop: ["ALL"]`
- Set SELinux, AppArmor or seccomp options to strongly lock down a container
- Run the container in privileged mode: full access to the node's kernel, **to avoid**

---

## Running a pod without specifying a security context

```console
$ kubectl run pod-with-defaults --image alpine -- /bin/sleep infinity
pod/pod-with-defaults created

$ kubectl exec pod-with-defaults -- id
uid=0(root) gid=0(root) groups=0(root),1(bin),2(daemon),3(sys),4(adm),
6(disk),10(wheel),11(floppy),20(dialout),26(tape),27(video)
```

- User the container runs as: specified in the container image
- Dockerfile: see the `USER` directive. If omitted, the container runs as root

---

## Running a container as a specific user

<pre><code>apiVersion: v1
kind: Pod
metadata:
  name: pod-as-user-guest
spec:
  containers:
  - name: main
    image: alpine
    command: ["/bin/sleep", "infinity"]
<b>    securityContext:</b>
<b>      runAsUser: 405</b>
</code></pre>

```console
$ kubectl exec pod-as-user-guest -- id
uid=405(guest) gid=100(users)
```

---

## Preventing a container from running as root

<pre><code>apiVersion: v1
kind: Pod
metadata:
  name: pod-run-as-non-root
spec:
  containers:
  - name: main
    image: alpine
    command: ["/bin/sleep", "infinity"]
<b>    securityContext:</b>
<b>      runAsNonRoot: true</b>
</code></pre>

- Prevents an attacker from pushing a root image under the same tag
- Running a process as root is a bad practice

---

## Pod gets scheduled but is not allowed to run

```console
$ kubectl get po pod-run-as-non-root
NAME                  READY   STATUS                       RESTARTS   AGE
pod-run-as-non-root   0/1     CreateContainerConfigError   0          10s

$ kubectl describe po pod-run-as-non-root | grep Error
  Error: container has runAsNonRoot and image will run as root
```

---

## Running pods in privileged mode

Use protected system devices or other kernel features (example: kube-proxy in IPVS mode)

<pre><code>apiVersion: v1
kind: Pod
metadata:
  name: pod-privileged
spec:
  containers:
  - name: main
    image: alpine
    command: ["/bin/sleep", "infinity"]
<b>    securityContext:</b>
<b>      privileged: true</b>
</code></pre>

---

## Available devices: non-privileged vs privileged pod

```console
$ kubectl exec pod-with-defaults -- sh -c 'ls /dev | wc -l'
16
$ kubectl exec pod-privileged -- sh -c 'ls /dev | wc -l'
359

$ kubectl exec pod-privileged -- ls /dev/mem /dev/kmsg /dev/nvme0n1 /dev/loop0
/dev/kmsg
/dev/loop0
/dev/mem
/dev/nvme0n1
$ kubectl exec pod-with-defaults -- ls /dev/mem
ls: /dev/mem: No such file or directory
```

A privileged pod sees all the node's devices: physical memory, kernel log, disks...

Example: control the LEDs of a Raspberry Pi running [k3s](https://k3s.io/)

---

## Adding individual kernel capabilities to a container

- Linux supports a fine-grained permission system through kernel capabilities
- Instead of making a container privileged and giving it unlimited permissions, a much safer method is to give it access only to the kernel features it really requires
- See [capabilities(7)](https://man7.org/linux/man-pages/man7/capabilities.7.html)

```console
$ kubectl exec pod-with-defaults -- date +%T -s "12:00:00"
date: can't set date: Operation not permitted
```

A container usually isn't allowed to change the system time (the hardware clock's time)

---

## Adding the `SYS_TIME` capability

<pre><code>apiVersion: v1
kind: Pod
metadata:
  name: pod-add-settime-capability
spec:
  containers:
  - name: main
    image: alpine
    command: ["/bin/sleep", "infinity"]
<b>    securityContext:</b>
<b>      capabilities:</b>
<b>        add:</b>
<b>        - SYS_TIME</b>
</code></pre>

---

## `date` command can now change the system time

```console
$ kubectl exec pod-add-settime-capability -- date +%T -s "12:00:00"
12:00:00

$ kubectl exec pod-add-settime-capability -- date
Sun May  7 12:00:03 UTC 2017
```

⚠️ This changes the clock of the node: it may make your worker node unusable

---

## Dropping capabilities from a container

Example: the `CHOWN` capability

```console
$ kubectl exec pod-with-defaults -- chown guest /tmp
$ kubectl exec pod-with-defaults -- ls -la / | grep tmp
drwxrwxrwt    2 guest   root   6 May 25 15:18 tmp
```

<pre><code>    securityContext:
<b>      capabilities:</b>
<b>        drop:</b>
<b>        - CHOWN</b>
</code></pre>

```console
$ kubectl exec pod-drop-chown-capability -- chown guest /tmp
chown: /tmp: Operation not permitted
```

**Best practice**: `drop: ["ALL"]`, then add back only what is needed

---

## Preventing processes from writing to the container's filesystem

<pre><code>apiVersion: v1
kind: Pod
metadata:
  name: pod-with-readonly-filesystem
spec:
  containers:
  - name: main
    image: alpine
    command: ["/bin/sleep", "infinity"]
    securityContext:
<b>      readOnlyRootFilesystem: true</b>
    volumeMounts:
    - name: my-volume
<b>      mountPath: /volume</b>
<b>      readOnly: false</b>
  volumes:
  - name: my-volume
    emptyDir: {}
</code></pre>

---

## The container runs as root, but writing to `/` fails

```console
$ kubectl exec pod-with-readonly-filesystem -- touch /new-file
touch: /new-file: Read-only file system

$ kubectl exec pod-with-readonly-filesystem -- touch /volume/newfile
$ kubectl exec pod-with-readonly-filesystem -- ls -la /volume/newfile
-rw-r--r--    1 root     root     0 May  7 19:11 /volume/newfile
```

**TIP**: `readOnlyRootFilesystem` is recommended in production

---

## Setting security context options at the pod level

In the previous examples the security context is set at the container level.

Several of these options can also be set at the pod level, in `pod.spec.securityContext`:

- They serve as a default for all the pod's containers
- They can be overridden at the container level
- The pod-level security context has additional properties (`fsGroup`, `supplementalGroups`, `sysctls`...)

---

## Sharing volumes when containers run as different users

- Volumes are used to share data between the pod's containers
- This works out of the box if all containers run as root

How to run 2 containers with different users using `runAsUser`?

Kubernetes allows to specify supplemental groups for all the containers of a pod with:

- `fsGroup`
- `supplementalGroups`

---

## `fsGroup` and `supplementalGroups`

<pre><code>apiVersion: v1
kind: Pod
metadata:
  name: pod-with-shared-volume-fsgroup
spec:
<b>  securityContext:</b>
<b>    fsGroup: 555</b>
<b>    supplementalGroups: [666, 777]</b>
  containers:
  - name: first
    image: alpine
    command: ["/bin/sleep", "infinity"]
    securityContext:
<b>      runAsUser: 1111</b>
    volumeMounts:
    - name: shared-volume
      mountPath: /volume
</code></pre>

---

## `fsGroup` and `supplementalGroups` (continued)

<pre><code>  - name: second
    image: alpine
    command: ["/bin/sleep", "infinity"]
    securityContext:
<b>      runAsUser: 2222</b>
    volumeMounts:
<b>    - name: shared-volume</b>
      mountPath: /volume
  volumes:
<b>  - name: shared-volume</b>
    emptyDir: {}
</code></pre>

- The first container runs as user ID 1111, the second as user ID 2222
- Both containers use the same volume

---

## `fsGroup` is used when the process creates files in a volume

```console
$ kubectl exec -it pod-with-shared-volume-fsgroup -c first -- sh
/ $ id
uid=1111 gid=0(root) groups=555,666,777
/ $ ls -l / | grep volume
drwxrwsrwx    2 root     555      6 May 29 12:23 volume
/ $ echo foo > /volume/foo
/ $ ls -l /volume
-rw-r--r--    1 1111     555      4 May 29 12:25 foo
/ $ echo foo > /tmp/foo
/ $ ls -l /tmp
-rw-r--r--    1 1111     root     4 May 29 12:41 foo
```

---

## LAB: Security context

- [Security context](https://k8s-school.fr/labs/k8s/en/1_labs/security-context/index.html)

---

# Pod Security Admission

---

## PodSecurityPolicy is gone

- PodSecurityPolicy (PSP) was deprecated in v1.21 and **removed in Kubernetes v1.25**
- It is replaced by the built-in **Pod Security Admission** controller
- See [Migrate from PodSecurityPolicy to the Built-In PodSecurity Admission Controller](https://kubernetes.io/docs/tasks/configure-pod-container/migrate-from-psp/)
- For custom rules beyond the Pod Security Standards: a policy engine (Kyverno, OPA Gatekeeper) or `ValidatingAdmissionPolicy` (CEL, GA in v1.30)

---

## Pod Security Admission: much simpler than PSP

- Admission controller enabled by default since v1.23 (GA in v1.25)
- Applied to a namespace with labels, or cluster-wide
- Based on the [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/): `privileged`, `baseline`, `restricted`
- 3 modes:
  - `enforce`: pods that violate the policy are rejected
  - `audit`: violations are recorded as an annotation in the audit logs, the pod is allowed
  - `warn`: violations send a warning back to the user, the pod is allowed

```console
$ kubectl label --overwrite ns my-ns \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/audit=restricted
```

---

## Cluster-wide policy

A default policy for all namespaces can be set at API server startup, with an `AdmissionConfiguration` passed to `--admission-control-config-file`:

<pre><code>apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
- name: PodSecurity
  configuration:
    apiVersion: pod-security.admission.config.k8s.io/v1
    kind: PodSecurityConfiguration
<b>    defaults:</b>
<b>      enforce: "baseline"</b>
<b>      audit: "restricted"</b>
<b>      warn: "restricted"</b>
    exemptions:
      namespaces: [kube-system]
</code></pre>

See [Enforce Pod Security Standards by configuring the built-in admission controller](https://kubernetes.io/docs/tasks/configure-pod-container/enforce-standards-admission-controller/)

---

## LAB: Pod Security Admission

- [Pod Security Admission](https://k8s-school.fr/labs/k8s/en/1_labs/pod-security-admission/index.html)
  - enforce `restricted` on a namespace and try to deploy a privileged pod
  - switch to `privileged` with warn/audit on `baseline`
  - make the pod compliant with `restricted`, with only `NET_BIND_SERVICE` added

---

# Policy engines

---

## ValidatingAdmissionPolicy: built into Kubernetes

- Custom rules written in [CEL](https://kubernetes.io/docs/reference/using-api/cel/), run by the API server itself (GA in v1.30)
- No webhook and nothing to install, unlike Gatekeeper or Kyverno
- Not only for pods: allowed registries, required labels, maximum number of replicas...

| Object | Role |
|---|---|
| `ValidatingAdmissionPolicy` | **What** is checked: resources and CEL expressions |
| `ValidatingAdmissionPolicyBinding` | **Where** and **how**: namespaces, and `Deny`, `Warn` or `Audit` |

**Without a binding, the policy does nothing.** See the [documentation](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)

---

## ValidatingAdmissionPolicy: allowed registries

<pre><code>apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: allowed-registries
spec:
  matchConstraints:
    resourceRules:
    - apiGroups: [""]
      apiVersions: ["v1"]
      operations: ["CREATE", "UPDATE"]
      resources: ["pods"]
  validations:
<b>  - expression: object.spec.containers.all(c, c.image.startsWith("registry.k8s.io/"))</b>
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: allowed-registries
spec:
<b>  policyName: allowed-registries</b>
<b>  validationActions: ["Deny"]</b>
  matchResources:
    namespaceSelector:
      matchLabels: {kubernetes.io/metadata.name: my-ns}
</code></pre>

Optional lab: [Allowed registries with a ValidatingAdmissionPolicy](https://k8s-school.fr/labs/k8s/en/1_labs/allowed-registries/index.html)

---

## OPA + Gatekeeper

![width:800px](images/e03-gatekeeper.png)

*Gatekeeper v3.0 architecture, from the Kubernetes blog*

---

## OPA + Gatekeeper: simple example

See [OPA Gatekeeper: Policy and Governance for Kubernetes](https://kubernetes.io/blog/2019/08/06/opa-gatekeeper-policy-and-governance-for-kubernetes/)

- Define a `ConstraintTemplate`, which creates a Constraint CRD
- Then create ad hoc Constraints
- Examples: the [Gatekeeper library](https://open-policy-agent.github.io/gatekeeper-library/website/) re-implements the former PSP rules

---

## Consider policy based control organization

1. Determine what tools, if any, will be used to manage access policies
2. Who will be responsible for maintaining the policy: devops, system admins, the security team, or some combination?
3. Will the default policy be mostly closed, or open?
4. What is the process to allow a new permission? Who has final say?
5. Who is responsible for removing abilities no longer needed? How often will they check?

---

## Exercise: investigate Open Policy Agent

The Open Policy Agent is a graduated CNCF project.

1. Use the [Kubernetes primer](https://www.openpolicyagent.org/docs/kubernetes/primer) for examples and the [playground](https://play.openpolicyagent.org/) to experiment with some basic rules
2. Use the Kubernetes examples and create a rule which denies any image with the `latest` tag
3. Use the playground to check that the rule works as designed

---

# Namespaces

---

<!-- _class: small -->

## Namespaces

![bg right:35% 88%](images/e03-namespaces.png)

**Problem**: I have too much stuff!

- name collisions in the API
- poor isolation between users
- don't want to expose things like Secrets

**Solution**: slice up the cluster

- create new Namespaces as needed: per-user, per-app, per-department, etc.
- part of the API, NOT private machines
- most API objects are namespaced: Namespaces are just another API object, part of the REST URL path
- one-step cleanup: delete the Namespace
- obvious hook for policies: quota, RBAC, PSA, NetworkPolicy

---

# NetworkPolicies

See:

- [kubernetes-network-policy-recipes](https://github.com/ahmetb/kubernetes-network-policy-recipes)
- [The NetworkPolicy resource](https://kubernetes.io/docs/concepts/services-networking/network-policies/#networkpolicy-resource)
- [Interactive editor](https://editor.networkpolicy.io/)

---

## Network isolation

- Describe the DAG of your app, enforce it in the network
- Restrict Pod-to-Pod traffic, or traffic across Namespaces
- Designed by the network SIG
- Enforced by the CNI plugin (Calico, Cilium, Antrea...): with a CNI that does not support them (flannel), policies are silently ignored

---

## Only some pods can access other pods, only on a specific port

![height:500px](images/e03-netpol-port.png)

---

## Add DNS access for all pods

![height:500px](images/e03-netpol-dns.png)

---

## Only pods in namespaces matching a `namespaceSelector` can access a pod

![height:460px](images/e03-netpol-namespace.png)

---

## NetworkPolicy selectors

See [Behavior of `to` and `from` selectors](https://kubernetes.io/docs/concepts/services-networking/network-policies/#behavior-of-to-and-from-selectors)

<pre><code>  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          tenant: k8s-school
<b>      podSelector:          # same element: namespace AND pod</b>
        matchLabels:
          app: client
</code></pre>

<pre><code>  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          tenant: k8s-school
<b>    - podSelector:          # two elements: namespace OR pod</b>
        matchLabels:
          app: client
</code></pre>

---

## NetworkPolicy selection rule

Network policies do not conflict; they are additive. If any policy or policies select a pod, the pod is restricted to what is allowed by the union of those policies' ingress/egress rules. Thus, order of evaluation does not affect the policy result.

See [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

---

## LAB: NetworkPolicy

- [NetworkPolicy](https://k8s-school.fr/labs/k8s/en/1_labs/networkpolicy/index.html)
  - deny all the ingress traffic
  - allow the webserver to reach the database
  - deny all the egress traffic, except DNS
  - AND or OR? `namespaceSelector` and `podSelector` combined

---

## What we have seen

- Pods can use the node's Linux namespaces instead of their own
- Containers can be configured to run as a different user and/or group than the one defined in the container image
- Containers can also run in privileged mode, allowing them to access the node's devices that are otherwise not exposed to pods
- Containers can run with a read-only root filesystem, preventing processes from writing anywhere but in mounted volumes
- The Pod Security Admission controller prevents users from creating pods that could compromise a node; it replaced PodSecurityPolicy, removed in v1.25
- OpenShift keeps its own mechanism, SecurityContextConstraints, alongside Pod Security Admission
- NetworkPolicy resources limit a pod's inbound and/or outbound traffic
