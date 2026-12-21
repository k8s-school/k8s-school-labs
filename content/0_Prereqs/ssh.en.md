---
title: 'Access to Labs'
date: 2024-05-22T14:15:26+10:00
draft: false
weight: 20
tags: ["kubernetes", "ktbx", "prerequisites"]
---

## SSH Access

The password will be provided by the trainer:
```bash
ssh student<ID>@training.k8s-school.fr
```

## The kubeadm lab: your own two nodes

The [kubeadm lab]({{% ref "/1_Labs/kubeadm" %}}) builds a Kubernetes cluster
from scratch, so it needs real machines rather than the shared kind cluster.
Two are provisioned for you:

| Host | Role |
|---|---|
| `student<ID>-1` | master (control plane) |
| `student<ID>-2` | worker |

Reach them from the training server — no password, no key to install:

```bash
ssh student3-1     # logged in as student3; or simply: ssh "$USER-1"
```

## Kubernetes Access

Retrieve the kubeconfig for the shared kind cluster:

```bash
kind export kubeconfig

# Check Kubernetes status
kubectl cluster-info

# Check node status
kubectl get nodes

# Create a namespace
kubectl create namespace <ID-first-name>

# Change the current context's active namespace
kubens <ID-first-name>

# Create a pod
# use "kubectl run --help" to retrieve the correct command
kubectl run <your-pod> ???

# Add a label to the pod
kubectl label pod <your-pod> tutorial=true
```

## Openshift Access

The trainer publishes the crc credentials once the cluster is up, from the `trainer` account:

```bash
crc console --credentials > /tmp/oc-creds.txt
chmod 644 /tmp/oc-creds.txt
```

```bash
# Retrieve password in /tmp/oc-creds.txt
cat /tmp/oc-creds.txt
# The API certificate is self-signed: answer 'y' to the insecure connection prompt
oc login -u kubeadmin https://api.crc.testing:6443

# Watch the cluster
kubectl get nodes

# Check you context
kubectx

# Create a namespace <ID-first-name>
oc new-project --help

# Check you context again
kubectx

# Switch to other context/cluster
# kubectx default/api-crc-testing:6443/kubeadmin
```

### A first surprise

In your own project, start the same image twice: once as a bare pod, once through a Deployment.

```bash
oc run web --image=public.ecr.aws/nginx/nginx:1.29
oc create deployment web --image=public.ecr.aws/nginx/nginx:1.29

# Wait a few seconds
oc get pods
```

```
NAME                   READY   STATUS             RESTARTS     AGE
web                    1/1     Running            0            16s
web-594677dcbf-tppp7   0/1     CrashLoopBackOff   1 (5s ago)   15s
```

The bare pod runs, but the pod of the Deployment crashes:

```bash
oc logs deploy/web
# mkdir() "/var/cache/nginx/client_temp" failed (13: Permission denied)
```

Same image, same project, same user: why does one work and not the other? On a vanilla Kubernetes cluster, such as the kind cluster above, both would run.

{{% notice note %}}
Keep the question in mind: the answer comes later in the training, in the [OpenShift SCC lab]({{% ref "/1_Labs/openshift-scc" %}}).
{{% /notice %}}

```bash
# Clean up
oc delete deployment/web pod/web
```


## Download the Labs

Run one of the commands below to download the labs:

```shell
# Lab for the "Kubernetes Fundamentals" training
git clone https://github.com/k8s-school/k8s-school

# Lab for the "Advanced Kubernetes" training
git clone https://github.com/k8s-school/k8s-advanced

# Lab for the "Advanced OpenShift" training
git clone https://github.com/k8s-school/openshift-advanced
```
