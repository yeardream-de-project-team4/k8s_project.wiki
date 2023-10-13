## Spark install
````
kubectl create namespace spark
helm install --namespace spark --generate-name bitnami/spark -f values.yaml
````