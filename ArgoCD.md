1. 설치

namespace 생성
```
kubectl create namespace argocd
```

공식 홈페이지 argocd.yaml 파일로 설치

```
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

설치 확인
```
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

초기 비밀번호 확인

```
kubectl get secret -n argocd argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d


6LT5Ieh4QOl0vcGt
```

비밀번호 변경

```
kubectl exec -it -n argocd deployment/argocd-server -- /bin/bash
argocd login localhost:8080
username:admin
( password: 초기값으로 로그인 )

argocd account update-password

현재 비밀번호 입력
새로운 비밀번호 : 팀장님 이름
비밀번호 확인 : 팀장님 이름

password updated
```

Nodeport 개방

```
보안그룹 30755 포트 ( 내 IP ) 개방

로드밸런서로 타입 변경
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'

```


ArgoCD 대시보드 확인

```

http://awsIP:30755

Id admin
password 팀장님이름

```

