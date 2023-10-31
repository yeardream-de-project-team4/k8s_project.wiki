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

 
## CI 를 위한 Github ACtion 사용

1. 특정 브랜치 만들기 : featrue/argocd

( 해당 브랜치에 push 가 될 경우, 자동으로 CI 가 되는 원리 )

2. 브랜치에 .github/workflow/ci.yml 파일 생성

```
name: CI

on:
  push:
    branches:
      - feature/argocd

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v2

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1

    - name: Login to DockerHub
      uses: docker/login-action@v1
      with:
        username: ${{ secrets.DOCKERHUB_USERNAME }}
        password: ${{ secrets.DOCKERHUB_PASSWORD }}

    - name: Build and push
      uses: docker/build-push-action@v2
      with:
        context: spark
        push: true
        tags: team02k8s/app:latest

보안을 위해 id password는 깃허브 secret 설정 


```


![secret](https://github.com/yeardream-de-project-team4/k8s_project/assets/113021892/aa979525-c48d-4e1e-8d63-57f53a3986b3)


3. argocd 브랜치에 코드 작업 수정 후 Push 시 ( DS의 성능 개선 및 파이썬 스크립트 수정 등 )
자동으로 docker img 가 재빌드.
-> 이를 ArgoCD 에서 감지하여, yaml 파일 재배포 작업을 통해 CD도 구현



4. argoCD app 생성 

![argocd-createapp1](https://github.com/yeardream-de-project-team4/k8s_project/assets/113021892/ac5a08c0-e2f9-4386-afad-5edd9330ca2f)

![argocd-createapp2](https://github.com/yeardream-de-project-team4/k8s_project/assets/113021892/b55b2feb-15ce-419b-9181-f6b6aa054f0a)

5. 동기화 후 UI 확인
![argocd-appUI](https://github.com/yeardream-de-project-team4/k8s_project/assets/113021892/b4b4a68b-1893-45ca-a066-03ea3ca45870)

