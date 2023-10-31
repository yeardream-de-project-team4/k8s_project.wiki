1. 설치

helm
```
helm repo add argo https://argoproj.github.io/argo-helm
```

repo 확인

```
 helm search repo argo
```

경로 설정 후 설치
```
helm pull argo/argo-cd

```
압축해제 

```
tar -xzvf 파일명.tgz

mv argo-cd argo-cd-5.45.0
```

네임 스페이스 설정

```
kubectl create namespace myargocd
```

설치

```
helm install --namespace myargocd --generate-name argo/argo-cd -f my-values.yaml

```
LoadBalancer 변경

```
kubectl patch svc argo-cd-1698655970-argocd-server -n myargocd -p '{"spec": {"type": "LoadBalancer"}}'
```


초기 비밀번호 확인

```
kubectl get secret -n argocd argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d


Ym2MoLdFRa5G0xmW
```

비밀번호 변경

```
kubectl exec -it -n myargocd deployment/argo-cd-1698655970-argocd-server -- /bin/bash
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
보안그룹 30251 포트 ( 내 IP ) 개방

여기서 포트는 k ns myargocd 에서, k get all 후, 로드밸런서의 포트번호를 확인

```


ArgoCD 대시보드 확인

```

http://awsIP:30755

Id admin
password 팀장님이름

```

***


github - repo 연동 

![argocd-setting](https://github.com/yeardream-de-project-team4/k8s_project/assets/113021892/8c715cd7-87bf-4e6d-9473-074234cf5437)

 



