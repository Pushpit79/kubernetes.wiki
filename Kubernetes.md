Welcome to the kubernetes wiki!

# Prerequisites :-->

* kubectl – A command line tool for working with Kubernetes clusters.
* eksctl – A command line tool for working with EKS clusters that automates many individual tasks.
* AWS CLI – A command line tool for working with AWS services, including Amazon EKS.

-------------------------------------------------------------------------------------------------------------

* Use "--Profile" tag to deploy in the specicfi AWS environment

-------------------------------------------------------------------------------------------------------------
-------------------------------------------------------------------------------------------------------------

# Step 1 :-->

* Create Kubernetes Cluster using fargate nodes :

**eksctl create cluster --name demo-po1 --region eu-west-1 --fargate**


* To access the Kubernetes cluster on your local machine and manage it using kubectl commands, run the following command in the AWS CLI:

**aws eks update-kubeconfig --name demo-po1 --region eu-west-1 --profile dev**


 * To verify the Kubernetes cluster connected to your AWS CLI:

**kubectl config current-context**

* Switch from one kubernetes cluster to another:

**kubectl config use-context context-name**

------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------

# Step 2 :--> 
* Create Fargate Profile :--->  By default we can only deploy the pods in the default and kube-system namespaces. if you want to deploy the pod
in any other namespace. you need to create a fargate profile first.

* Command :-->
> eksctl create fargateprofile \
    --cluster demo-po1 \
    --region us-east-1 \
    --name alb-sample-app \
    --namespace game-2048

* Deploy the deployment, Service and Ingress :--->

The Kubernetes manifest file is available at:-->  [https://github.com/Pushpit79/kubernetes/blob/main/app.yaml](https://github.com/Pushpit79/kubernetes/blob/main/app.yaml)  

**kubectl apply -f app.yaml**


* Check the PODS :-->

**kubectl get pods -n game-2048**

* check the service :-->

**kubectl get svc -n game-2048**

* check the ingress resource :-->

**kubectl get ingress -n game-2048**

* Ingress resource has been created. Our goal is to access the application to outside world. For that we need to create a ingress controller that will connect to above ingress resource.

**Ingress-resource------> Ingress Controller (In our case Ingress Controller in Application load balancer)**
-------------------------------------------------------------------------------------------------------------------------------
-------------------------------------------------------------------------------------------------------------------------------
# Step 3 :-->
* The prerequisite before connecting the Ingress resource to the Application Load Balancer is an IAM OIDC provider.

* IAM OIDC provider is used so that kubernetes POD can talk to ALB.


* Command to configure IAM OID Provider :-->

**export cluster_name=demo-po1**

**oidc_id=$(aws eks describe-cluster --name $cluster_name --query "cluster.identity.oidc.issuer" --output text | cut -d '/' -f 5)**


* Check if there is an IAM OIDC provider configured already :-->

**aws iam list-open-id-connect-providers | grep $oidc_id | cut -d "/" -f4\n**

* if not, run the following command :-->

**eksctl utils associate-iam-oidc-provider --cluster $cluster_name --approve**

-----------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------

**Without the OIDC provider ALB won't work.**

# Step 4 :-->

* Setup Application Load Balancer :-->

* Download IAM Policy :-->

**curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/install/iam_policy.json**

* Create IAM Policy :-->

> aws iam create-policy \
>     --policy-name AWSLoadBalancerControllerIAMPolicy \
>     --policy-document file://iam_policy.json


* Create IAM Role :-->

> eksctl create iamserviceaccount \
>   --cluster=<your-cluster-name> \
>   --namespace=kube-system \
>   --name=aws-load-balancer-controller \
>   --role-name AmazonEKSLoadBalancerControllerRole \
>   --attach-policy-arn=arn:aws:iam::<your-aws-account-id>:policy/AWSLoadBalancerControllerIAMPolicy \
>   --approve



------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------
# Step 5 :-->

* Deploy ALB COntroller :-->

* Add Helm Repo :-->

**helm repo add eks https://aws.github.io/eks-charts**

* Update the Repo  :-->

**helm repo update eks**

* Install the application load balancer:-->


> helm install aws-load-balancer-controller eks/aws-load-balancer-controller \            
>   -n kube-system \
>   --set clusterName=<your-cluster-name> \
>   --set serviceAccount.create=false \
>   --set serviceAccount.name=aws-load-balancer-controller \
>   --set region=<region> \
>   --set vpcId=<your-vpc-id>

* Verify that the deployments are running :-->

**kubectl get deployment -n kube-system aws-load-balancer-controller**


---------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------
**If above steps ran succesfully. The Application is now accessible through the ALB.**

