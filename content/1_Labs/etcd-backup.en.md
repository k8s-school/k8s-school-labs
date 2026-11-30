---
title: 'etcd backup and restore'
date: 2026-11-02T10:00:00+01:00
draft: false
weight: 217
tags: ["kubernetes", "etcd", "backup", "control plane", "CKA", "CKS"]
---

**Author:** Fabrice JAMMES ([LinkedIn](https://www.linkedin.com/in/fabrice-jammes-5b29b042/)).

## Objective

- Read the keys of the Kubernetes objects in etcd, with `etcdctl` inside the `etcd` pod and the client certificates of etcd
- Back up etcd with a snapshot, and check the snapshot
- Know how to restore the snapshot, to try on your own cluster after the training

etcd holds the whole state of the cluster: all the objects, including the Secrets. A backup of etcd is the backup of the cluster, and a sensitive file. The OpenShift version of this lab is [etcd administration]({{% ref "/1_Labs/openshift-etcd" %}}).

Official documentation, available in the exam: [Operating etcd clusters for Kubernetes](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/).

## Prerequisites

Use a kind cluster of your own, never a shared one.

```bash
# On the CKS training server, use your own cluster ($CLUSTER_NAME),
# elsewhere create a cluster for the lab
CLUSTER=${CLUSTER_NAME:-etcd-backup-$(whoami)}
kind get clusters | grep -qx $CLUSTER || kind create cluster --name $CLUSTER
kind export kubeconfig --name $CLUSTER
CP=$CLUSTER-control-plane
```

<!-- ci-exec
# A new cluster: wait for the service account controller
until kubectl get serviceaccount default -n default >/dev/null 2>&1; do sleep 2; done
-->

`$CP` is the control plane node: kind runs it as a docker container. `etcd` runs on it as a static pod, in the `kube-system` namespace. The image of the `etcd` pod contains `etcdctl` and `etcdutl`: run them inside the pod, with `kubectl exec`.

```bash
kubectl wait --timeout=240s --for=condition=Ready -n kube-system pods -l component=etcd,tier=control-plane
ETCD_POD=$(kubectl get pods -n kube-system -l component=etcd,tier=control-plane -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n kube-system $ETCD_POD -- etcdctl version
```

{{% notice note %}}
The image of the `etcd` pod is minimal: no shell, no `tar`. `kubectl exec ... -- sh -c` and `kubectl cp` do not work, call the binaries directly. In the exam, `etcdctl` and `etcdutl` are usually installed on the control plane node: the commands are the same, without `kubectl exec`.
{{% /notice %}}

## Exercise 1: the keys of the Kubernetes objects

1. Which address does etcd listen on? Which certificates does a client need?
2. List the keys of the `default` namespace in etcd. Under which prefix does Kubernetes store its objects?

{{% notice tip %}}
Read the command line of the `etcd` static pod: `--listen-client-urls`, `--trusted-ca-file`, `--cert-file`, `--key-file`.
{{% /notice %}}

{{%expand "Solution" %}}
```bash
# Or read /etc/kubernetes/manifests/etcd.yaml on the control plane node
kubectl get pod -n kube-system $ETCD_POD -o jsonpath='{.spec.containers[0].command}' | tr ',' '\n' | grep -E 'client-urls|trusted-ca|cert-file|key-file'
# "--advertise-client-urls=https://172.18.0.3:2379"
# "--cert-file=/etc/kubernetes/pki/etcd/server.crt"
# "--key-file=/etc/kubernetes/pki/etcd/server.key"
# "--listen-client-urls=https://127.0.0.1:2379,https://172.18.0.3:2379"
# "--trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt"
```

etcd only accepts the clients which present a certificate signed by its CA (`--client-cert-auth=true`). The API server uses `/etc/kubernetes/pki/apiserver-etcd-client.crt`; inside the `etcd` pod, `etcdctl` can use the `server` certificate of etcd, mounted from `/etc/kubernetes/pki/etcd` on the node. `etcdctl` connects to `127.0.0.1:2379` by default.

```bash
kubectl exec -n kube-system $ETCD_POD -- etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint health
# 127.0.0.1:2379 is healthy: successfully committed proposal: took = ...

kubectl exec -n kube-system $ETCD_POD -- etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry --prefix --keys-only | grep /default/ | head
# /registry/configmaps/default/kube-root-ca.crt
# /registry/serviceaccounts/default/default
# /registry/services/endpoints/default/kubernetes
# /registry/services/specs/default/kubernetes
kubectl exec -n kube-system $ETCD_POD -- etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry --prefix --keys-only | grep -c .
```

Kubernetes stores each object under `/registry/<resource>/<namespace>/<name>`, or `/registry/<resource>/<name>` for the cluster-wide ones. OpenShift stores them under `/kubernetes.io` and `/openshift.io`.

The values are in protobuf, not in JSON: `etcdctl get` shows them with binary parts. The Secrets are readable in clear, unless they are encrypted at rest, see the [etcd encryption lab]({{% ref "/1_Labs/etcd-encryption" %}}).
{{% /expand%}}

## Exercise 2: back up etcd

1. Create a ConfigMap `before-backup` in the `default` namespace. It is a witness: after a restore, it shows whether the cluster really came back to the state of the snapshot.
2. Save a snapshot of etcd in `/var/lib/etcd/snapshot.db`, with `etcdctl` inside the `etcd` pod.
3. Check the snapshot with `etcdutl`: its hash, its revision, its number of keys.
4. Copy the snapshot out of the cluster.

{{%expand "Solution" %}}
```bash
kubectl create configmap before-backup --from-literal=state=saved

kubectl exec -n kube-system $ETCD_POD -- etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /var/lib/etcd/snapshot.db
# Snapshot saved at /var/lib/etcd/snapshot.db

kubectl exec -n kube-system $ETCD_POD -- etcdutl --write-out=table snapshot status /var/lib/etcd/snapshot.db
# +----------+----------+------------+------------+---------+
# |   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE | VERSION |
# +----------+----------+------------+------------+---------+
# | 96a39c4b |      502 |        354 |     1.0 MB |   3.6.0 |
# +----------+----------+------------+------------+---------+
```

`etcdctl snapshot save` asks the running etcd for a consistent copy of its database. `etcdutl` works on the files, offline: `etcdctl snapshot status` and `etcdctl snapshot restore` were removed in etcd 3.6, use `etcdutl`.

`/var/lib/etcd` in the pod is the `hostPath` volume `etcd-data`: the snapshot is on the control plane node, in `/var/lib/etcd/snapshot.db`. `kubectl cp` needs `tar` in the container, so copy the file from the node:

```bash
kubectl get pod -n kube-system $ETCD_POD -o jsonpath='{.spec.volumes}'
# [...{"hostPath":{"path":"/var/lib/etcd","type":"DirectoryOrCreate"},"name":"etcd-data"}]

# In the exam: scp from the control plane node
docker cp $CP:/var/lib/etcd/snapshot.db ./etcd-snapshot.db
ls -l etcd-snapshot.db
```

The snapshot holds all the Secrets of the cluster: store it outside the node, encrypted, with restricted access. A backup left on the control plane node disappears with the node.
{{% /expand%}}

## Going further: restore the snapshot

{{% notice warning %}}
**Do not restore etcd during the training.** A restore stops the API server and brings the whole cluster back to the state of the snapshot: on the training cluster, it breaks the next labs. Try it after the training, on a cluster of your own, e.g. `kind create cluster --name etcd-restore`.
{{% /notice %}}

Leads for the restore, on a single control plane node:

1. Delete the ConfigMap `before-backup`, to check later that the restore gets it back.
2. Restore the snapshot in a **new** data directory, with `etcdutl snapshot restore <snapshot> --data-dir <new-dir>`: inside the `etcd` pod, a directory under `/var/lib/etcd` is on the node.
3. Stop the API server: move `kube-apiserver.yaml` out of `/etc/kubernetes/manifests`. Otherwise it keeps serving its cache, newer than the restored etcd.
4. In `/etc/kubernetes/manifests/etcd.yaml`, point the `hostPath` of the volume `etcd-data` to the new directory. The kubelet re-creates the `etcd` pod.
5. Move `kube-apiserver.yaml` back, then check that `before-backup` exists again.

**For the CKS exam**: save a copy of the manifests **outside** `/etc/kubernetes/manifests`, e.g. in `/root`. The kubelet runs every file of this directory as a static pod: a backup copy there would start a second etcd.

Official documentation: [Restoring an etcd cluster](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#restoring-an-etcd-cluster).

## Questions

1. Why restore in a new directory, rather than in `/var/lib/etcd`?
2. Who can read the snapshot of etcd? What does it contain?
3. How does the restore work on a cluster with three control plane nodes?

{{%expand "Answers" %}}
1. `etcdutl snapshot restore` refuses a directory which is not empty, and keeping the old directory allows going back if the restore fails.
2. Anybody who can read the file: it contains all the objects of the cluster, so all the Secrets, in clear unless they are encrypted at rest. Protect it like the keys of the cluster.
3. Restore the same snapshot on each member, with its own `--name`, `--initial-cluster` and `--initial-advertise-peer-urls`: the restore creates a new etcd cluster from the snapshot. See [Restoring an etcd cluster](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#restoring-an-etcd-cluster).
{{% /expand%}}

## Clean up

```bash
kubectl delete configmap before-backup --ignore-not-found
rm -f etcd-snapshot.db
docker exec $CP rm -f /var/lib/etcd/snapshot.db
# Delete the cluster only if it was created for the lab
if [ -z "${CLUSTER_NAME:-}" ]; then kind delete cluster --name $CLUSTER; fi
```
