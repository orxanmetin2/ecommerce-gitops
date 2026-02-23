# E-Commerce GitOps Repository

Helm charts for ecommerce microservice platform managed by ArgoCD.

## Structure
```
helm/my-app/
├── Chart.yaml
├── values.yaml
├── values-staging.yaml
├── values-prod.yaml
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── configmap.yaml
    └── secret.yaml
```

## Environments
| Environment | Sync | Namespace |
|-------------|------|-----------|
| Staging | Auto | app-staging |
| Production | Manual | app-prod |

## App Repository
https://github.com/orxanmetin2/ecommerce-microservice-platform
