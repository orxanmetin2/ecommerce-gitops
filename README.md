# Production-Ready Microservice Platform

## Architecture
- **EKS**: 3 worker node (t3.medium)
- **RDS PostgreSQL**: prod-catalog-db (private subnet)
- **ElastiCache Redis**: prod-redis (cache layer)
- **NGINX Ingress + NLB**: traffic routing
- **ArgoCD**: GitOps deployment (staging: auto, prod: manual)
- **Prometheus + Grafana**: monitoring
- **EFK**: centralized logging

## Endpoints
- API: http://k8s-ingressn-ingressn-3e6dd32e15-9dd92458c7e48e51.elb.us-east-1.amazonaws.com
- ArgoCD: http://3.239.116.69:32428
- Grafana: http://3.239.116.69:32540
- Kibana: http://3.239.116.69:30443

## API Endpoints
- GET /health
- GET /api/products
- POST /api/products
- PUT /api/products/:id
- DELETE /api/products/:id
