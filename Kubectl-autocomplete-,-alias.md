**k8s tip** 

### k8s에서는 번거로운 긴 명령어를 alias로 설정하여 사용할 수 있다. 또한 tab 키를 활성화하여 자동완성이 가능하다.


## 설치

1. sudo apt -y install bash-completion
 설치( echo $SHELL로 쉘스크립트 타입 확인 후 진행 )
2. type _init_completion 

## autocomplete 적용  
3. echo 'source <(kubectl completion bash)' >>~/.bashrc

## alias 설정
4. echo 'alias k=kubectl' >>~/.bashrc
 -> k 입력 시, 자주 사용되는 kubectl 적용 ( k = kubectl )
5. echo 'complete -F __start__kubectl k' >>~/.bashrc
6. source ~/.bashrc


7. Test
-> kubectl get dep 까지 입력 후, tab 키를 누르면 deployments.apps가 완성된다.
-> kubectl api- tab
-> k get nodes 입력 시, kubectl get nodes 기능을 수행한다.

8. 추가적으로 k8s의 자주 사용되는 긴 명령어들
example) kubectl get pods -o wide  
을 echo 'alias kgp='kubectl get pods -o wide' 와 같이 지정할 수 있다.


