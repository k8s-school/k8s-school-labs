---
title: 'Infrastructure pod on OpenShift'
date: 2026-11-30T14:00:00+01:00
draft: false
weight: 26
tags: ["OpenShift", "infrastructure pod", "crictl", "CRI-O"]
---

**Author:** Fabrice JAMMES ([LinkedIn](https://www.linkedin.com/in/fabrice-jammes-5b29b042/))

This lab runs on the OpenShift cluster: switch to it first with `kubectx <my-openshift-context>`. It needs the `cluster-admin` role, to open a shell on a node.

## Objective

Investigate what runs on an OpenShift node: the pods, their containers and processes, the logs and the data of the kubelet. Compare with the [Infrastructure pod lab]({{% ref "/1_Labs/infrastructure-pod" %}}) on kind: the container runtime is CRI-O, and there is no infrastructure container.

## Connect to a node

{{%expand "Answer" %}}
No `docker exec`: `oc debug node` starts a privileged pod on the node, with the root filesystem of the node mounted in `/host`.

<!-- ci-skip -->
```bash
oc get nodes
oc debug --as-root node/<node-name>
# In the debug pod: use the binaries of the node
chroot /host
```

Nodes run Red Hat Enterprise Linux CoreOS (RHCOS): do not change anything on them by hand, the Machine Config Operator manages their configuration.
{{% /expand%}}

## `crictl`, pods and processes

{{%expand "Answer" %}}
`crictl` works the same, but the runtime is CRI-O:

<!-- ci-skip -->
```bash
crictl version
# RuntimeName:  cri-o
crictl pods --namespace openshift-dns --name dns-default
crictl ps --pod <pod-id>
ps auxf
```

In `ps auxf`, each container is a child of its own `conmon` process, the monitor of CRI-O, which writes its logs and keeps its exit code. There is no `pause` next to it:

```
/usr/bin/conmon ... -n k8s_dns_dns-default-..._openshift-dns_... -l /var/log/pods/openshift-dns_dns-default-.../dns/0.log ... -r /usr/bin/crun
 \_ coredns -conf /etc/coredns/Corefile
```
{{% /expand%}}

## Where is the "pause" process?

{{%expand "Answer" %}}
There is no infrastructure container on OpenShift: CRI-O runs with `drop_infra_ctr = true`.

<!-- ci-skip -->
```bash
grep -rn drop_infra_ctr /etc/crio/
# /etc/crio/crio.conf.d/00-default:31:drop_infra_ctr = true
```

The small `pinns` tool creates the namespaces of the pod, and pins them as files. A namespace lives as long as a file or a process refers to it, so no process is needed to hold it:

<!-- ci-skip -->
```bash
crictl inspectp <pod-id> | grep '"path"'
#  "path": "/var/run/netns/519d50b8-063b-421e-949b-a515bd4b615d",
#  "path": "/var/run/ipcns/519d50b8-063b-421e-949b-a515bd4b615d",
#  "path": "/var/run/utsns/519d50b8-063b-421e-949b-a515bd4b615d",
ls /var/run/netns | wc -l
```

This saves one process and some memory per pod. The only exception: a pod with `shareProcessNamespace: true`, whose PID namespace cannot be pinned in a file, gets an infrastructure process, `/usr/bin/pod`.
{{% /expand%}}

## Logs and kubelet data

{{%expand "Answer" %}}
- `/var/log/pods` and `/var/lib/kubelet/pods`: same layout as on kind.
- `/var/log` also holds the audit logs and the logs of the control plane: `kube-apiserver`, `etcd`, `openshift-apiserver`, `oauth-server`...
- The logs of the kubelet and CRI-O are in the journal. `oc adm node-logs` reads them without a shell on the node.

<!-- ci-skip -->
```bash
# From your workstation
oc adm node-logs <node-name> -u kubelet | tail
oc adm node-logs <node-name> -u crio | tail
```
{{% /expand%}}

## Conclusion

A pod is a group of containers which share namespaces. With containerd, a `pause` process per pod holds them; on OpenShift, there is no infrastructure container: CRI-O pins the namespaces in files.
