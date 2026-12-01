# Terraform Enterprise Platform - Commands Reference

===============================================================================
AWS CONFIGURATION
===============================================================================

aws configure

aws sts get-caller-identity

aws configure list

===============================================================================
GIT COMMANDS
===============================================================================

git clone git@github.com:BabuJoseph15/terraform-enterprise-platform.git

cd terraform-enterprise-platform

git status

git branch -a

git remote -v

git log --oneline -10

git add .

git commit -m "your commit message"

git push origin master

git pull origin master

git tag

git tag -a v1.0-working-platform -m "Stable Release"

git push origin v1.0-working-platform

===============================================================================
TERRAFORM COMMANDS
===============================================================================

terraform fmt -recursive

terraform init

terraform validate

terraform plan

terraform plan -out=tfplan

terraform apply

terraform apply tfplan

terraform destroy

terraform show

terraform output

terraform state list

terraform state show <resource_name>

===============================================================================
TERRAFORM REMOTE STATE
===============================================================================

aws s3 mb s3://enterprise-platform-dev-tfstate

aws dynamodb create-table \
--table-name terraform-locks \
--attribute-definitions AttributeName=LockID,AttributeType=S \
--key-schema AttributeName=LockID,KeyType=HASH \
--billing-mode PAY_PER_REQUEST

aws s3 ls

aws dynamodb list-tables

terraform init -migrate-state

===============================================================================
VPC COMMANDS
===============================================================================

aws ec2 describe-vpcs

aws ec2 describe-subnets

aws ec2 describe-route-tables

aws ec2 describe-internet-gateways

aws ec2 describe-security-groups

===============================================================================
EC2 COMMANDS
===============================================================================

aws ec2 describe-instances \
  --query "Reservations[*].Instances[*].[InstanceId,InstanceType,State.Name]" \
  --output table

aws ec2 terminate-instances \
  --instance-ids <INSTANCE_ID>

aws ec2 describe-volumes

aws ec2 describe-addresses

===============================================================================
ECR COMMANDS
===============================================================================

aws ecr describe-repositories

aws ecr get-login-password \
| docker login \
--username AWS \
--password-stdin ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com

docker build -t hello-app .

docker tag hello-app:latest \
ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/hello-app:latest

docker push \
ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/hello-app:latest

===============================================================================
ECS COMMANDS
===============================================================================

aws ecs list-clusters

aws ecs list-services \
--cluster enterprise-platform-dev

aws ecs list-tasks \
--cluster enterprise-platform-dev

aws ecs describe-services \
--cluster enterprise-platform-dev \
--services hello-app

===============================================================================
ALB COMMANDS
===============================================================================

aws elbv2 describe-load-balancers

aws elbv2 describe-target-groups

aws elbv2 describe-listeners \
--load-balancer-arn <ALB_ARN>

aws elbv2 describe-target-health \
--target-group-arn <TG_ARN>

===============================================================================
CLOUDWATCH COMMANDS
===============================================================================

aws cloudwatch list-dashboards

aws cloudwatch get-dashboard \
--dashboard-name enterprise-platform-dev-dashboard

aws cloudwatch describe-alarms

aws cloudwatch list-metrics

===============================================================================
OIDC COMMANDS
===============================================================================

aws iam get-open-id-connect-provider \
--open-id-connect-provider-arn \
arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com

aws iam get-role \
--role-name enterprise-platform-dev-github-actions-role

aws iam get-role \
--role-name enterprise-platform-dev-github-actions-role \
--query 'Role.AssumeRolePolicyDocument'

===============================================================================
GITHUB ACTIONS COMMANDS
===============================================================================

ls -la .github/workflows

find . -type f | grep deploy.yml

cat .github/workflows/deploy.yml

cat .github/workflows/oidc-debug.yml

===============================================================================
DOCKER COMMANDS
===============================================================================

docker --version

docker build -t hello-app .

docker images

docker ps

docker logs <container_id>

docker stop <container_id>

docker rm <container_id>

===============================================================================
DEBUGGING COMMANDS
===============================================================================

tree .

cat filename

grep -R "resource" .

grep -R "module" .

find . -type f

terraform state list

terraform output

===============================================================================
CLEANUP COMMANDS
===============================================================================

aws elbv2 delete-load-balancer \
--load-balancer-arn <ALB_ARN>

aws ecs delete-cluster \
--cluster enterprise-platform-dev

aws ecr delete-repository \
--repository-name hello-app \
--force

aws ec2 delete-volume \
--volume-id <VOLUME_ID>

aws ec2 delete-nat-gateway \
--nat-gateway-id <NAT_GATEWAY_ID>

aws ec2 terminate-instances \
--instance-ids <INSTANCE_ID>

===============================================================================
SECRET CLEANUP COMMANDS
===============================================================================

git rm --cached all_commands.txt

echo "all_commands.txt" >> .gitignore

git add .gitignore

git commit -m "remove all_commands.txt from repository"

git filter-branch --force \
--index-filter 'git rm --cached --ignore-unmatch all_commands.txt' \
--prune-empty \
--tag-name-filter cat \
-- --all

rm -rf .git/refs/original

git reflog expire --expire=now --all

git gc --prune=now --aggressive

git push origin --force

===============================================================================
AWS COST CHECK COMMANDS
===============================================================================

aws ec2 describe-instances \
  --query "Reservations[*].Instances[*].[InstanceId,InstanceType,State.Name]" \
  --output table

aws elbv2 describe-load-balancers \
  --query "LoadBalancers[*].[LoadBalancerName,Type,State.Code]" \
  --output table

aws ec2 describe-nat-gateways \
  --query "NatGateways[*].[NatGatewayId,State]" \
  --output table

aws ec2 describe-volumes \
  --query "Volumes[*].[VolumeId,State,Size]" \
  --output table

aws ecs list-clusters

aws ecr describe-repositories

aws ec2 describe-addresses

===============================================================================
USEFUL VALIDATION COMMANDS
===============================================================================

terraform validate

terraform fmt -recursive

aws sts get-caller-identity

docker --version

git --version

terraform version
