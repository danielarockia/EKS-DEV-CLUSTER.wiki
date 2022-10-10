
![image](https://user-images.githubusercontent.com/86724973/194867491-cd058274-4da4-4c3e-adb8-8810984d0284.png)

 
**AGENDA:**
1. Terraform Code Structure
2. IAM Modules
3. Subnet Modules
4. EKS Control Plane Modules
5. EKS WorkerNode Modules
6. ConfigMap Update
7. Resource Provisioning Duration

 
**How are Terraform Projects organized?**

![image](https://user-images.githubusercontent.com/86724973/194859431-7f478a1f-192a-4ddc-b928-51680f35a0ac.png)


We only use it to modify environment main.tf as per project requirement, Below I have referred to VPC Subnet Creation main.tf
![image](https://user-images.githubusercontent.com/86724973/194859815-29511b38-4749-4dff-ae53-554f43dccc37.png)

![image](https://user-images.githubusercontent.com/86724973/194864617-0832fccb-7c9b-4266-b3e1-1fb3378dfde2.png)

**Order to Run Terraform Manifests**

![image](https://user-images.githubusercontent.com/86724973/194862644-d4404a04-d1a9-4c12-898c-ce0b11a562ec.png)

**IAM Roles Module**

**Why do Kubernetes Workloads need to access AWS Services?**
![image](https://user-images.githubusercontent.com/86724973/194862793-a31d96bb-10b3-402b-ac2a-ec4d44deaf0c.png)




![image](https://user-images.githubusercontent.com/86724973/194862960-52879b4a-8dea-4481-8fa2-1b13351c213e.png)

 

**VPC Module**

![image](https://user-images.githubusercontent.com/86724973/194863313-da55bad1-efcf-499c-937d-2f2ea92439a5.png)


 


**EKS Cluster and Worker Node Module**
![image](https://user-images.githubusercontent.com/86724973/194864930-19acb007-4d26-4b17-90d2-81e964ba8684.png)





helm install aws-ebs-csi-driver aws-ebs-csi-driver/aws-ebs-csi-driver -n kube-system -f .\aws-ebs-csi-driver-values.yaml 

helm install metrics-server metrics-server/metrics-server -f metrics-server-values.yaml -n kube-system

helm install aws-load-balancer-controller eks/aws-load-balancer-controller -f .\aws-loadbalancer-controller-values.yaml n kube-system
 



**Config Map Update**


![image](https://user-images.githubusercontent.com/86724973/194863704-b941115d-7f12-4ec3-9d6b-a81acd84f097.png)














*Update ${env}_EKSWorkerRole and ${env} and ${env}_k8s-devops-assumerole in aws-auth configmap*


Use case Multiple EKS Admin Users and Read Only Users, EKS worker nodes to connect to Amazon EKS Clusters
 


**ClusterRoleBinding**


![image](https://user-images.githubusercontent.com/86724973/194863871-911ba627-79fe-4261-aa39-306b24a5bc45.png)
























Subject Name in ClusterRoleBinding should match the group's value in aws-auth ConfigMap






![image](https://user-images.githubusercontent.com/86724973/194865248-c4f29f62-1899-4b9d-98b9-9ecd3705a2b4.png)

 























**How to Connect Cluster using Assumerole**


aws eks update-kubeconfig --name dev-cluster --region ap-south-1 --role-arn arn:aws:iam::341118756977:role/DEV_k8s-devops-assumerole
 


**Provisioning Duration**

Approximate duration to take provision each recourse using terraform
 
![image](https://user-images.githubusercontent.com/86724973/194864282-75a1e567-7fd3-44ec-9dca-7380ce532cf3.png)
































