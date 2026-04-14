[[Kubernetes]]

1. create new images for application to rollout
```dockerfile
docker build -t hello-kubernetes .

docker tag hello-kubernetes upkar/hello-kubernetes:2.0
docker push upkar/hello-kubernetes:2.0
```
2. apply newimage to your deployments in k8
```kubectl
kubectl set image deployments/hello-kubernetes hello-kubernetes=upkar/hello-kubernetes:2.0
```
3. finally check the status of the rollout
```kubectl
kubectl rollout status deployments/hello-kubernetes
```

## Roll-backs
```kubectl
kebectl rollout undo deployments/hello-kubernetes
```