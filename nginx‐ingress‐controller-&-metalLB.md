## nginx-ingress-controller

```
# install
kubectl create namespace nginx-ingress
helm install --generate-name --namespace nginx-ingress ./ -f values.yaml

```


## metalLB

```
# setting
kubectl get configmap kube-proxy -n kube-system -o yaml | sed -e "s/strictARP: false/strictARP: true/" | kubectl apply -f - -n kube-system

# strictARP: true 면 OK
kubectl get configmap kube-proxy -n kube-system -o yaml | grep strictARP

# install
kubectl create namespace metallb
helm install  --generate-name --namespace metallb ./ -f values.yaml

kubectl delete validatingwebhookconfigurations metallb-webhook-configuration

# config.yaml 에서 IPAdressPoll spec.addresses 에 현재 vpc 에서 비어있는 private ip 범위 적절히 설정 (충돌 날 수 있음)
kubectl apply -f config.yaml

```

## Local Nginx to nginx-ingress-controller

```
sudo apt update
sudo apt install nginx
sudo systemctl status nginx

```