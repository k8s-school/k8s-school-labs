---
title: 'Infrastructure pod'
date: 2025-02-20T14:15:26+10:00
draft: false
weight: 25
tags: ["Kubernetes", "infrastructure pod", "crictl"]
---

**Author:** Fabrice JAMMES ([LinkedIn](https://www.linkedin.com/in/fabrice-jammes-5b29b042/))

## Objective

Investigate what runs on a kind node: the pods, their containers and processes, the "pause" process, the logs and the data of the kubelet.

{{% notice info %}}
On OpenShift, follow the [Infrastructure pod on OpenShift lab]({{% ref "/1_Labs/openshift-infrastructure-pod" %}}): there is no infrastructure container there.
{{% /notice %}}

See also [Debugging Kubernetes nodes with crictl](https://kubernetes.io/docs/tasks/debug/debug-cluster/crictl/).

## Prerequisites

The lab only reads the node: the shared kind cluster is fine. Switch to it with `kubectx kind-kind`, or use a kind cluster of your own.

<!-- ci-exec
# A new cluster: wait for the service account controller and for CoreDNS
until kubectl get serviceaccount default -n default >/dev/null 2>&1; do sleep 2; done
until kubectl get pods -n kube-system -l k8s-app=kube-dns -o name | grep -q .; do sleep 2; done
kubectl wait -n kube-system --for=condition=Ready pod -l k8s-app=kube-dns --timeout=180s
-->

## Connect to a kind node

{{%expand "Answer" %}}
kind runs each node as a docker container, named after the node. Pick the node that runs a CoreDNS pod, used as an example below:

```bash
docker ps
kubectl get nodes
NODE=$(kubectl get pods -n kube-system -l k8s-app=kube-dns -o jsonpath='{.items[0].spec.nodeName}')
echo $NODE
```

Open a shell on the node, then run the commands of the lab without `docker exec $NODE`:

<!-- ci-skip -->
```bash
docker exec -it $NODE bash
```

The answers below run each command with `docker exec $NODE`, from your workstation.
{{% /expand%}}

## Use `crictl` to list pods and containers

{{%expand "Answer" %}}
- `crictl pods` lists the pod sandboxes.
- `crictl ps -a` lists all the containers, the stopped ones included.

```bash
docker exec $NODE crictl version
# RuntimeName:  containerd
docker exec $NODE crictl pods
docker exec $NODE crictl ps -a
# The containers of one pod: CoreDNS
POD=$(docker exec $NODE crictl pods --namespace kube-system --label k8s-app=kube-dns -q | head -1)
docker exec $NODE crictl ps --pod $POD
```
{{% /expand%}}

## Investigate the relationship between a pod and its container(s)

{{%expand "Answer" %}}
- `crictl inspectp <pod-id>` shows the pod sandbox: its namespaces, its IP, its labels.
- `crictl inspect <container-id>` shows a container: its pid, its mounts, its pod.
- `ps auxf` shows the process tree.

```bash
docker exec $NODE crictl inspectp $POD | grep -E '"(ip|type)"'
CONTAINER=$(docker exec $NODE crictl ps --pod $POD -q | head -1)
docker exec $NODE crictl inspect $CONTAINER | grep -E '"(pid|io.kubernetes.pod.name)"'
docker exec $NODE ps auxf | grep -A2 containerd-shim | grep -v grep | cut -c1-150
```

In `ps auxf`, each pod is a `containerd-shim-runc-v2` process, with the `/pause` process and the processes of the containers as children:

```
/usr/local/bin/containerd-shim-runc-v2 -namespace k8s.io -id <pod-id> -address /run/containerd/containerd.sock
 \_ /pause
 \_ /coredns -conf /etc/coredns/Corefile
```
{{% /expand%}}

## What is the role of the "pause" process?

{{%expand "Answer" %}}
- The "pause" container is the infrastructure container of the pod: it starts first, and creates the namespaces of the pod (network, IPC, UTS), which the other containers join.
- It holds these namespaces while the application containers stop and restart: the pod keeps its IP.
- It does nothing else: it sleeps, and reaps the zombie processes when the pod shares its PID namespace.

Check that a container shares the network namespace of the `pause` process of its pod:

```bash
# A coredns process, its containerd-shim parent, and the pause process of the same pod
docker exec $NODE bash -c '
C=$(pgrep -x coredns | head -1)
S=$(ps -o ppid= -p $C)
P=$(pgrep -P $S -x pause)
readlink /proc/$P/ns/net /proc/$C/ns/net /proc/1/ns/net'
# net:[4026533305]   pause
# net:[4026533305]   coredns: same network namespace as pause
# net:[4026533340]   the node
```
{{% /expand%}}

## Explore the directories `/var/log` and `/var/lib/kubelet`

{{%expand "Answer" %}}
- `/var/log/pods/<namespace>_<pod>_<uid>/<container>/0.log`: the logs of the containers, read by `kubectl logs`.
- `/var/log/containers`: one symbolic link per container to these files, for the log collectors.
- `/var/lib/kubelet/pods/<uid>`: the volumes of each pod, the mounted Secrets and ConfigMaps among them.
- `/var/lib/kubelet/config.yaml`: the configuration of the kubelet.
- The kubelet and containerd are systemd services: their logs are in the journal.

```bash
docker exec $NODE ls /var/log/pods /var/log/containers
docker exec $NODE ls /var/lib/kubelet /var/lib/kubelet/pods
docker exec $NODE grep -E 'staticPodPath|containerRuntimeEndpoint' /var/lib/kubelet/config.yaml
docker exec $NODE journalctl -u kubelet --since -10min --no-pager | tail -5
```
{{% /expand%}}

## Conclusion

A pod is a group of containers which share namespaces. With containerd, a `pause` process per pod holds them.
