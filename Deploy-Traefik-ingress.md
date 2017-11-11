## Create RBAC rules

```
$ kubectl apply -f https://raw.githubusercontent.com/containous/traefik/master/examples/k8s/traefik-rbac.yaml
```

## Deploy using a Deployment or DaemonSet
* The scalability is much better when using a Deployment, because you will have a Single-Pod-per-Node model when using the DeaemonSet.
* It is possible to exclusively run a Service on a dedicated set of machines using taints and tolerations with a DaemonSet.
* On the other hand the DaemonSet allows you to access any Node directly on Port 80 and 443, where you have to setup a Service object with a Deployment.

Using deployment
```
$ kubectl apply -f https://raw.githubusercontent.com/containous/traefik/master/examples/k8s/traefik-deployment.yaml
```

Using deamonset
```
$ kubectl apply -f https://raw.githubusercontent.com/containous/traefik/master/examples/k8s/traefik-ds.yaml
```

## Check the pods
```
$ kubectl --namespace=kube-system get pods
```

## Deploy Traefik UI
```
$ kubectl apply -f https://raw.githubusercontent.com/containous/traefik/master/examples/k8s/ui.yaml
```

# Examples

## Name based routing
Create a deployment
```
$ kubectl run nginx --image=nginx --port=80
```

Create a service
```
$ kubectl expose deployment nginx --port=80 --target-port=80 --name=nginx
```

Create an ingress
```
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: nginx
  namespace: default
spec:
  rules:
  - host: nginx.example.com
    http:
      paths:
      - path: /
        backend:
          serviceName: nginx
          servicePort: 80
```
