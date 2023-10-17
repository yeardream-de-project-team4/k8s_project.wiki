## postgres for metadata database setup

https://velog.io/@bellship24/EKS-%EC%9C%84%EC%97%90-Airflow-v2.5.3-Helm-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0#airflow%EB%A5%BC-%EC%9C%84%ED%95%9C-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EC%9E%91%EC%97%85


## airflow setup

```
# repo 추가
helm repo add apache-airflow https://airflow.apache.org

# pv 추가 (nfs 서버 ip 확인)
kubectl apply -f pv-airflow-dags.yaml

# [values.yaml 파일 수정]
# 첫 실행시는 아래를 true(기본값이 true), 그 이후에는 false
# migrateDatabaseJob:
#   enabled: true
#
# data: 아래에 외부 postgres db 설정
helm upgrade --install airflow apache-airflow/airflow --namespace airflow --create-namespace -f values.yaml

# uninstall
helm uninstall airflow -n airflow
kubectl delete pv pv-airflow-dags.yaml
```