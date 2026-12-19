---
title: "Week 4 Worklog"
date: 2026-10-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives

* Deepen understanding of web networking/TLS security (HTTP vs HTTPS, ACM, ALB) and advanced AWS IAM access control (Permission Boundaries, Cross-Account `AssumeRole`).
* Study **Amazon S3** architecture, deploy web applications on **Amazon Lightsail**, and build/load-test a High-Availability multi-tier architecture (**ALB, Auto Scaling Group, RDS, CloudWatch**).

### Daily Worklog

| Day | Activities | Date | References |
| --- | --- | --- | --- |
| Thursday | - Studied AWS web networking and security fundamentals: HTTP (port 80) vs HTTPS (port 443 + TLS), OSI model layers, EC2 Security Group rules (80/443/22), **ALB + ACM** HTTPS termination & redirection, and end-to-end DNS → TCP → TLS → HTTP/3 QUIC request flows. <br> - Studied advanced **AWS IAM**: IAM Groups vs IAM Roles, designing a **Delegated IAM Administrator** model with **IAM Permission Boundaries** to prevent privilege escalation (via EC2, Lambda, CloudFormation, STS), and **Cross-Account `AssumeRole`** (Trust Policy vs Identity Policy, verified via `aws sts get-caller-identity`). | 29 October 2026 | [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [IAM Permissions Boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html) · [AWS Certificate Manager](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html) |
| Friday | - Studied **Amazon S3** architecture (Object Storage, Durability vs Availability, integration with EC2/Lambda/CloudFront/Athena) in Workshop `000005`. <br> - Completed Workshop `000045` (**Amazon Lightsail WordPress**): configured SSH key & Launch Script, verified WordPress via WP-CLI (`wp core is-installed`, `wp user list/update`), attached a **Static IP**, updated `home`/`siteurl`, and validated live web access. <br> - Completed Workshop `000006` (**High-Availability Web App on AWS**): deployed **ALB → Auto Scaling Group (3 EC2s) → Node.js (PM2) → Amazon RDS MySQL**; pushed **CloudWatch Custom Metrics** via AWS CLI (`aws cloudwatch put-metric-data`); executed **Apache JMeter CLI load tests (2,000 users)** after tuning Java heap memory and analyzed CPU, Network In/Out, and CPU Credit Balance metrics in CloudWatch. <br> - Executed complete resource cleanup (`000006` Section `8-cleanup`: EC2, ASG, ALB, RDS, NAT Gateway, Elastic IPs, EBS, CloudWatch Log Groups), verified AWS Billing remained at `USD 0.00`, and reviewed **AWS SAA-C03** exam domains. | 30 October 2026 | [Amazon S3 (000005)](https://000005.awsfcaj.com/) · [Amazon Lightsail WordPress (000045)](https://000045.awsfcaj.com/) · [High Availability & CloudWatch Lab (000006)](https://000006.awsfcaj.com/vi/8-cleanup/) · [AWS Certified Solutions Architect - Associate](https://aws.amazon.com/certification/certified-solutions-architect-associate/) |

### Week 4 Achievements

* Mastered TLS/ACM offloading on ALB, least-privilege delegation using IAM Permission Boundaries, and cross-account `AssumeRole` mechanics.
* Successfully deployed, load-tested (2,000 simulated users), monitored with CloudWatch Custom Metrics, and cleanly torn down a multi-tier HA architecture while maintaining `USD 0.00` monthly billing.
