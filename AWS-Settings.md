## 모든 노드 공통
```
# 브릿지 네트워크
sudo modprobe br_netfilter
sudo sysctl net.bridge.bridge-nf-call-iptables=1

sudo sysctl net.ipv4.ip_forward=1

sudo vim /etc/sysctl.conf
# 아래 두 줄 추가
# net.bridge.bridge-nf-call-iptables = 1
# net.ipv4.ip_forward = 1


```

## 마스터 노드

## 워커 노드