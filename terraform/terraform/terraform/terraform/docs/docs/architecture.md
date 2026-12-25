# Architecture

```mermaid
flowchart TB
  U[Internet users] -->|HTTPS 443| ALB
  subgraph VPC["VPC 10.0.0.0/16 (2 AZs)"]
    subgraph PUB["Public subnets"]
      ALB[Load balancer - alb-sg]
      NAT[NAT gateway]
    end
    subgraph APP["Private app subnets"]
      EC2[App servers - app-sg]
    end
    subgraph DB["Private DB subnets"]
      RDS[(RDS MySQL Multi-AZ - db-sg)]
    end
  end
  ALB -->|8080| EC2
  EC2 -->|3306| RDS
  EC2 -->|outbound only| NAT
  EC2 -.->|read DB secret via IAM role| SM[Secrets Manager]
  RDS -->|daily automated backup, 7 days| BK[(RDS backups)]
  RDS -->|metrics| CW[CloudWatch alarms]
  CW -->|email| SNS[SNS alerts topic]
```

Security group chain: internet → `alb-sg` (443) → `app-sg` (8080) → `db-sg` (3306). The database has no route to the internet.
