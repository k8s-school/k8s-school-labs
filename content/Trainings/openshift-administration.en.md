---
title: 'OpenShift administration'
date: 2026-10-20T08:00:00+02:00
draft: false
weight: 120
tags: ["kubernetes", "labs", "pre-requisite", "openshift"]
---

Four-part training on **OpenShift 4 administration**, plus a bonus part. Topics shared with vanilla Kubernetes use the Kubernetes slides, listed with each topic below.

{{% notice note %}}
Labs marked **(optional)** are done in class if time allows. Labs marked **Going further** are for self-study after the training.
{{% /notice %}}

## Slides used throughout the training

These decks are used across all parts:

- [OPENSHIFT.pdf](https://k8s-school.fr/labs/k8s/pdf/OPENSHIFT.pdf): differences with vanilla Kubernetes, installation, Machine API, RBAC, SCCs
- [C_K8s_02_standard_API.pdf](https://k8s-school.fr/labs/k8s/pdf/C_K8s_02_standard_API.pdf): Kubernetes basics reminder: Deployments, rollouts, StatefulSets, K9s

Technical resources, useful in every lab:

- [ktbx, the Kubernetes toolbox](https://github.com/k8s-school/ktbx), including K9s
- [kubectl essentials]({{% ref "/Articles/kubectl-essential" %}})

## Part 1: Introduction

### Back to Kubernetes basics

**Slides:**

- [E_01_advanced-k8s-cluster-internals.pdf](https://k8s-school.fr/labs/k8s/pdf/E_01_advanced-k8s-cluster-internals.pdf): cluster internals, etcd, API server, scheduler

**Labs:**

- [etcd administration]({{% ref "/1_Labs/openshift-etcd" %}})
- [Kubelet and static pods]({{% ref "/1_Labs/openshift-staticpod" %}})
- [Kubernetes Controllers]({{% ref "/1_Labs/controller" %}}) (optional)
- [Multi-Container Pod Design Patterns]({{% ref "/1_Labs/multi-container-patterns" %}}) (optional)
- [Infrastructure pod]({{% ref "/1_Labs/infrastructure-pod" %}}): investigate a kind node (optional)
- [Infrastructure pod on OpenShift]({{% ref "/1_Labs/openshift-infrastructure-pod" %}}): investigate an OpenShift node (optional)

### Ingress, Routes and DeploymentConfig

**Slides:**

- [D_01_Ingress.pdf](https://k8s-school.fr/labs/k8s/pdf/D_01_Ingress.pdf)
- [D_08_openshift_ingress-gateway.pdf](https://k8s-school.fr/labs/k8s/pdf/D_08_openshift_ingress-gateway.pdf): Ingress, Routes and Gateway API

**Labs:**

- [OpenShift Networking: From Ingress to Route]({{% ref "/1_Labs/openshift-ingress-route" %}})

### Pod placement: affinity, anti-affinity, taints

**Slides:**

- [E_05_advanced-k8s_advanced_scheduling.pdf](https://k8s-school.fr/labs/k8s/pdf/E_05_advanced-k8s_advanced_scheduling.pdf)

**Labs:**

- [Pod placement: affinity, anti-affinity, taints]({{% ref "/1_Labs/antiaffinity" %}})

**Article:**

- [Taints and tolerations]({{% ref "/Articles/Taints_and_Tolerations/01-Taints" %}})

## Part 2: Access control, operators and monitoring

### RBAC

**Slides:**

- [E_02_advanced-k8s_RBAC.pdf](https://k8s-school.fr/labs/k8s/pdf/E_02_advanced-k8s_RBAC.pdf)

**Labs:**

- [Service accounts, tokens and kubectl proxy]({{% ref "/1_Labs/service-account" %}})
- [RBAC]({{% ref "/1_Labs/rbac" %}})
- [RBAC monitoring]({{% ref "/1_Labs/rbac-secissue" %}}) (optional)

### Operators

**Slides:**

- [E_06_advanced-k8s_operators.pdf](https://k8s-school.fr/labs/k8s/pdf/E_06_advanced-k8s_operators.pdf)

**Demo and lab:**

- [Operators with OLM: the Grafana Operator]({{% ref "/1_Labs/openshift-olm" %}}): the trainer installs the operator from the web console (Part 1), then the trainees use it (Part 2)

### Monitoring: application metrics and Thanos

**Slides:**

- [D_03_Prometheus_monitoring.pdf](https://k8s-school.fr/labs/k8s/pdf/D_03_Prometheus_monitoring.pdf)
- [D_05_multicluster-monitoring.pdf](https://k8s-school.fr/labs/k8s/pdf/D_05_multicluster-monitoring.pdf): Thanos

**Labs:**

- [Monitoring with Prometheus]({{% ref "/1_Labs/prometheus" %}})
- [Prometheus operator demo](https://github.com/k8s-school/demo-prometheus) (optional)

## Part 3: Pod security: security context and SCCs

### Security context and SCCs

**Slides:**

- [E_03_advanced-k8s_Security_node+network.pdf](https://k8s-school.fr/labs/k8s/pdf/E_03_advanced-k8s_Security_node+network.pdf): security context, Pod Security Admission, NetworkPolicy

**Labs:**

- [Security context]({{% ref "/1_Labs/security-context" %}}) (on kind)
- [Pod Security Admission]({{% ref "/1_Labs/pod-security-admission" %}}) (on kind)
- [OpenShift Security Context Constraints (SCC)]({{% ref "/1_Labs/openshift-scc" %}})
- [NetworkPolicy]({{% ref "/1_Labs/networkpolicy" %}}) (optional, on kind)
- [Helm on OpenShift: Migrating to Security Context Constraints]({{% ref "/1_Labs/helm-openshift-migration" %}}) (optional)

## Part 4: Stateful applications, machines and autoscaling

### Stateful applications

**Slides:**

- [C_K8s_02_standard_API.pdf](https://k8s-school.fr/labs/k8s/pdf/C_K8s_02_standard_API.pdf): StatefulSets

**Labs:**

- [MongoDB]({{% ref "/1_Labs/mongo" %}}): up to the Rolling Update section, which is done in Part 5 (bonus)

### MachineSets and availability zones

**Slides:**

- [OPENSHIFT.pdf](https://k8s-school.fr/labs/k8s/pdf/OPENSHIFT.pdf): Machine API, MachineSets

**Labs:**

- [OpenShift MachineSets and availability zones]({{% ref "/1_Labs/openshift-machineset" %}}) (on the shared Azure IPI cluster)

### Autoscaling

**Slides:**

- [E_04_advanced-k8s_computational_resources.pdf](https://k8s-school.fr/labs/k8s/pdf/E_04_advanced-k8s_computational_resources.pdf)
- [E_04.1_finops.pdf](https://k8s-school.fr/labs/k8s/pdf/E_04.1_finops.pdf): HPA, VPA, cost management

**Labs:**

- Requests, limits, quotas and LimitRanges: [scripts](https://github.com/k8s-school/openshift-advanced/tree/main/labs/4_computational_resources), and the examples of the Kubernetes documentation:
  - [Configure Quotas for API Objects](https://kubernetes.io/docs/tasks/administer-cluster/quota-api-object/)
  - [Limit Storage Consumption](https://kubernetes.io/docs/tasks/administer-cluster/limit-storage-consumption/)
  - [Configure Minimum and Maximum CPU Constraints for a Namespace](https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/cpu-constraint-namespace/)
  - [Configure Default CPU Requests and Limits for a Namespace](https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/cpu-default-namespace/)
- [Horizontal Pod Autoscaling (HPA)]({{% ref "/1_Labs/hpa" %}})
- [Vertical Pod Autoscaling (VPA)]({{% ref "/1_Labs/vpa" %}}) (optional)

## Part 5 (bonus): Deployment and troubleshooting

### Rolling updates, rollback, canary and A/B testing

**Slides:**

- [C_K8s_02_standard_API.pdf](https://k8s-school.fr/labs/k8s/pdf/C_K8s_02_standard_API.pdf): Deployments, rollouts
- [D_08_openshift_ingress-gateway.pdf](https://k8s-school.fr/labs/k8s/pdf/D_08_openshift_ingress-gateway.pdf): Gateway API

**Labs:**

- [StatefulSet: canary with partition, rolling update and rollback of MongoDB](https://k8s-school.fr/labs/k8s/en/1_labs/mongo/index.html#rolling-update)
- [Gateway API: canary release and A/B testing]({{% ref "/1_Labs/gateway-api-ab-testing" %}})
- [Deployments: rolling update, rollback and canary]({{% ref "/1_Labs/rollout" %}})

### Troubleshooting

**Slides:**

- [D_06_develop_with_k8s.pdf](https://k8s-school.fr/labs/k8s/pdf/D_06_develop_with_k8s.pdf): `kubectl debug` and ephemeral containers

**Labs:**

- [Debug running pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/): `kubectl describe`, Pending pods, logs, `kubectl exec`, up to "Debugging with an ephemeral debug container" (Kubernetes documentation)
- [Debugging with an ephemeral container](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/#ephemeral-container) (Kubernetes documentation)
- Going further: [Troubleshooting an application from A to Z]({{% ref "/1_Labs/troubleshooting" %}})
