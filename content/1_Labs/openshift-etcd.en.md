---
title: 'etcd administration'
date: 2024-06-30T14:15:26+10:00
draft: false
weight: 215
tags: ["openshift", "etcd", "control-plane"]
---

**Author:** Fabrice JAMMES ([LinkedIn](https://www.linkedin.com/in/fabrice-jammes-5b29b042/)).

This lab runs on the OpenShift cluster: switch to it first with `kubectx <my-openshift-context>`.

{{% notice info %}}
OpenShift only. On Kubernetes (kubeadm, kind), follow the [etcd backup and restore lab]({{% ref "/1_Labs/etcd-backup" %}}).
{{% /notice %}}

## Exercice 1: display Kubernetes and Openshift resources

- Retrieve `etcd` pod name
{{%expand "Answer" %}}
```bash
# Wait for etcd pod to be up
kubectl  wait --timeout=240s --for=condition=Ready -n "openshift-etcd" pods -l "app=etcd,etcd=true,k8s-app=etcd"

etcd_pod=$(kubectl get pods -n "openshift-etcd" -l "app=etcd,etcd=true,k8s-app=etcd" -o jsonpath='{.items[0].metadata.name}')
```
{{% /expand%}}

- Launch `etcdctl --help` inside `etcd` pod
{{%expand "Answer" %}}
```bash
# Display Kubernetes keys
kubectl exec -t -n "openshift-etcd" "$etcd_pod" -- etcdctl --help
```
{{% /expand%}}

- Use `etcdctl get ...`  to display Kubernetes and Openshift keys
{{%expand "Answer" %}}
```bash
# Display Kubernetes keys
kubectl exec -t -n "openshift-etcd" "$etcd_pod" -- etcdctl get /kubernetes.io --keys-only --prefix

# Display OpenShift keys (CustomResources)
kubectl exec -t -n "openshift-etcd" "$etcd_pod" --  \
    sh -c "echo \$ETCDCTL_CERT \$ETCDCTL_KEY \$ETCDCTL_CACERT && etcdctl get /openshift.io --keys-only --prefix"
```
{{% /expand%}}


## Exercice 2: perform an etcd backup and check its status

- Perform etcd snapshot with `etcdctl`
{{%expand "Answer" %}}
```bash
kubectl exec -t -n "openshift-etcd" "$etcd_pod" --  \
    sh -c "etcdctl \
    snapshot save /var/lib/etcd/etcd-snapshot.db"
```
{{% /expand%}}

- Check the status of the snapshot with `etcdutl` (`etcdctl snapshot status` was removed in etcd 3.6)
{{%expand "Answer" %}}
```bash
kubectl exec -t -n "openshift-etcd" "$etcd_pod" --  \
    sh -c "etcdutl \
    -w fields snapshot status /var/lib/etcd/etcd-snapshot.db"
```
{{% /expand%}}

- The backup is inside the `etcd` pod, find a technique to retrieve it on a secure storage.
{{%expand "Answer" %}}
```bash
# Proposal #1
kubectl cp -n "openshift-etcd" "$etcd_pod":/var/lib/etcd/etcd-snapshot.db  ./etcd-snapshot.db

# Proposal #2: check the location of '/var/lib/etcd'
kubectl describe pod -n "openshift-etcd" "$etcd_pod"
```
{{% /expand%}}

## Exercice 3: the OpenShift backup script

You did the backup by hand with `etcdctl`: this is what happens under the hood. For a real backup, OpenShift provides its own scripts, on each control plane node, in `/usr/local/bin`. They are maintained by the etcd cluster operator: use them rather than `etcdctl` in production.

- Run `/usr/local/bin/cluster-backup.sh` on a control plane node, then compare its output with your own snapshot: what does it save in addition, and why?
{{%expand "Answer" %}}
```bash
NODE=$(oc get nodes -l node-role.kubernetes.io/control-plane -o jsonpath='{.items[0].metadata.name}')
oc debug node/$NODE -- chroot /host /usr/local/bin/cluster-backup.sh /home/core/assets/backup
# ...
# Snapshot saved at /home/core/assets/backup/snapshot_2026-11-30_124523.db
# {"hash":785686592,"revision":60554,"totalKey":3784,"totalSize":88399872,"version":"3.6.0"}
# snapshot db and kube resources are successfully saved to /home/core/assets/backup
oc debug node/$NODE -- chroot /host ls /home/core/assets/backup
# snapshot_2026-11-30_124523.db  static_kuberesources_2026-11-30_124523.tar.gz
```

`cluster-backup.sh` is a wrapper around `etcdctl snapshot save`: the `.db` file is the same kind of snapshot as yours, and the script checks it with `etcdutl snapshot status`. It also saves `static_kuberesources_*.tar.gz`: the manifests, certificates and keys of the static pods of the control plane (etcd, API server, controller manager, scheduler), at the revision matching the snapshot. The restore needs them to restart a control plane consistent with the data.

The backup is on the node, readable by `root` only: copy it to a secure storage, out of the cluster.
{{% /expand%}}

## Going further: the restore

{{% notice warning %}}
**Do not restore etcd during the training.** A restore stops the control plane and brings the whole cluster back to the state of the backup: on the shared training cluster, it breaks the cluster of all the participants. Try it after the training, on a cluster of your own.
{{% /notice %}}

To see the mechanism, restore an `etcdctl` snapshot on your own kind cluster: [etcd backup and restore lab]({{% ref "/1_Labs/etcd-backup" %}}), section "Going further". `etcdutl snapshot restore` writes a new data directory from the snapshot, and etcd restarts on it: `cluster-restore.sh` automates these steps on OpenShift, plus the static pods of the control plane.

The restore procedure, in short:

1. Copy the backup directory to one control plane node, the recovery host, and reach the other control plane nodes over ssh.
2. On the recovery host, run `sudo -E /usr/local/bin/cluster-restore.sh /home/core/<etcd-backup-directory>`: it stops the static pods of the control plane, and restores etcd from the snapshot.
3. Follow the documentation for the other control plane nodes, the kubelets and the pending certificates (`oc adm certificate approve`): the etcd operator then re-creates the other etcd members.

With no backup, when a majority of the etcd members is lost, `sudo -E /usr/local/bin/quorum-restore.sh` creates a new single-member etcd cluster from the local data of the recovery host. The other nodes then join it.

Official documentation: [Control plane backup and restore](https://docs.redhat.com/en/documentation/openshift_container_platform/latest/html/backup_and_restore/control-plane-backup-and-restore).
