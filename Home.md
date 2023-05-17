# Account Setup

1. Create a **new** AWS account underneath your **existing** AWS Organization
2. Request via AWS Support or your account representative from AWS that they "activate" your account. This can take hours i$

_Learn more:_
- https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html
- https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_create.html
- https://repost.aws/knowledge-center/create-and-activate-aws-account

# Service Account / IAM User / IAM Role setup

1. For the IAM user, within your sub account create an IAM user/key with full "Administrator Access".
2. For the IAM role, you will need to make it assumable by the IAM User you just created and grant the role full "Administr$
3. Keep track of the IAM user accesskey/secret as well as the IAM Role ARN (Amazon Resource Name) as you will need these 3 $

_Learn more:_
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html


# Environment variables:

- We recommend creating a `.env` file with these values for future use but export the following using the IAM user Access K$
- You must use these environment variables anytime you execute your terraform or work with the kubernetes API (including ku$

```bash
export AWS_ACCESS_KEY_ID=XXXXXXXXXXXXXXXXXXXXXX
export AWS_SECRET_ACCESS_KEY=XXXXXXXXXXXXXXXXXXXXXX
export AWS_DEFAULT_REGION=us-west-2
```
  
_Learn more:_
- https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html
- https://registry.terraform.io/providers/hashicorp/aws/latest/docs#authentication-and-configuration
      
# Deployment
 
- You need to deploy the base cluster first (see the example usage of the module and keep the node pools commented out).
- Once you deploy the EKS cluster by itself you need to setup calico CNI:
  - Authenticate to the cluster as shown in the `Create a kubeconfig` section of this page
  - Delete thh existing AWS Daemonset:
```bash
kubectl delete daemonset -n kube-system aws-node
```
  - Create a values.yaml (confirm the CIDR to use but in most cases this default will be fine):
```yaml
installation:
  kubernetesProvider: EKS
  cni:
    type: Calico
  calicoNetwork:
    bgp: Disabled
    ipPools:
    - cidr: 172.16.0.0/16
      encapsulation: VXLAN
```
 - Install the CNI:
```bash
helm repo add projectcalico https://docs.tigera.io/calico/charts
helm repo update
helm install calico projectcalico/tigera-operator --version v3.25.1 --namespace tigera-operator -f values.yaml --create-nam$
```
 - Lastly, deploy a nodepool via terraform (remove the comments) and you will be all set.


# Post Deployment

## Accessing your Kubernetes Cluster

### Create a kubeconfig

- You need your environment variables (`.env`) to be set before you can run the command below.

```bash
 aws eks update-kubeconfig --region us-west-2 --name captain-cluster --role-arn arn:aws:iam::XXXXXXXXXXXXXXXXXXXXXX:role/ca$
```
  
_Learn more about the command:_
- https://docs.aws.amazon.com/cli/latest/reference/eks/update-kubeconfig.html
    
    
    
    

