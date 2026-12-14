$ aws --version
  aws-cli/2.42.1 Python/3.14.10 Windows/11 exe/AMD64
$ which aws
  /c/Program Files/Amazon/AWSCLIV2/aws

$ kubectl version --client
  Client Version: v1.36.2-eks-8f14419
  Kustomize Version: v5.8.1

$ kubectl version
  Client Version: v1.36.2-eks-8f14419
  Kustomize Version: v5.8.1
  Server Version: v1.36.5-eks-91f89a9

$ which kubectl
  /d/AWS EKS masterclass by Kalyan/kubectl

Dell@Sanjeev MINGW64 /d/AWS EKS masterclass by Kalyan
$ eksctl version
  0.234.0

Dell@Sanjeev MINGW64 /d/AWS EKS masterclass by Kalyan
$ which eksctl
  /c/Users/Dell/bin/eksctl

$ aws sts get-caller-identity
			{
			    "UserId": "AIDAVEPSH4NZSGY5EXXWK",
			    "Account": "353232216947",
			    "Arn": "arn:aws:iam::353232216947:user/aws-admin"
			}



# create cluster with matching server version
eksctl create cluster \
		  --name=eksdemo1 \
		  --region=us-east-1 \
		  --zones=us-east-1a,us-east-1b \
		  --version=1.36 \
      --without-nodegroup

# describe cluster 
aws eks describe-cluster --name eksdemo1 --region us-east-1 --query "cluster.version" --output text

# Get List of clusters
eksctl get cluster      
		
		OR,
		      
$ aws eks list-clusters --region us-east-1
		{
		    "clusters": [
		        "eksdemo1"
		    ]
		}


#  encounter any issues, check CloudFormation console or try 
		eksctl utils describe-stacks --region=us-east-1 --cluster=eksdemo1      
		
# delete cluster
		eksctl delete cluster --name=eksdemo1 --region=us-east-1


