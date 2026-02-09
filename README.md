
## playying with K8S pods deployments and conatiners 

first i have installed kubectl and i is just a command line as in docker cli 

then minikube has been installed too and it it a command line tool that is going to create a kubernetes cluster 

so after installation of minikube just used the command 
minikube start and it going to create a cluster (a group of nodes)

then created a pod.yml file with a simple specefications to run a contianer inside the pod 

kubectl apply -f pod.yml 

this is going to create the pod 

commands i used in this practice :

kubectl get nodes 

kubectl get pods 
kubectl get pods -o wide 
kubectl delete pod < name of the pod >
kubectl get all - A
kubectl describe pod < name of the pod >

then 
minikube ssh to interact with the k8s cluster 

minikube ssh 
curl + pod ip it is going to runn our app which is inside the container and the container is inide the pod 


secondly :

the creation of the deploymentyml file , also it is going to create a pod but with some additional smart steps 

using repilcaset to apply the concept of the autohelaing whenever a pod has been deleted the replicaset is going to 
create a new pod 

kubectl apply  -f deployment.yml


