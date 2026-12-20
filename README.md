# Lab 15 Git : Introduction à Kubernetes — Pods, Deployments et Services

Dépôt : `https://github.com/lahsainiyassine/lab15-git`

Définition et validation des manifests Kubernetes (`pod-nginx.yaml`, `deployment-nginx.yaml` avec 3 réplicas et `matchLabels`, `service-nginx.yaml`), commandes `kubectl` de déploiement, mise à l'échelle et auto-réparation.

## Commandes principales

```bash
kubectl apply --dry-run=client -f k8s/pod-nginx.yaml
kubectl apply -f k8s/deployment-nginx.yaml
kubectl scale deployment deployment-nginx --replicas=5
```

## Captures d'écran d'exécution

### 1. Validation client-side via `kubectl apply --dry-run=client`
![Validation client-side via `kubectl apply --dry-run=client`](screenshots/01-kubectl-dry-run-validation.png)

### 2. Manifests `pod-nginx.yaml` et `deployment-nginx.yaml`
![Manifests `pod-nginx.yaml` et `deployment-nginx.yaml`](screenshots/02-manifests-pod-et-deployment.png)

### 3. Workflow scaling (`replicas=5`) et résilience Kubernetes
![Workflow scaling (`replicas=5`) et résilience Kubernetes](screenshots/03-scaling-et-auto-reparation.png)
