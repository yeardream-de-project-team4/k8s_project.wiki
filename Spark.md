## Spark install
````
helm pull bitnami/spark
tar xvfz spark-8.0.1.tgz
kubectl create namespace spark
helm install --namespace spark --generate-name bitnami/spark -f values.yaml
````