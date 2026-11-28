---
title: 'Understanding StatefulSets'
date: 2025-02-25T14:15:26+10:00
draft: false
weight: 190
tags: ["Kubernetes", "StatefulSet", "Storage", "MongoDB", "Installation", "CKA", "OpenShift"]
---

## Setup

The cluster is shared by the trainees: work in a namespace of your own, labeled with your account.

```bash
ID=$(whoami)
NS=mongo-$ID
kubectl create namespace $NS
kubectl label namespace $NS mongo=$ID
kubectl config set-context --current --namespace=$NS
```

## Semi-Manual Installation

Create a MongoDB StatefulSet.

Apply the [mongo-simple.yaml](https://github.com/k8s-school/k8s-school/blob/master/labs/1_kubernetes/15-10-mongo-simple.yaml) file to create the StatefulSet.
Then apply the [mongo-service.yaml](https://github.com/k8s-school/k8s-school/blob/master/labs/1_kubernetes/15-11-mongo-service.yaml) file to create the headless service.

```bash
kubectl apply -f https://raw.githubusercontent.com/k8s-school/k8s-school/master/labs/1_kubernetes/15-10-mongo-simple.yaml
kubectl apply -f https://raw.githubusercontent.com/k8s-school/k8s-school/master/labs/1_kubernetes/15-11-mongo-service.yaml
```

Check that the pods start in order: `mongo-1` only starts once `mongo-0` is ready.

```bash
kubectl get pods -l app=mongo
kubectl rollout status statefulset mongo --timeout=300s
```

Start a shell in an Ubuntu pod (`kubectl run -i --rm --tty shell --image=ubuntu:24.04 -- bash`), install `nslookup` or `dig`, and attempt a DNS resolution of:

* `mongo`
* `mongo-1.mongo`

What do you observe?

The pods run `mongod --replSet rs0`, but the replica set is not configured yet. Initialize it from `mongo-0`, then add the two other members:

```bash
kubectl exec mongo-0 -c mongodb -- mongosh --quiet --eval '
rs.initiate({_id: "rs0", members: [{_id: 0, host: "mongo-0.mongo:27017"}]});
// Wait until mongo-0 is the primary: rs.add() only works on the primary
while (!db.hello().isWritablePrimary) { sleep(1000); }
rs.add("mongo-1.mongo:27017");
rs.add("mongo-2.mongo:27017");'
```

The commands are run by `mongosh --eval`, not typed in an interactive `mongosh` shell: pasted after `kubectl exec -it mongo-0 -- mongosh`, they would be run by bash once `mongosh` exits.

Check the replica set, after a few seconds:

```bash
kubectl exec mongo-0 -c mongodb -- mongosh --quiet --eval 'rs.status().members.map(m => m.name + " " + m.stateStr)'
# [
#   'mongo-0.mongo:27017 PRIMARY',
#   'mongo-1.mongo:27017 SECONDARY',
#   'mongo-2.mongo:27017 SECONDARY'
# ]
```

{{%expand "Troubleshooting" %}}
- `MongoServerError: no replset config has been received`: `rs.initiate()` was not run on this replica set, run the initialization above.
- A member stays in `STARTUP` or is `(not reachable/healthy)`: `mongo-0` cannot resolve or reach it. Check the headless Service (`kubectl get svc mongo`, `CLUSTER-IP` must be `None`), the DNS name from another pod (`mongo-1.mongo`), and the logs of the member: `kubectl logs mongo-1`.
- `rs.add()` fails with `NotWritablePrimary`: it was run before `mongo-0` became primary, or on another member. Run it again on the primary.
{{% /expand%}}

Try scaling the StatefulSet using `kubectl scale`. What happens?

## Automated Installation

What are the areas for improvement for this StatefulSet?

{{%expand "Answers" %}}
- Support for scaling
- Automatic MongoDB cluster configuration
- Implementation of persistent storage
{{% /expand%}}

First, delete the MongoDB StatefulSet.

```bash
kubectl delete statefulset mongo
```

### Adding an Automated Configuration Script

Apply the [mongo-configmap.yaml](https://github.com/k8s-school/k8s-school/blob/master/labs/1_kubernetes/15-12-mongo-configmap.yaml) file.

```bash
kubectl apply -f https://raw.githubusercontent.com/k8s-school/k8s-school/master/labs/1_kubernetes/15-12-mongo-configmap.yaml
```

### Adding Persistent Storage

Using [this example](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#components) as inspiration, modify the [mongo.yaml](https://github.com/k8s-school/k8s-school/blob/master/labs/1_kubernetes/15-13-mongo.yaml) file to add a `volumeClaimTemplates` section.

{{%expand "Online Solution" %}}
https://github.com/k8s-school/k8s-school/blob/master/labs/1_kubernetes/.solution/15-14-mongo-pvc.yaml

```bash
kubectl apply -f https://raw.githubusercontent.com/k8s-school/k8s-school/master/labs/1_kubernetes/.solution/15-14-mongo-pvc.yaml
```
{{% /expand%}}

Verify that the StatefulSet has started correctly, then list the `PVs` and `PVCs`.

```bash
kubectl rollout status statefulset mongo --timeout=300s
kubectl get pv,pvc
```

Also, ensure that all nodes are subscribed to the cluster using the following command:

<!-- ci-exec
# The init-mongo sidecar configures the replica set: wait for a primary and 3 healthy members
for i in $(seq 60); do
  n=$(kubectl exec mongo-0 -c mongodb -- mongosh --quiet --eval 'rs.status().members.filter(m => m.health == 1 && (m.stateStr == "PRIMARY" || m.stateStr == "SECONDARY")).length' 2>/dev/null || echo 0)
  [ "$n" = 3 ] && break
  sleep 5
done
-->

```bash
kubectl exec mongo-0 -c mongodb -- mongosh --quiet --eval 'rs.status().members.map(m => m.name + " " + m.stateStr)'
```

{{% notice note %}}
The configuration script in the `configmap` is not highly robust and has some side effects.
If one of the `mongo` pods is not present in the `mongo` replicaset, a simple solution is to delete the affected `pod` so that it is automatically recreated and the configuration script runs again.
{{% /notice %}}

### Data Loading

```bash
curl -O https://raw.githubusercontent.com/mongodb/docs-assets/primer-dataset/primer-dataset.json

# Only the primary accepts writes: connect to the replica set, not to a pod
RS="mongodb://mongo-0.mongo:27017/test?replicaSet=rs0"
kubectl exec -i mongo-0 -c mongodb -- mongoimport --uri "$RS" --collection restaurants --drop < primer-dataset.json
```

Finally, test data access:

```bash
kubectl exec mongo-0 -c mongodb -- mongosh --quiet "$RS" --eval "db.restaurants.findOne()"
```

{{% notice warning %}}
OpenShift administration training: stop here. The Rolling Update section below is done later, with the other rolling update labs.
{{% /notice %}}

## Rolling Update

Upgrade MongoDB from `7.0.43` to `7.0.45`, without losing the data and while the replica set keeps a primary.

Work in your namespace, and set the replica set URI again if you start a new shell:

```bash
kubectl config set-context --current --namespace=mongo-$(whoami)
RS="mongodb://mongo-0.mongo:27017/test?replicaSet=rs0"
```

### Canary on one pod

Display the update strategy of the StatefulSet. Then update **only** `mongo-2` to `docker.io/library/mongo:7.0.45`, and check the MongoDB version of each member.

{{%expand "Solution" %}}
```bash
kubectl get statefulset mongo -o jsonpath='{.spec.updateStrategy}{"\n"}'
# {"rollingUpdate":{"maxUnavailable":1,"partition":0},"type":"RollingUpdate"}

# Only the pods with an ordinal >= partition are updated
kubectl patch statefulset mongo -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":2}}}}'
kubectl set image statefulset/mongo mongodb=docker.io/library/mongo:7.0.45 init-mongo=docker.io/library/mongo:7.0.45
kubectl rollout status statefulset/mongo
# partitioned roll out complete: 1 new pods have been updated...

kubectl get pods -l app=mongo -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[0].image,REV:.metadata.labels.controller-revision-hash'
# NAME      IMAGE                            REV
# mongo-0   docker.io/library/mongo:7.0.43   mongo-844478b6d8
# mongo-1   docker.io/library/mongo:7.0.43   mongo-844478b6d8
# mongo-2   docker.io/library/mongo:7.0.45   mongo-74bcf55988

for i in 0 1 2; do echo "mongo-$i $(kubectl exec mongo-$i -c mongodb -- mongosh --quiet --eval 'db.version()')"; done
```

The `controller-revision-hash` label points to a `ControllerRevision`: the StatefulSet keeps its pod templates in these objects (`kubectl get controllerrevisions`), like a Deployment keeps its ReplicaSets.

`partition` is the canary of a StatefulSet: the pods with an ordinal below the partition keep the old revision, even if they are deleted and recreated.
{{% /expand%}}

### Finish the update

Update the other members. In which order are the pods updated? Which member is the primary at the end? Are the data and the PVCs still the same? When does the StatefulSet move on to the next pod, and what does `Ready` mean for a `mongo` pod (look at the `readinessProbe` of the `mongodb` container)?

{{%expand "Solution" %}}
```bash
kubectl get pods -l app=mongo -w &
kubectl patch statefulset mongo -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":0}}}}'
kubectl rollout status statefulset/mongo
kill %1

kubectl exec mongo-0 -c mongodb -- mongosh --quiet --eval 'rs.status().members.map(m => m.name + " " + m.stateStr)'
# [
#   'mongo-0.mongo:27017 SECONDARY',
#   'mongo-1.mongo:27017 SECONDARY',
#   'mongo-2.mongo:27017 PRIMARY'
# ]
kubectl exec mongo-0 -c mongodb -- mongosh --quiet "$RS" --eval "db.restaurants.countDocuments()"
kubectl get pvc -o custom-columns=NAME:.metadata.name,VOLUME:.spec.volumeName
```

- The pods are updated one at a time, in **reverse ordinal order** (`mongo-1`, then `mongo-0`), and each pod must be `Ready` before the next one is deleted.
- When the pod of the primary is deleted, the replica set elects a new primary among the secondaries: the primary is not `mongo-0` any more. This is why the clients must connect to the replica set (`?replicaSet=rs0`) and not to a pod.
- Each new pod gets the PVC of its ordinal back (`database-mongo-<i>`, same volume): the data is not copied, it stays in the volume.

**Ready must mean what the update needs.**

```bash
kubectl get statefulset mongo -o jsonpath='{.spec.template.spec.containers[0].readinessProbe.exec.command}{"\n"}'
# ["mongosh","--quiet","--eval","quit(db.hello().isWritablePrimary || db.hello().secondary ? 0 : 1)"]
```

- The `readinessProbe` reports a member `Ready` only once it is `PRIMARY` or `SECONDARY`, i.e. back in the replica set and replicating.
- Without it, a pod is `Ready` as soon as its containers start, a few seconds before `mongod` rejoins the replica set. The StatefulSet would then delete the next member too early: with 2 members out of 3 down, the replica set loses its majority and its primary, and the writes fail.
- The probe has a side effect on the headless Service: by default, its DNS only publishes the `Ready` pods. But a member needs its DNS name **before** it is `Ready`: `mongod` resolves the host names of the replica set configuration (`mongo-1.mongo:27017`...) to find itself in it, and the primary reaches the new member by this name (the `init-mongo` sidecar of the new member sends `rs.add()` to the replica set, so the primary runs it, then sends heartbeats to the new member). Without its DNS name, a member never joins the replica set, so it is never `Ready`, so it never gets its DNS name: from the start, `mongo-0` could not become primary, and the StatefulSet, which creates the pods in order, would never create `mongo-1`. `publishNotReadyAddresses: true` publishes the DNS names of all the pods:

```bash
kubectl get service mongo -o jsonpath='{.spec.publishNotReadyAddresses}{"\n"}'
# true
```

Just after a restart, `rs.status()` on the new member can still answer `Our replica set config is invalid or we are not a member of it` for a few seconds, while `mongod` finds itself in the configuration: this is why the probe, and not the start of the container, tells when the member is back.
{{% /expand%}}

### Rollback

Roll back the StatefulSet to the previous version, and check the versions and the data.

{{%expand "Solution" %}}
```bash
kubectl rollout history statefulset/mongo
kubectl rollout undo statefulset/mongo
kubectl rollout status statefulset/mongo
for i in 0 1 2; do echo "mongo-$i $(kubectl exec mongo-$i -c mongodb -- mongosh --quiet --eval 'db.version()')"; done
# mongo-0 7.0.43
# mongo-1 7.0.43
# mongo-2 7.0.43
```

The rollback is a rolling update to the previous `ControllerRevision`. Kubernetes only rolls back the pod template, never the data: a patch downgrade (`7.0.45` to `7.0.43`) is safe, but a major downgrade (`8.0` to `7.0`) needs to lower the `featureCompatibilityVersion` of MongoDB **before**. This is the job of a database operator.
{{% /expand%}}

### Going further

- `updateStrategy.type: OnDelete`: the StatefulSet only updates a pod when you delete it, which gives full control on the order (for example: the secondaries first, then `rs.stepDown()` on the primary).
- A database operator (CloudNativePG for PostgreSQL, MongoDB Community Operator) knows the topology: it updates the replicas first and switches the primary over in a controlled way.
- The correction scripts: [MONGODB-install.sh](https://github.com/k8s-school/k8s-school/blob/master/labs/1_kubernetes/.solution/MONGODB-install.sh), [MONGODB-test.sh](https://github.com/k8s-school/k8s-school/blob/master/labs/1_kubernetes/.solution/MONGODB-test.sh), [MONGODB-update.sh](https://github.com/k8s-school/k8s-school/blob/master/labs/1_kubernetes/.solution/MONGODB-update.sh)

## Clean up

```bash
kubectl delete namespace -l mongo=$(whoami)
kubectl config set-context --current --namespace=default
```

---

Congratulations! You have worked with all the fundamental components needed to deploy an application on a Kubernetes cluster 🚀!
