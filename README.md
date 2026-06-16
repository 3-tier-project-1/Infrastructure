# devops-infrastructure

This repo controls ALL deployment config for KK FUNDA.
It does NOT contain application code — only infrastructure files.

## Folder Structure

```
devops-infrastructure/
├── nginx/
│   └── nginx.conf          ← Phase 2: bare-server NGINX config
├── docker-compose.yml      ← Phase 3: full Docker stack
├── k8s/
│   ├── namespace.yaml
│   ├── mongo-deployment.yaml
│   ├── mongo-service.yaml
│   ├── backend-deployment.yaml
│   ├── backend-service.yaml
│   ├── frontend-deployment.yaml
│   ├── frontend-service.yaml
│   └── ingress.yaml
└── README.md
```

## Phase 2 — Bare Servers
See: nginx/nginx.conf

## Phase 3 — Docker Compose
See: docker-compose.yml

## Phase 4 — Kubernetes
See: k8s/

## Phase 5 — AWS Production
VPC + public/private subnets + EKS + ALB — see README Phase 5 section below.
