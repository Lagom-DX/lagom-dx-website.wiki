## Enable ingress
```
microk8s.enable ingress

```
## Deploy , expose and demo app
```
kubectl create deployment web --image=gcr.io/google-samples/hello-app:1.0
kubectl expose deployment web --type=NodePort --port=8080
```

## Veify service is working
```
kubectl get service web

Output

NAME   TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
web    NodePort   10.152.183.137   <none>        8080:30657/TCP   10h

```
## Create ingress yaml example-ingress.yaml
```
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: example-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$1
spec:
  rules:
  - host: hello-world.192.168.23.31.nip.io
    http:
      paths:
        - path: /
          backend:
            serviceName: web
            servicePort: 8080
```
## Create ingress resource 
```
kubectl apply -f example-ingress.yaml
```

## Verify ingress 
```
kubectl get ingress

NAME              CLASS    HOSTS                              ADDRESS     PORTS   AGE
example-ingress   <none>   hello-world.192.168.23.31.nip.io   127.0.0.1   80      38s

```
## Verify ingress traffic
```
curl hello-world.192.168.23.31.nip.io
```
Output:
 
```
Hello, world!
Version: 1.0.0
Hostname: web-6785d44d5-gf85z

```
## setup ingree for registry

``` 
podman pull gcr.io/google-samples/hello-app:1.0
podman -t gcr.io/google-samples/hello-app:1.0 registry.192.168.23.31.nip.io/hello-app:1.0
podman push registry.192.168.23.31.nip.io/hello-app:1.0

```