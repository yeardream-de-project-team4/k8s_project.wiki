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

# 가장하단에 추가 /tmp/k8spv [nfs 노드 private ip](rw,no_root_squash)
sudo vim /etc/exports

# 재시작
sudo systemctl restart nfs-server

# active(exit) 확인
systemctl status nfs-server.service
# 아래 두 개가 SUCCESS 뜨면 OK
# Process: 14959 ExecStartPre=/usr/sbin/exportfs -r (code=exited, status=0/SUCCESS)
# Process: 14960 ExecStart=/usr/sbin/rpc.nfsd (code=exited, status=0/SUCCESS)

```