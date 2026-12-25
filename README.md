# Production-Shaped Deployment (AWS, Terraform)

A two-tier notes app (app tier + MySQL database) specified the way I would hand it to an operations team. This builds on my networking and access design.

## What is in this repo

| Path | What it covers |
|---|---|
| `terraform/main.tf` | VPC, public/private subnets, route tables, NAT, security groups |
| `terraform/database.tf` | Multi-AZ RDS MySQL, encrypted, 7-day automated backups, password managed by Secrets Manager |
| `terraform/monitoring.tf` | SNS email alerts, CloudWatch alarms (DB CPU, free storage, connections) |
| `terraform/variables.tf` | Region, project name, VPC CIDR |
| `docs/architecture.md` | Architecture diagram |
| `docs/runbook.md` | Runbook for the two most likely failures, plus restore from backup |

## Requirement checklist

- **Infrastructure as code:** all network, database and monitoring resources are in `terraform/`.
- **Backups, monitoring, alerts:** 7-day automated RDS backups, Multi-AZ, three CloudWatch alarms that email via SNS.
- **Runbook:** `docs/runbook.md` covers (1) database storage low and (2) database connections high or app cannot connect.
- **Diagram:** `docs/architecture.md`.

## How to run it

Prerequisites: Terraform 1.5+, AWS CLI configured with credentials.

```bash
cd terraform
terraform init
terraform plan -var="alert_email=you@example.com"
terraform apply -var="alert_email=you@example.com"
```

After apply, confirm the SNS subscription email so alerts are delivered. Run `terraform destroy` when finished to avoid charges.

## Decisions and scope

- **Specified, not deployed:** this is a "fully specify" submission. I did not run `apply` to avoid AWS costs.
- **Scope:** the Terraform covers network, security groups, database and monitoring. The load balancer and app servers appear in the diagram, and their compute definition is the next piece I would add.
- **No secrets in the repo:** `manage_master_user_password = true` makes RDS generate the password and store it in Secrets Manager.
- **Multi-AZ and 7-day backups:** survive a zone failure and allow point-in-time restore.
- **Alarms match the runbook:** each alarm has a matching runbook section.
