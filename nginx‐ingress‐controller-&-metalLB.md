### nginx-ingress-controller

```
# install
kubectl create namespace nginx-ingress
helm install --namespace nginx-ingress --generate-name ingress-nginx/ingress-nginx -f values.yaml

# uninstall
kubectl delete namespace nginx-ingress
kubectl delete ingressclass nginx
```


### metalLB

```
kubectl create namespace metallb

```