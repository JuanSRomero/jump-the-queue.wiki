# Deploying on Minikube (Kubernetes)
This was my last project as intern. Deploying both backend and frontend in Kubernetes, in this case Minikube. For this I would create 2 deployments with a pod each being that the container based on the image of the backend and frontend, after that I would create a service for each of both deployments and then an ingress to be able to manage both of the services.

### Installing Minikube
The installation of Minikube was quite simple, just following the steps made it possible to obtain in a short amount of time.

## Creatning the pods
The pods are the smallest deployable computation units that can be created and administrated in K8s.
I created one for backend and one for the frontend, even though inside the deployment I would basically copy and paste the same thing. *Didn't need the pod except for simplicity reasons.

``` yaml
apiVersion: v1
kind: Pod 
metadata:
  name: backend
spec:
  containers:
    - image: docker.io/juanromero01/jump_the_queue:backend
      name: backend
      imagePullPolicy: Always
      resources: {}
      ports:
        - containerPort: 8081
```
```yaml
apiVersion: v1
kind: Pod 
metadata:
  name: frontend
spec:
  containers:
    - image: docker.io/juanromero01/jump_the_queue:frontend
      name: frontend
      imagePullPolicy: Always
      resources: {}
      ports:
        - containerPort: 80
        
```

To find wich version of the api to use you have to use the following command 
``` bash
$ kubectl api-versions | grep -E "^apps/"
```
After it you have to define the name of the pod for simplicity reasons, then it is needed to specify the container that will be used by the pod, to be able to try new technologies I used DockerHub instead of nexus, and the image would be always pulled to ensure that the image ain't from a stored version and the pod would be exposed in the port 80 for the frontend and the 8081 for the backend (specified in the build Dockerfile).

