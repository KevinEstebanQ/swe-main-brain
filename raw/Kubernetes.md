[[IBM backend]]
[[K8 Gloassary]]
 ![[Pasted image 20260305134907.png]]
 ![[Pasted image 20260305134926.png]]

## Kubectl command structure
1. [[kubectl commands]]
```python
kubectl [command] [type] [name] [flags]
```

## create Kubernetes Service using nginx image
```
 kubectl create deployment my-deployment1 --image=nginx
```
## Expose deployment as a service
```
  kubectl expose deployment my-deployment1 --port=80 --type=NodePort --name=my-service1

```
## get a list of services
```
kubectl get services
```
1. example output
	```
	NAME          TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
     my-service1   NodePort   172.21.239.89   <none>        80:30986/TCP   13s
	```

## statefullset deployment
1. manages deployment and scaling of pods maintaining a sticky identity for each of the pods, ensuring each pod has a presistent identity and storage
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
             name: web
     volumeClaimTemplates:
     - metadata:
         name: www
       spec:
         accessModes: [ "ReadWriteOnce" ]
         resources:
           requests:
             storage: 1Gi

```
```python
apiVersion: apps/v1 & kind: StatefulSet: Establishes that this resource is a StatefulSet, leveraging the stable, production‑ready apps/v1 API.

metadata.name: my-statefulset: Assigns a human‑readable identifier to the StatefulSet.

spec.serviceName: "nginx": Binds the StatefulSet to a headless Service named “nginx,” ensuring each pod has a stable network identity.

spec.replicas: 3: Orchestrates three pod replicas, each with its own persistent identity.

spec.selector.matchLabels: Directs the StatefulSet to manage pods labeled app: nginx.

spec.template: Defines the pod blueprint:

metadata.labels: app: nginx ensures new pods carry the matching label.
spec.containers configures the nginx container on port 80, named “web.”
volumeClaimTemplates: Automates the creation of a PersistentVolumeClaim named www for each replica, each requesting 1 Gi of storage with ReadWriteOnce access.
```

## Daemon set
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
```python
apiVersion: apps/v1 & kind: DaemonSet: Declares this resource as a DaemonSet under the stable apps/v1 API.

metadata.name: my-daemonset: Provides the DaemonSet’s unique name.

spec.selector.matchLabels: Targets pods labeled name: my-daemonset for scheduling.

spec.template.metadata.labels: Labels the pod template so it matches the selector.

spec.template.spec.containers: Defines a single container named my-daemonset using the nginx image.
```

## deployment Strategies
[[deployment strategies]]

## Rolling updates
automated updates that occur on a scheduled basis
automated controlled app changes pods, work with pod templates like deployments

1. first steps is to add livenessProbes:
![[Pasted image 20260317103319.png]]
then add rolling update strategy to yaml file
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
	name: nginx-test
	spec:
		replicas: 10
		selector:
			matchLabels: 
				service: http-server
			minReadySeconds: 5
			progressDeadlineSeconds: 600
			strategy:
				type: RollingUpdate
				rollingUpdate:
					maxUnavailable: 50%
					maxSurge: 2
```

## Example of Rolling updates
[[rolling updates]]

## ConfigMap
1. api obj used to store non-confidential data in key-value pairs
first we create the config map
```
kubectl create ConfigMap my-config --from-literal=MESSAGE="hello from first config map"
```
 then we add the env in the deployment descriptor
 ```yaml
 env:
 - name: MESSAGE
   valueFrom:
	   configMapKeyRef:
		   name: my-config
		   key: MESSAGE
		   
 ```
 we can  also create it from a file
 my.properties
 ```python
 #my.properties
 MESSAGE=hello from the my.properties file
 
 ```
 add config
 ```
 kubectl create cm my-config --from-file=my.properties
 ```
 or by yaml
 ```python
 #my-config.YAML
 apiVersion: v1
 data:
	 my.properties:
		 MESSAGE=hello from the my.properties file
		 kind: ConfigMap
		 metadata:
			 name: my-config
			 namesapce: default
 ```
 then we apply
 ```
 kubectl apply -f my-config.YAML
 ```
## secrets
creating a secret
```python
kubectl create secret generic api-creds --from-literal=key=mysupersecretapikey
```
```python
kubectl get secret
NAME              TYPE             DATA        AGE
api-creds          OPAQUE           1           5s
```
using the secret, add to the env in the deployment descriptor
```yaml
env:
- name: API-CREDS
  valueFrom:
	  secretKeyRef:
		  name: api-creds
		  key=key
```

## service binding
1. consume external services, manage configs and credentials
