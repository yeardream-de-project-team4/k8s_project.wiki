## build custom airflow image

Dockerfile 이 있는 폴더로 들어간 후에 실행
m1 에서 작업할 경우 arm 아키텍쳐 기반으로 빌드가 되는데, ec2는 amd 아키텍쳐이므로 다중 아키텍쳐로 배포해야함
레포지터리, 태그 적절히 수정

```
docker buildx create --name mybuilder --use

docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t dbin67/airflow-k8s:0.2 \
  --push .
```

## postgres for metadata database setup

```
sudo -i -u postgres

psql

CREATE DATABASE airflow;
CREATE USER airflow WITH PASSWORD 'airflow';
GRANT ALL PRIVILEGES ON DATABASE airflow TO airflow;
\c airflow;
GRANT ALL ON SCHEMA public TO airflow;

```


## airflow setup

```
# Makefile 로 설치
make

# uninstall
make clean
----------------------------------------------------------------
# Manual Install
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