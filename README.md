# Hi, I'm Joash Odingo

**Associate DevOps & Cloud Engineer · AWS · Terraform · Kubernetes · CI/CD**
Tulsa, OK · open to Dallas, hybrid, or remote (US)

I build cloud infrastructure from code and ship it through automated pipelines.
Before DevOps, I spent six years in 24/7 manufacturing operations: first
responder for equipment faults, root-cause analysis, SOPs and audits, and lead
of a 12-person shift crew. I bring the same habits to on-call, incidents, and
runbooks.

## Tools I use in these projects

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

## Projects

Each repo has an architecture diagram, step-by-step instructions to build it,
and steps to tear it down.

| Project | What it shows | Stack |
|---|---|---|
| [infra-platform-project](https://github.com/the-jodingo/infra-platform-project) | A Python service on Amazon EKS, delivered through GitOps, with metrics and alerts | Terraform, EKS, ECR, GitHub Actions (OIDC), Helm, Argo CD, Prometheus, Grafana |
| [terraform-aws-ec2-tier](https://github.com/the-jodingo/terraform-aws-ec2-tier) | A three-tier web app on AWS, built from Terraform modules, with plan-on-PR checks | Terraform, VPC, ALB, Auto Scaling, RDS MySQL, GitHub Actions, tflint, Checkov |
| [Jenkins_Project0](https://github.com/the-jodingo/Jenkins_Project0) | A Jenkins pipeline that tests, scans, packages, and deploys a Java web app | Jenkins, Maven, JUnit, SonarQube, Docker, Trivy, Ansible |
| [terraform-aws-cost-guardrails](https://github.com/the-jodingo/terraform-aws-cost-guardrails) | Budget alerts and a daily idle-resource report for any AWS account | Terraform, AWS Budgets, SNS, KMS, Lambda (Python), Checkov |
| [devops-k8s-ingress-hpa](https://github.com/the-jodingo/devops-k8s-ingress-hpa) | Kubernetes Ingress and Horizontal Pod Autoscaling on a local kind cluster | Kubernetes, kind, metrics-server, kubeconform |

## How the projects fit together

```mermaid
flowchart LR
    dev["Code change<br/>(pull request)"] --> ci["CI checks<br/>tests · lint · Trivy · Checkov"]
    ci --> iac["Terraform<br/>VPC · EKS · ALB · RDS"]
    ci --> img["Container image<br/>ECR / Docker Hub"]
    img --> deploy["Deploy<br/>Argo CD · Ansible · Jenkins"]
    iac --> aws["AWS account"]
    deploy --> aws
    aws --> obs["Observe<br/>Prometheus · Grafana · Budgets"]
    obs -. alerts and lessons .-> dev
```

## Now

- Looking for DevOps Engineer, Cloud Engineer, SRE, and Platform roles
- Authorized to work in the U.S.

## Contact

[LinkedIn](https://www.linkedin.com/in/the-jodingo)
