### nginx-ingress-controller

```
# install
kubectl create namespace nginx-ingress
helm install --namespace nginx-ingress --generate-name ingress-nginx/ingress-nginx -f values.yaml

```


### metalLB

```
# setting
kubectl get configmap kube-proxy -n kube-system -o yaml | sed -e "s/strictARP: false/strictARP: true/" | kubectl apply -f - -n kube-system

# strictARP: true 면 OK
kubectl get configmap kube-proxy -n kubesystem -o yaml | grep strictARP

# install
kubectl create namespace metallb
helm install --namespace metallb --generate-name metallb/metallb -f values.yaml

kubectl delete validatingwebhookconfigurations metallb-webhook-configuration

# IPAdressPoll spec.addresses 에 현재 vpc 에서 비어있는 private ip 범위 적절히 설정 (충돌 날 수 있음)
kubectl apply -f config.yaml

```