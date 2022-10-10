DEV CLUSTER PROVISION MANUAL
 
AGENDA:
1. Terraform Code Structure
2. IAM Modules
3. Subnet Modules
4. EKS Control Plane Modules
5. EKS WorkerNode Modules
6. ConfigMap Update
7. Resource Provisioning Duration
 
![image](https://user-images.githubusercontent.com/86724973/194859245-67c0f006-fc1e-4952-99bd-583c4deaa6e4.png)

How are Terraform Projects organized?









Environment




















Modules
 


We only use to modify environment main.tf as per project requirement, Below I have referred VPC Subnet Creation main.tf
 


Update the Region name where resources must be created.






Update S3 Bucket Name, State file name and region in terraform block to store the tfstate file in S3 backend




The source argument in a module block tells Terraform where to find the source code
 



Order to Run Terraform Manifests









3





4 1 2
 



IAM Roles Module


Why do Kubernetes Workloads need to access AWS Services ?




We can create AWS Application, Network Load Balancer with all
the settings from our EKS Cluster



Create IAM Role with STS Assume Role Policy, Create IAM Group Policy and IAM Group Note:-For single point EKS Cluster access User management
 


Create AmazonEKSClusterPolicy and AmazonEKSServicePolicy
Role






Create AmazonEKSWorkerNodePolicy AmazonEKS_CNI_Policy and
AmazonEC2ContainerRegistryReadOnl y Role


Create AmazonEBSCSIDriverPolicy Role for this we can create / resize / delete / retain AWS EBS Volumes from Kubernetes Resources in EKS Cluster
 



VPC Module







This Module create Private and Public Subnets in Default VPC, Subnet Count and Newbits input values need to provide in main.tf as per our requirement.
 


EKS Cluster and Worker Node Module



Cluster will be provisioned in public subnets and worker nodes will be create in private subnets as per available subnet counts






Install foundation layer using HELM with specified value file





helm install aws-ebs-csi-driver aws-ebs-csi-driver/aws-ebs-csi-driver -n kube-system -f .\aws-ebs-csi-driver-values.yaml helm install metrics-server metrics-server/metrics-server -f metrics-server-values.yaml -n kube-system
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -f .\aws-loadbalancer-controller-values.yaml n kube-system
 


Config Map Update


























**Update ${env}_EKSWorkerRole and ${env} and ${env}_k8s-devops-assumerole in aws-auth configmap


Use case Multiple EKS Admin Users and Read Only Users, EKS worker nodes to connect to Amazon EKS Clusters
 


ClusterRoleBinding































Subject Name in ClusterRoleBinding should match the groups value in aws-auth ConfigMap
 












Use case Multiple	AWS IAM EKS Admin Users
and Read Only Users, EKS worker nodes to connect to
Amazon EKS Clusters	Users






IAM Group: ${env}_k8s-devops-assumerole




aws eks update-kubeconfig --name dev-cluster --region ap-south-1 --role-arn arn:aws:iam::341118756977:role/DEV_k8s-devops-assumerole
 


Provisioning Duration



Approximate duration to take provision each recourse using terraform
 
































DEV CLUSTER PROVISION MANUAL
 
AGENDA:






1. Terraform Code Structure


2. IAM Modules


3. Subnet Modules


4. EKS Control Plane Modules


5. EKS WorkerNode Modules


6. ConfigMap Update


7. Resource Provisioning Duration
 

How are Terraform Projects organized?









Environment




















Modules
 


We only use to modify environment main.tf as per project requirement, Below I have referred VPC Subnet Creation main.tf
 


Update the Region name where resources must be created.






Update S3 Bucket Name, State file name and region in terraform block to store the tfstate file in S3 backend




The source argument in a module block tells Terraform where to find the source code
 



Order to Run Terraform Manifests









3





4 1 2
 



IAM Roles Module


Why do Kubernetes Workloads need to access AWS Services ?




We can create AWS Application, Network Load Balancer with all
the settings from our EKS Cluster



Create IAM Role with STS Assume Role Policy, Create IAM Group Policy and IAM Group Note:-For single point EKS Cluster access User management
 


Create AmazonEKSClusterPolicy and AmazonEKSServicePolicy
Role






Create AmazonEKSWorkerNodePolicy AmazonEKS_CNI_Policy and
AmazonEC2ContainerRegistryReadOnl y Role


Create AmazonEBSCSIDriverPolicy Role for this we can create / resize / delete / retain AWS EBS Volumes from Kubernetes Resources in EKS Cluster
 



VPC Module







This Module create Private and Public Subnets in Default VPC, Subnet Count and Newbits input values need to provide in main.tf as per our requirement.
 


EKS Cluster and Worker Node Module



Cluster will be provisioned in public subnets and worker nodes will be create in private subnets as per available subnet counts






Install foundation layer using HELM with specified value file





helm install aws-ebs-csi-driver aws-ebs-csi-driver/aws-ebs-csi-driver -n kube-system -f .\aws-ebs-csi-driver-values.yaml helm install metrics-server metrics-server/metrics-server -f metrics-server-values.yaml -n kube-system
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -f .\aws-loadbalancer-controller-values.yaml n kube-system
 


Config Map Update


























**Update ${env}_EKSWorkerRole and ${env} and ${env}_k8s-devops-assumerole in aws-auth configmap


Use case Multiple EKS Admin Users and Read Only Users, EKS worker nodes to connect to Amazon EKS Clusters
 


ClusterRoleBinding































Subject Name in ClusterRoleBinding should match the groups value in aws-auth ConfigMap
 












Use case Multiple	AWS IAM EKS Admin Users
and Read Only Users, EKS worker nodes to connect to
Amazon EKS Clusters	Users






IAM Group: ${env}_k8s-devops-assumerole




aws eks update-kubeconfig --name dev-cluster --region ap-south-1 --role-arn arn:aws:iam::341118756977:role/DEV_k8s-devops-assumerole
 


Provisioning Duration



Approximate duration to take provision each recourse using terraform
 































ThThank You ou












ThThank You ou
