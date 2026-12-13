# Observability on AWS EKS Fargate

[![validate](https://github.com/ChaminduAttanayaka/observability-eks-fargate/actions/workflows/validate.yml/badge.svg)](https://github.com/ChaminduAttanayaka/observability-eks-fargate/actions/workflows/validate.yml)

Reference implementation for deploying **Prometheus and Grafana on Amazon EKS Fargate** using Helm, Jenkins, and EFS-backed persistent storage.

## Architecture

```mermaid
flowchart LR
    J[Jenkins pipeline] -->|AWS IAM credentials| K[(EKS API)]
    J -->|helm upgrade --install| NS
    subgraph EKS["Amazon EKS cluster"]
      subgraph NS["Namespace: observability (Fargate profile)"]
        P[Prometheus server] --> PG[Pushgateway]
        P --> KSM[kube-state-metrics]
        G[Grafana] -->|PromQL| P
      end
      W[Application workloads] -->|/metrics scrape| P
    end
    P --> EFS1[(Amazon EFS PV)]
    G --> EFS2[(Amazon EFS PV)]
    S[[grafana-credentials Secret]] --> G
    U((Engineers)) -->|dashboards and alerts| G
```

## Features

- Prometheus and Grafana deployment with Helm
- EKS Fargate scheduling labels/tolerations
- Amazon EFS CSI persistent storage examples
- kube-state-metrics and Pushgateway support
- Node Exporter disabled because Fargate does not provide normal worker-node host access
- Jenkins pipeline using AWS IAM/Jenkins credentials instead of hard-coded secrets
- Reusable alert-rule examples

## Repository layout

```text
.
├── Jenkinsfile
├── manifests/
│   ├── efs-storageclass.yaml
│   ├── grafana-secret.example.yaml
│   └── static-efs-pv.example.yaml
├── values/
│   ├── grafana-values.yaml
│   └── prometheus-values.yaml
├── docs/
│   └── RELEASE_v1.0.0.md
├── CHANGELOG.md
├── SECURITY.md
└── LICENSE
```

## Prerequisites

- Existing Amazon EKS cluster with an EKS Fargate profile matching the `observability` namespace
- AWS CLI, `kubectl`, and Helm on the Jenkins agent
- EFS CSI driver configured when persistence is enabled
- Jenkins AWS credential / IAM role with least-privilege access to the target cluster

## Quick start

1. Create or verify the `observability` namespace and matching Fargate profile.
2. Replace the example EFS volume handle values if using static PVs.
3. Create the Grafana secret from your own secret source; never commit the real secret manifest.
4. Configure the Jenkins parameters/credentials described in `Jenkinsfile`.
5. Run the pipeline.

> The examples intentionally contain no real account IDs, credentials, customer names, internal endpoints, or production secrets.
