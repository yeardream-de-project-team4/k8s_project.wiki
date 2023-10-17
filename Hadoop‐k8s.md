# 참고 자료
hadoop helm chart 
https://artifacthub.io/packages/helm/apache-hadoop-helm/hadoop

kerberos 공식 문서
https://en.wikipedia.org/wiki/Kerberos_(protocol)

## helm 사용


1. 차트 작성
```
helm repo add apache-hadoop-helm https://pfisterer.github.io/apache-hadoop-helm/


helm repo update

helm search repo hadoop

helm pull pf-hadoop/hadoop

tar xvfz hadoop-1.2.0.tgz

rm hadoop my-hadoop

cp values.yaml my-values.yaml

helm install --namespace hadoop --generate-name pfisterer-hadoop/hadoop -f my-values.yaml

helm ls --namespace hadoop


k get all --namespace hadoop



```

```
NAME: my-hadoop
LAST DEPLOYED: Tue Oct 17 03:40:58 2023
NAMESPACE: hadoop
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
1. You can check the status of HDFS by running this command:
   kubectl exec -n hadoop -it my-hadoop-hadoop-hdfs-nn-0 -- /opt/hadoop/bin/hdfs dfsadmin -report

2. You can list the yarn nodes by running this command:
   kubectl exec -n hadoop -it my-hadoop-hadoop-yarn-rm-0 -- /opt/hadoop/bin/yarn node -list

3. Create a port-forward to the yarn resource manager UI:
   kubectl port-forward -n hadoop my-hadoop-hadoop-yarn-rm-0 8088:8088

   Then open the ui in your browser:

   open http://localhost:8088

4. You can run included hadoop tests like this:
   kubectl exec -n hadoop -it my-hadoop-hadoop-yarn-nm-0 -- /opt/hadoop/bin/hadoop jar /opt/hadoop/share/hadoop/mapreduce/hadoop-mapreduce-client-jobclient-3.3.2-tests.jar TestDFSIO -write -nrFiles 5 -fileSize 128MB -resFile /tmp/TestDFSIOwrite.txt

5. You can list the mapreduce jobs like this:
   kubectl exec -n hadoop -it my-hadoop-hadoop-yarn-rm-0 -- /opt/hadoop/bin/mapred job -list

6. This chart can also be used with the zeppelin chart
    helm install --namespace hadoop --set hadoop.useConfigMap=true,hadoop.configMapName=my-hadoop-hadoop stable/zeppelin

7. You can scale the number of yarn nodes like this:
   helm upgrade my-hadoop --set yarn.nodeManager.replicas=4 stable/hadoop

   Make sure to update the values.yaml if you want to make this permanent.
```

2. HDFS 상태 확인
```
kubectl exec -n hadoop -it my-hadoop-hadoop-hdfs-nn-0 -- /opt/hadoop/bin/hdfs dfsadmin -report


```

실행 결과 
```
2023-10-17 03:42:36,139 WARN fs.FileSystem: Failed to initialize fileystem hdfs://my-hadoop-hadoop-hdfs-nn:9000/: java.lang.IllegalArgumentException: java.net.UnknownHostException: my-hadoop-hadoop-hdfs-nn
report: java.net.UnknownHostException: my-hadoop-hadoop-hdfs-nn
Usage: hdfs dfsadmin [-report] [-live] [-dead] [-decommissioning] [-enteringmaintenance] [-inmaintenance]
command terminated with exit code 255
```
 파일 시스템 초기화 실패

3. 디버깅

```
helm get manifest my-hadoop

k describe pod
```
 위 명령어로 my-hadoop helm chart의 manifest 와 띄워져있는 pod 정보 확인, pod 4개는 running중인 걸 확인.

4.hadoop Test

```
kubectl exec -n hadoop -it my-hadoop-hadoop-yarn-nm-0 -- /opt/hadoop/bin/hadoop jar /opt/hadoop/share/hadoop/mapreduce/hadoop-mapreduce-client-jobclient-3.3.2-tests.jar TestDFSIO -write -nrFiles 5 -fileSize 128MB -resFile /tmp/TestDFSIOwrite.txt
```

map-reduce test
```
   kubectl exec -n hadoop -it my-hadoop-hadoop-yarn-rm-0 -- /opt/hadoop/bin/mapred job -list
```

```
NAME                         READY   STATUS    RESTARTS   AGE
my-hadoop-hadoop-hdfs-dn-0   1/1     Running   0          39m
my-hadoop-hadoop-hdfs-nn-0   1/1     Running   0          39m
my-hadoop-hadoop-yarn-nm-0   1/1     Running   0          39m
my-hadoop-hadoop-yarn-rm-0   1/1     Running   0          39m
```


** hadoop 네트워크 솔루션 **
```
Nodeport , Metallb 

프로젝트는 서비스가 단순하고, 사용량이 적어 Nodeport를 사용하여도 큰 문제가 없겠지만,
실무에서 Metallb 가 더 보편적으로 사용될 것 같아서 Metallb 를 통한 로드밸런서 네트워크 솔루션 사용 

-- metallb 설치 후 과정 --
kubectl edit service hadoop-1697517780-hadoop-yarn-ui --namespace hadoop 

에디터가 열리면,spec.type: cluster-ip 값을 LoadBalancer로 변경

 k get services --namespace hadoop

위 명령어 실행 시
NAME                               TYPE           CLUSTER-IP     EXTERNAL-IP    PORT(S)                      AGE
...
hadoop-1697517780-hadoop-yarn-ui   LoadBalancer   10.97.15.203   172.31.13.37   8088:32100/TCP               61m

pod에서 <none> 이던 EXTERNAL-IP 가 자동으로 할당된 걸 볼 수 있다.

근데 현재 metallb 로 접근 시, 접근이 안되는 현상 때문에
임시로 Nodeport를 열어서
http://3.34.138.81:32100/cluster ( Ip는 유동IP라 바뀜 ) 접속 시 하둡 접근이 된다.

```


