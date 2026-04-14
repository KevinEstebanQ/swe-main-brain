---
title: Kubernetes (K8s)
type: entity
tags: [kubernetes, k8s, orchestration, devops, containers]
sources: [kubernetes-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Kubernetes (K8s)

Container orchestration platform. Automates deployment, scaling, and management of containerized apps. See [[entities/docker]] (containers), [[entities/microservices]].

---

## Command Structure

```bash
kubectl [command] [type] [name] [flags]
```

---

## Common Operations

```bash
# Deploy
kubectl create deployment my-dep --image=nginx
kubectl expose deployment my-dep --port=80 --type=NodePort --name=my-svc
kubectl get services
kubectl get pods
kubectl apply -f manifest.yaml
kubectl delete deployment my-dep
```

---

## Workload Types

### Deployment (stateless)
Standard for stateless apps. Manages ReplicaSets.

### StatefulSet (stateful)
Pods get stable network identity and persistent storage. Each pod has its own PVC.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: my-statefulset
spec:
  serviceName: "nginx"
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 1Gi
```

### DaemonSet
Runs one pod per node. Used for log collectors, monitoring agents.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: my-daemonset
spec:
  selector:
    matchLabels:
      name: my-daemonset
  template:
    metadata:
      labels:
        name: my-daemonset
    spec:
      containers:
      - name: my-daemonset
        image: nginx
```

---

## Rolling Updates & Rollbacks

Automated, controlled app updates. Works with Deployments.

1. Add `livenessProbe` to containers.
2. Set rolling update strategy in Deployment spec:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 50%
    maxSurge: 2
```

**Deploy a new image version:**
```bash
docker build -t my-app .
docker tag my-app user/my-app:2.0
docker push user/my-app:2.0

kubectl set image deployments/my-dep my-app=user/my-app:2.0
kubectl rollout status deployments/my-dep   # watch progress
```

**Rollback:**
```bash
kubectl rollout undo deployments/my-dep
```

---

## ConfigMap

Store non-sensitive config as key-value pairs:

```bash
kubectl create configmap my-config --from-literal=MESSAGE="hello"
kubectl create cm my-config --from-file=my.properties
kubectl apply -f my-config.yaml
```

Reference in pod spec:
```yaml
env:
- name: MESSAGE
  valueFrom:
    configMapKeyRef:
      name: my-config
      key: MESSAGE
```

---

## Secrets

```bash
kubectl create secret generic api-creds --from-literal=key=mysecretapikey
kubectl get secret
```

Reference:
```yaml
env:
- name: API_KEY
  valueFrom:
    secretKeyRef:
      name: api-creds
      key: key
```

> [!important] Secrets are base64-encoded, not encrypted. Use external secret managers (Vault, AWS Secrets Manager) for production. See [[topics/security]].

---

---

## kubectl Command Reference

| Command | Description |
|---------|-------------|
| `kubectl apply -f f.yaml` | Apply config from file |
| `kubectl create` | Create resource |
| `kubectl delete` | Delete resource |
| `kubectl get pods` | List all pods |
| `kubectl get pods -o wide` | List pods with details |
| `kubectl get deployments` | List deployments |
| `kubectl get services` | List services |
| `kubectl describe` | Show resource details |
| `kubectl expose deployment` | Expose as a Service |
| `kubectl run` | Create + run image in pod |
| `kubectl proxy` | Proxy to K8s API server |
| `kubectl config get-clusters` | List kubeconfig clusters |
| `kubectl config get-contexts` | Show current context |
| `kubectl scale deployment` | Scale deployment replicas |
| `kubectl autoscale deployment` | Configure HPA |
| `kubectl get hpa` | List Horizontal Pod Autoscalers |
| `kubectl create configmap` | Create ConfigMap |
| `kubectl rollout status` | Watch rollout progress |
| `kubectl rollout undo` | Rollback deployment |
| `kubectl rollout restart` | Restart containers in deployment |
| `kubectl set image deployment` | Update container image |

---

> [!gap] No notes on: Ingress controllers, Helm charts, namespaces, resource limits/requests, PersistentVolumes. High priority for production K8s work. See [[concepts/deployment-strategies]] for Recreate/Rolling/Blue-Green/Canary. See [[entities/openshift]] for enterprise K8s.
