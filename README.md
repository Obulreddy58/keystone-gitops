# Keystone GitOps

ArgoCD GitOps repository for the Keystone platform. This repo contains all ArgoCD configurations — projects, ApplicationSets, Helm charts, and environment values.

## Structure

```
keystone-gitops/
├── argocd/                         # ArgoCD system configs
│   ├── projects/                   # AppProject definitions (one per team)
│   │   ├── data-engineering.yaml
│   │   ├── payments.yaml
│   │   └── ml-platform.yaml
│   └── applicationsets/            # ApplicationSets (one per service)
│       ├── data-engineering/
│       │   └── events-api.yaml
│       ├── payments/
│       │   └── payment-service.yaml
│       └── ml-platform/
│           └── inference-api.yaml
├── charts/                         # Helm charts (one per service)
│   ├── data-engineering/
│   │   └── events-api/
│   │       ├── Chart.yaml
│   │       ├── values.yaml
│   │       └── templates/
│   ├── payments/
│   │   └── payment-service/
│   │       ├── Chart.yaml
│   │       ├── values.yaml
│   │       └── templates/
│   └── ml-platform/
│       └── inference-api/
├── environments/                   # Per-environment value overrides
│   ├── data-engineering/
│   │   └── events-api/
│   │       ├── dev.yaml
│   │       ├── staging.yaml
│   │       └── prod.yaml
│   └── payments/
│       └── payment-service/
│           ├── dev.yaml
│           ├── staging.yaml
│           └── prod.yaml
└── clusters/                       # Cluster-specific configs
    ├── data-eng-eks-prod/
    │   └── cluster-config.yaml
    ├── payments-eks-prod/
    │   └── cluster-config.yaml
    └── ml-platform-eks-prod/
        └── cluster-config.yaml
```

## How It Works

1. Developer requests **ArgoCD Onboarding** via the Keystone platform
2. Platform generates:
   - `argocd/projects/{team}.yaml` — AppProject with RBAC
   - `argocd/applicationsets/{team}/{service}.yaml` — ApplicationSet for multi-env deployment
   - `charts/{team}/{service}/` — Helm chart scaffolding
   - `environments/{team}/{service}/{env}.yaml` — Environment-specific values
3. PR is created in this repo → reviewed → merged
4. ArgoCD auto-syncs and deploys the service

## ArgoCD Sync Flow

```
Git Push → ArgoCD detects change → Helm template → K8s apply → Health check
              ↓                        ↓                          ↓
         Webhook/Poll           values.yaml + env.yaml      Rollback on fail
```

## Related Repos

| Repo | Description |
|------|-------------|
| [keystone-platform](https://github.com/Obulreddy58/keystone-platform) | Platform API that generates GitOps configs |
| [keystone-modules](https://github.com/Obulreddy58/keystone-modules) | Terraform modules (EKS clusters where ArgoCD runs) |
| [keystone-sre](https://github.com/Obulreddy58/keystone-sre) | Observability stack deployed via ArgoCD |
