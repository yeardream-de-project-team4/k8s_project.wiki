## NFS Server for K8S PV Backend Storage

```
# 호스트이름 설정
sudo hostnamectl set-hostname [nfs 노드 이름]

# root 계정으로 pv 백엔드 스토리지로 사용될 디렉토리 생성
sudo -i
mkdir -p /tmp/k8spv
exit

# nfs server 설치
sudo apt install nfs-common
sudo apt install nfs-kernel-server

# 가장하단에 공유할 디렉토리 추가 ex) /tmp/k8spv *(rw,no_root_squash)
sudo vim /etc/exports

# 재시작
sudo systemctl restart nfs-server

# active(exit) 확인
systemctl status nfs-server.service
# 아래 두 개가 SUCCESS 뜨면 OK
# Process: 14959 ExecStartPre=/usr/sbin/exportfs -r (code=exited, status=0/SUCCESS)
# Process: 14960 ExecStart=/usr/sbin/rpc.nfsd (code=exited, status=0/SUCCESS)

```

## Minio for S3 alternative

### installation

쿠버네티스 외부에 설치

```
wget https://dl.min.io/server/minio/release/linux-amd64/minio
chmod +x minio
```

### deploy

데이터를 저장할 디렉토리 지정 및 접속에 필요한 id, password 지정하고 백그라운드로 minio 실행
```
mkdir ~/data
nohup env MINIO_ROOT_USER=admin MINIO_ROOT_PASSWORD=password ./minio server ~/data --console-address ":9001" &
```

## Postgres for RDBMS

### installation

참조: https://www.postgresql.org/download/linux/ubuntu/
```
sudo sh -c 'echo "deb https://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get -y install postgresql
```

### config
```
cd /etc/postgresql/16/main

# 60번째 줄 listen_addresses='0.0.0.0'
sudo vim postgresql.conf

# IPv4 local connections: 아래에 추가
# host all all 0.0.0.0/0 scram-sha-256 
sudo vim pg_hba.conf

# 재시작 및 상태확인
sudo systemctl restart postgresql
sudo systemctl status postgresql

# 5432포트가 외부에 열려있는지 확인
netstat -nap | grep 5432
# tcp 0 0 0.0.0.0:5432 0.0.0.0:* LISTEN - 출력되어야함
```
