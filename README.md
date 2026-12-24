# JJ Jones

**DevOps / Cloud Engineer focused on CI/CD pipelines and AWS cloud architecture**

I build automated delivery pipelines and secure, repeatable AWS infrastructure. I came to cloud engineering from seven years in live broadcast operations, where systems have to stay up.

[LinkedIn](https://www.linkedin.com/in/jajuan-jones-6a5900a2) | AWS Certified Cloud Practitioner

## Featured project: secure CI/CD pipeline

[**secure-fargate-platform**](https://github.com/jajuanjones-dev/secure-fargate-platform): Jenkins scans, builds and deploys a container to ECS Fargate. Checkov, an image scan and an IAM policy check can each stop a release, and a person approves promotion.

![CI/CD pipeline in nine steps, from commit to promotion](diagrams/1-cicd-pipeline.png)

## All projects

| Project | What it shows | Code | Diagram |
|---|---|---|---|
| 1. CI/CD pipeline | Jenkins, Checkov, Docker, ECR, Terraform, ECS Fargate | [secure-fargate-platform](https://github.com/jajuanjones-dev/secure-fargate-platform) | [View](diagrams/1-cicd-pipeline.png) |
| 2. ECS Fargate architecture | React and Express services behind one load balancer, with autoscaling | [devops-code-challenge1](https://github.com/jajuanjones-dev/devops-code-challenge1) | [View](diagrams/2-ecs-fargate.png) |
| 3. Kubernetes on EKS | The same app delivered two ways: Jenkins, and GitOps with Argo CD | [techchallenge2](https://github.com/jajuanjones-dev/techchallenge2) | [View](diagrams/3-eks-kubernetes.png) |
| 4. Infrastructure as Code | Terraform creates the AWS resources, Ansible sets up the server | [techchallenge3](https://github.com/jajuanjones-dev/techchallenge3) | [View](diagrams/4-terraform-ansible.png) |
| 5. Security monitoring | CloudTrail, EventBridge and Lambda detect exposed login ports and send an alert | [secure-fargate-platform](https://github.com/jajuanjones-dev/secure-fargate-platform) | [View](diagrams/5-security-monitoring.png) |
| 6. WordPress migration | A company website moved to EC2 on Apache, MySQL and PHP | Built by hand, no code repository | [View](diagrams/6-wordpress-migration.png) |

Environments for projects 2 and 3 were taken down after testing to avoid AWS charges.

## Skills

- **CI/CD:** Jenkins, GitHub Actions, Argo CD, Docker, Amazon ECR
- **AWS:** ECS Fargate, EKS, EC2, VPC, ALB, IAM, S3, Lambda, EventBridge, CloudTrail, CloudWatch, SNS, WAF
- **Infrastructure as Code:** Terraform, Ansible
- **Kubernetes:** Helm, Horizontal Pod Autoscaler
- **Security checks:** Checkov, ECR image scanning, IAM Access Analyzer

## Also built

[**festival-gallery-app**](https://github.com/jajuanjones-dev/festival-gallery-app): an online store for my festival photography, using Next.js, Cloudflare and Stripe.
