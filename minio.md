## installation

쿠버네티스 외부에 설치

```
wget https://dl.min.io/server/minio/release/linux-amd64/minio
chmod +x minio
```

## deploy

데이터를 저장할 디렉토리 지정 및 접속에 필요한 id, password 지정하고 백그라운드로 minio 실행
```
mkdir ~/data
nohup env MINIO_ROOT_USER=admin MINIO_ROOT_PASSWORD=password ./minio server ~/data --console-address ":9001" &
```