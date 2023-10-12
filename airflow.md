## airflow setup

```
# pv 추가 (nfs 서버 ip 확인)
kubectl apply -f pv-airflow-dags.yaml
kubectl apply -f pv-airflow-logs.yaml

# install
kubectl create namespace airflow
helm install --generate-name --namespace airflow ./ -f values.yaml

```