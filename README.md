# Book Library API on AWS

Terraform and Kubernetes setup that deploys a Spring Boot REST API to AWS.
The application code is in [book-library-api](https://github.com/venkatahaswitha-afk/book-library-api).

## Architecture
- VPC with public and private subnets across 2 availability zones, Internet and NAT gateways
- RDS PostgreSQL in private subnets, credentials managed in Secrets Manager
- ECR for the container image (scan on push)
- EKS cluster on Fargate
- AWS Load Balancer Controller (Helm) creating an Application Load Balancer from an Ingress
- IAM roles for service accounts (OIDC) for least-privilege access

## Structure
- `main.tf`: all AWS infrastructure
- `iam_policy.json`: IAM policy for the load balancer controller
- `k8s/deployment.yaml`: Deployment for the API
- `k8s/ingress.yaml`: Service and Ingress (set your own IP in `inbound-cidrs`)

## Usage
    terraform init
    terraform plan
    terraform apply

Remember to run `terraform destroy` (and delete the Ingress first) to avoid ongoing AWS charges.
