## install


```
helm repo add spark-operator https://googlecloudplatform.github.io/spark-on-k8s-operator

helm install my-release spark-operator/spark-operator \
--namespace spark-operator \
--set webhook.enable=true \
--set image.repository=openlake/spark-operator \
--set image.tag=3.3.1 \
--create-namespace
```

## Create Secret

```
<Your-MinIO-AccessKey>: minio 접속 아이디(admin)
<Your-MinIO-SecretKey>: minio 접속 비밀번호(password)
<Your-MinIO-Endpoint>: minio를 배포한 ec2 [private ip]:[port]
kubectl create secret generic minio-secret \
--from-literal=AWS_ACCESS_KEY_ID=<Your-MinIO-AccessKey> \
--from-literal=AWS_SECRET_ACCESS_KEY=<Your-MinIO-SecretKey> \
--from-literal=ENDPOINT=<Your-MinIO-Endpoint> \
--from-literal=AWS_REGION=us-east-1 \
--namespace spark-operator
```


## submit job


```

```