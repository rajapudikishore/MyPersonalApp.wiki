Welcome to Kubernetes Migration!

### 1. Docker Build

docker build -f Dockerfile -t tmp/dockerapp .

## 2. create docker default registry

docker run -d -p 5000:5000 --restart=always --name registry registry:2

local registry URL: http://localhost:5000/v2/_catalog

## 3. Docket push to local registry

docker tag 19428a11aed5 localhost:5000/tmp/dockerapp:latest

docker push localhost:5000/tmp/dockerapp:latest

## 4. Kubernetes deploy

kubectl run billingsvc --image=localhost:5000/tmp/billingsvc:latest --port=8070

kubectl get deployments

kubectl get pods

## 5. load balance and expose kubernetes URL
kubectl expose deployment billingsvc --type=LoadBalancer --port=8070 --target-port=8070

## 6. Install Kubernetes dashboard

C:\Users\rajapki>kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/master/src/deploy/alternative/kubernetes-dashboard.yaml

## 7. Install Kubernetes graphs

kubectl create -f https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/influxdb/influxdb.yaml

kubectl create -f https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/influxdb/heapster.yaml

kubectl create -f https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/influxdb/grafana.yaml

## 8. start dashboard

$ kubectl proxy

Starting to serve on 127.0.0.1:8001

## 9. Kubernetes dashboard URL

http://localhost:8001/api/v1/namespaces/kube-system/services/http:kubernetes-dashboard:/proxy/

## 10. useful commands

remove image: docker rmi --force 7866bfbf6eb0

remove container: docker rm --force fcc743375b7b

docker images list: docker images

docker containers list: docker container ls

docker run: docker run -p 8080:8080 dockerapp

docker login: docker login --username=rajapudikishore 

docker version: docker -v

doskey /History







