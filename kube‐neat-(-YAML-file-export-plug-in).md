## 목적

k8s 에서 주로 사용되는 YAML 파일을, VScode 등, 조금 더 편한 환경에서 편집할 수 있도록 해주는 plug in.

## 설치

k krew install neat

## 사용 명령어

k get pod busybox -o yaml|k neat

## 파드 배포
 pod의 yaml을 따로 저장
k get pod busybox -o yaml|k neat > busybox-pod.yml

vi busybox-pod.yml 후,
name 밑에
    command:
    - "/bin/sh"
    - "-c"
    - "sleep inf"
추가

k delete pod busybox 로 pod 삭제 후,
k apply -f busybox-pod.yml.

k get pod -o wide로 status 확인

