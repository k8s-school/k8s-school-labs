---
title: 'Administration OpenShift'
date: 2026-10-20T08:00:00+02:00
draft: false
weight: 120
tags: ["kubernetes", "labs", "pre-requis", "openshift"]
---

Formation en quatre parties à l'**administration d'OpenShift 4**, plus une partie bonus. Les sujets communs avec Kubernetes utilisent les supports Kubernetes, indiqués avec chaque thème ci-dessous.

{{% notice note %}}
Les travaux pratiques sont rédigés en anglais.
{{% /notice %}}

{{% notice note %}}
Les labs marqués **(optionnel)** sont faits en séance si le temps le permet. Ceux marqués **Pour aller plus loin** sont à faire en autonomie après la formation.
{{% /notice %}}

## Supports utilisés tout au long de la formation

Ces supports servent dans toutes les parties :

- [OPENSHIFT.pdf](https://k8s-school.fr/labs/k8s/pdf/OPENSHIFT.pdf) : différences avec Kubernetes, installation, Machine API, RBAC, SCC
- [C_K8s_02_standard_API.pdf](https://k8s-school.fr/labs/k8s/pdf/C_K8s_02_standard_API.pdf) : rappel des bases de Kubernetes : Deployments, rollouts, StatefulSets, K9s

Ressources techniques, utiles dans tous les labs :

- [ktbx, la boîte à outils Kubernetes](https://github.com/k8s-school/ktbx), dont K9s
- [kubectl essentiel]({{% ref "/Articles/kubectl-essential" %}})

## Partie 1 : introduction

### Retour sur les bases de Kubernetes

**Slides :**

- [E_01_advanced-k8s-cluster-internals.pdf](https://k8s-school.fr/labs/k8s/pdf/E_01_advanced-k8s-cluster-internals.pdf) : fonctionnement interne du cluster, etcd, API server, scheduler

**Labs :**

- [etcd administration](https://k8s-school.fr/labs/k8s/en/1_labs/openshift-etcd/index.html)
- [Kubelet and static pods](https://k8s-school.fr/labs/k8s/en/1_labs/openshift-staticpod/index.html)
- [Kubernetes Controllers](https://k8s-school.fr/labs/k8s/en/1_labs/controller/index.html) (optionnel)
- [Multi-Container Pod Design Patterns](https://k8s-school.fr/labs/k8s/en/1_labs/multi-container-patterns/index.html) (optionnel)
- [Infrastructure pod](https://k8s-school.fr/labs/k8s/en/1_labs/infrastructure-pod/index.html) : investigation d'un nœud kind (optionnel)
- [Infrastructure pod on OpenShift](https://k8s-school.fr/labs/k8s/en/1_labs/openshift-infrastructure-pod/index.html) : investigation d'un nœud OpenShift (optionnel)

### Ingress, Routes et DeploymentConfig

**Slides :**

- [D_01_Ingress.pdf](https://k8s-school.fr/labs/k8s/pdf/D_01_Ingress.pdf)
- [D_08_openshift_ingress-gateway.pdf](https://k8s-school.fr/labs/k8s/pdf/D_08_openshift_ingress-gateway.pdf) : Ingress, Routes et Gateway API

**Labs :**

- [OpenShift Networking: From Ingress to Route](https://k8s-school.fr/labs/k8s/en/1_labs/openshift-ingress-route/index.html)

### Placement des pods : affinité, anti-affinité, taints

**Slides :**

- [E_05_advanced-k8s_advanced_scheduling.pdf](https://k8s-school.fr/labs/k8s/pdf/E_05_advanced-k8s_advanced_scheduling.pdf)

**Labs :**

- [Pod placement: affinity, anti-affinity, taints](https://k8s-school.fr/labs/k8s/en/1_labs/antiaffinity/index.html)

**Article :**

- [Taints et tolérations]({{% ref "/Articles/Taints_and_Tolerations" %}})

## Partie 2 : contrôle d'accès, opérateurs et supervision

### RBAC

**Slides :**

- [E_02_advanced-k8s_RBAC.pdf](https://k8s-school.fr/labs/k8s/pdf/E_02_advanced-k8s_RBAC.pdf)

**Labs :**

- [Service accounts, tokens and kubectl proxy](https://k8s-school.fr/labs/k8s/en/1_labs/service-account/index.html)
- [RBAC](https://k8s-school.fr/labs/k8s/en/1_labs/rbac/index.html)
- [RBAC monitoring](https://k8s-school.fr/labs/k8s/en/1_labs/rbac-secissue/index.html) (optionnel)

### Opérateurs

**Slides :**

- [E_06_advanced-k8s_operators.pdf](https://k8s-school.fr/labs/k8s/pdf/E_06_advanced-k8s_operators.pdf)

**Démo et lab :**

- [Operators with OLM: the Grafana Operator](https://k8s-school.fr/labs/k8s/en/1_labs/openshift-olm/index.html) : le formateur installe l'opérateur depuis la console web (partie 1), puis les stagiaires l'utilisent (partie 2)

### Supervision : métriques applicatives et Thanos

**Slides :**

- [D_03_Prometheus_monitoring.pdf](https://k8s-school.fr/labs/k8s/pdf/D_03_Prometheus_monitoring.pdf)
- [D_05_multicluster-monitoring.pdf](https://k8s-school.fr/labs/k8s/pdf/D_05_multicluster-monitoring.pdf) : Thanos

**Labs :**

- [Monitoring with Prometheus](https://k8s-school.fr/labs/k8s/en/1_labs/prometheus/index.html)
- [Démo de l'opérateur Prometheus](https://github.com/k8s-school/demo-prometheus) (optionnel)

## Partie 3 : sécurité des pods : security context et SCC

### Security context et SCC

**Slides :**

- [E_03_advanced-k8s_Security_node+network.pdf](https://k8s-school.fr/labs/k8s/pdf/E_03_advanced-k8s_Security_node+network.pdf) : security context, Pod Security Admission, NetworkPolicy

**Labs :**

- [Security context](https://k8s-school.fr/labs/k8s/en/1_labs/security-context/index.html) (sur kind)
- [Pod Security Admission](https://k8s-school.fr/labs/k8s/en/1_labs/pod-security-admission/index.html) (sur kind)
- [OpenShift Security Context Constraints (SCC)](https://k8s-school.fr/labs/k8s/en/1_labs/openshift-scc/index.html)
- [NetworkPolicy](https://k8s-school.fr/labs/k8s/en/1_labs/networkpolicy/index.html) (optionnel, sur kind)
- [Helm on OpenShift: Migrating to Security Context Constraints](https://k8s-school.fr/labs/k8s/en/1_labs/helm-openshift-migration/index.html) (optionnel)

## Partie 4 : applications stateful, machines et autoscaling

### Applications stateful

**Slides :**

- [C_K8s_02_standard_API.pdf](https://k8s-school.fr/labs/k8s/pdf/C_K8s_02_standard_API.pdf) : StatefulSets

**Labs :**

- [MongoDB](https://k8s-school.fr/labs/k8s/en/1_labs/mongo/index.html) : jusqu'à la section Rolling Update, faite en partie 5 (bonus)

### MachineSets et zones de disponibilité

**Slides :**

- [OPENSHIFT.pdf](https://k8s-school.fr/labs/k8s/pdf/OPENSHIFT.pdf) : Machine API, MachineSets

**Labs :**

- [OpenShift MachineSets and availability zones](https://k8s-school.fr/labs/k8s/en/1_labs/openshift-machineset/index.html) (sur le cluster Azure IPI partagé)

### Autoscaling

**Slides :**

- [E_04_advanced-k8s_computational_resources.pdf](https://k8s-school.fr/labs/k8s/pdf/E_04_advanced-k8s_computational_resources.pdf)
- [E_04.1_finops.pdf](https://k8s-school.fr/labs/k8s/pdf/E_04.1_finops.pdf) : HPA, VPA, gestion des coûts

**Labs :**

- Requests, limits, quotas et LimitRanges : [scripts](https://github.com/k8s-school/openshift-advanced/tree/main/labs/4_computational_resources), et les exemples de la documentation Kubernetes :
  - [Configure Quotas for API Objects](https://kubernetes.io/docs/tasks/administer-cluster/quota-api-object/)
  - [Limit Storage Consumption](https://kubernetes.io/docs/tasks/administer-cluster/limit-storage-consumption/)
  - [Configure Minimum and Maximum CPU Constraints for a Namespace](https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/cpu-constraint-namespace/)
  - [Configure Default CPU Requests and Limits for a Namespace](https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/cpu-default-namespace/)
- [Horizontal Pod Autoscaling (HPA)](https://k8s-school.fr/labs/k8s/en/1_labs/hpa/index.html)
- [Vertical Pod Autoscaling (VPA)](https://k8s-school.fr/labs/k8s/en/1_labs/vpa/index.html) (optionnel)

## Partie 5 (bonus) : déploiement et dépannage

### Rolling update, rollback, canary et A/B testing

**Slides :**

- [C_K8s_02_standard_API.pdf](https://k8s-school.fr/labs/k8s/pdf/C_K8s_02_standard_API.pdf) : Deployments, rollouts
- [D_08_openshift_ingress-gateway.pdf](https://k8s-school.fr/labs/k8s/pdf/D_08_openshift_ingress-gateway.pdf) : Gateway API

**Labs :**

- [StatefulSet : canary avec partition, rolling update et rollback de MongoDB](https://k8s-school.fr/labs/k8s/en/1_labs/mongo/index.html#rolling-update)
- [Gateway API: canary release and A/B testing](https://k8s-school.fr/labs/k8s/en/1_labs/gateway-api-ab-testing/index.html)
- [Deployments: rolling update, rollback and canary](https://k8s-school.fr/labs/k8s/en/1_labs/rollout/index.html)

### Dépannage

**Slides :**

- [D_06_develop_with_k8s.pdf](https://k8s-school.fr/labs/k8s/pdf/D_06_develop_with_k8s.pdf) : `kubectl debug` et conteneurs éphémères

**Labs :**

- [Debug running pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/) : `kubectl describe`, pods Pending, logs, `kubectl exec`, jusqu'à « Debugging with an ephemeral debug container » (documentation Kubernetes)
- [Debugging with an ephemeral container](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/#ephemeral-container) (documentation Kubernetes)
- Pour aller plus loin : [Troubleshooting an application from A to Z](https://k8s-school.fr/labs/k8s/en/1_labs/troubleshooting/index.html)
