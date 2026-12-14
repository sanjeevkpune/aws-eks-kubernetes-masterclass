# Amazon EKS Cluster Setup (`eksdemo1`)

This guide documents the local CLI environment checks and `eksctl` commands used to provision and manage the `eksdemo1` Amazon EKS cluster in `us-east-1` with a matching Kubernetes `1.36` control plane version.

## Environment & Tooling Verification

Run the following checks from Git Bash (`MINGW64`) to confirm CLI versions, binary locations, and active AWS credentials:

```bash
# AWS CLI version and path
aws --version
# aws-cli/2.42.1 Python/3.14.10 Windows/11 exe/AMD64

which aws
# /c/Program Files/Amazon/AWSCLIV2/aws

# kubectl client and server versions
kubectl version --client
# Client Version: v1.36.2-eks-8f14419
# Kustomize Version: v5.8.1

kubectl version
# Client Version: v1.36.2-eks-8f14419
# Kustomize Version: v5.8.1
# Server Version: v1.36.5-eks-91f89a9

which kubectl
# /d/AWS EKS masterclass by Kalyan/kubectl

# eksctl version and path
eksctl version
# 0.234.0

which eksctl
# /c/Users/Dell/bin/eksctl

# Verify active AWS caller identity
aws sts get-caller-identity
