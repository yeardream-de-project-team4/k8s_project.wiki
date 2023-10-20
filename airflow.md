## postgres for metadata database setup

```
sudo -i -u postgres

psql

postgres=> CREATE DATABASE airflow;
CREATE DATABASE
postgres=> \list
postgres=> CREATE USER airflow WITH PASSWORD 'airflow';
postgres=> GRANT ALL PRIVILEGES ON DATABASE airflow TO airflow;
postgres=> \c airflow;
postgres=> GRANT ALL ON SCHEMA public TO airflow;

```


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