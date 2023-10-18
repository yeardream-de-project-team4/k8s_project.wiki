# 구조
flask 서버(설명 추가 예정)
  
nginx > nginx-ingress controller > ingress > service

# 설치
kubectl create namespace flask

(설명 추가 예정)
```  
vim flask-deploy.yaml
vim flask-server.yaml
vim flask-ingress.yaml
```
  
(설명 추가 예정)
  
```
kubectl apply -f flask-deploy.yaml -n flask
kubectl apply -f flask-server.yaml -n flask
kubectl apply -f flask-ingress.yaml -n flask
```

```
# [EXTERNAL-IP 주소] 확인
kubectl get all -n nginx-ingress
```

# EC2 nginx 설정 변경
```
# active 상태 확인
sudo systemctl status nginx

# defalut 파일 확인
sudo -i
cd /etc/nginx/sites-enabled

# 51번째 라인 try files $uri $uri/ =404 주석처리
#location / {} 가로 안에(51번째 라인 주석 아래) proxy_pass http://[EXTERNAL-IP주소:80]; 입력 후 저장  
sudo vim default

# test 확인  
nginx -t

# 아래 두 개가 SUCCESS 뜨면 OK
# nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful

# 재시작 및 상태 확인
systemctl restart nginx
systemctl status nginx

# 종료
exit
```
  
AWS 인스턴스 퍼블릭IP 주소 확인
  
퍼블릭IP주소/flasktest01 입력을 통해 'Hellow, world' 확인

