# DevOps Bootcamp Final Project

## Web Application
- URL: [web.muzuha.com]

## Monitoring (Grafana)
- URL: [monitoring.muzuha.com]

## GitHub Repository
- URL: https://github.com/joulmuzuha/devops-bootcamp-project

## Project Setup Steps
1. **Terraform**: Provisioned VPC, subnets, EC2, security groups, ECR
2. **Ansible**: Configured Docker, deployed web app & monitoring
3. **Docker**: Built and pushed image to ECR
4. **Prometheus & Grafana**: Monitoring web server metrics
5. **Cloudflare**: Web app DNS + Grafana tunnel

## Optional Notes
- All infrastructure uses Terraform as IaC
- Web app container managed via Ansible
- Grafana secured via Cloudflare Tunnel

