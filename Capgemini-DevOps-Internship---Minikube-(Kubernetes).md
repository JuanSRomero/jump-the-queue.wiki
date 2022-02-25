# Deploying on Minikube (Kubernetes)
This was my last project as intern. Deploying both backend and frontend in Kubernetes, in this case Minikube. For this I would create 2 deployments with a pod each being that the container based on the image of the backend and frontend, after that I would create a service for each of both deployments and then an ingress to be able to manage both of the services.

### Installing Minikube
The installation of Minikube was quite simple, just following the steps made it possible to obtain in a short amount of time.

## Pods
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

To find wich version of the api to use you have to use the following commands 
``` bash
$ kubectl api-resources
```
Then look for the group the resource you are trying to create belongs. For example apps, then you'll have to use the following command.
``` bash
$ kubectl api-versions | grep -E "^apps/"
```
After it you have to define the name of the pod for simplicity reasons, then it is needed to specify the container that will be used by the pod, to be able to try new technologies I used DockerHub instead of nexus, and the image would be always pulled to ensure that the image ain't from a stored version and the pod would be exposed in the port 80 for the frontend and the 8081 for the backend (specified in the build Dockerfile).

## Deployments
After the pods were created I created the Deployments, one for each of backend and frontend.
Backend:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: backend 
  name: backend 
spec: 
  replicas: 1
  selector:
    matchLabels:
      app: backend 
  strategy: {}
  template:
    metadata:
      labels: 
      #nombre del pod
        app: backend
    spec: 
      containers:
      - name: backend
        image: docker.io/juanromero01/jump_the_queue:backend 
        imagePullPolicy: 'Always'
        resources: {}
        ports:
        - containerPort: 80 
```
Frontend:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: frontend
  name: frontend
spec: 
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  strategy: {}
  template:
    metadata:
      labels: 
        app: frontend
    spec: 
      containers:
      - name: frontend
        image: docker.io/juanromero01/jump_the_queue:frontend
        imagePullPolicy: 'Always'
        resources: {}
        ports:
        - containerPort: 8080 
```
The spec part inside of the template will be exactly the same as the created before for the pod. Inside the mdeployment, I tagged the app: as backend and frontend respectively to be able to call it from the service, I called the pod the same way. As for the replicas I only used one for each of the deployments (this is a local test enviroment so theres not a real need  to assure that it's always up.

## Service

Backend:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector:
    app: backend
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
  type: NodePort
```

Frontend:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend
spec:
  selector:
    app: frontend
  ports:
  - port: 8080
    protocol: TCP
    targetPort: 8080
  type: NodePort
```

For the services I specified that each of them used the deployment created before, specifying the name of the app (frontend and backend). Important: for the port part its needed to distinguish between port: port it will be exposed, and targetPort: port where it listens, and, the type of the port has to be a NodePort given that it's a local work and this way it exposes a port to the exterior.

## Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
    - host: kubernetes.docker.internal 
      http:
        paths:
        - path: "/"
          pathType: Prefix
          backend:
            service:
              name: frontend
              port:
                number: 80
        - path: "/jumpthequeue"
          backend:
            service:
              name: backend
              port:
                number: 8081
          pathType: Prefix

```
For this part I specified: 'nginx.ingress.kubernetes.io/rewrite-target: / ', this is the target where the traffic will be redirected.
The host, specified in the system in beforehand is basically the localhost, as it is a local enviroment.
Finally I specified in the path that everything that wants to access '/' (more precisely everything that has / as a Prefix) will be redirected to the frontend service, and when it wants to access to '/jumpthequeue' will be redirected to the backend service. This direcction is selected from the enviroment.prod.ts inside the angular src.

## Real Deployment

For the real deployment in minikube I created a [manifest.yml](https://github.com/JuanSRomero/jump-the-queue/blob/main/minikube/manifest.yml) this way it was more simple to make modifications using the command: 
```bash
$ kubectl apply -f manifest.yml
```
This makes it easier to reconfigure the different parts of the deployment (services, ingress ...)

It was also needed to declare a: 
```bash
minikube tunnel
```
To expose the ingress.