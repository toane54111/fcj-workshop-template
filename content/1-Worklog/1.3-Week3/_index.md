---
title: "Week 3 Worklog"
date: 2026-10-23
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives

* Master Amazon EC2 virtual server administration (Windows & Linux), Custom AMI creation, and bastion-free access via AWS Systems Manager (SSM).
* Practice cost and usage governance using fine-grained IAM Policy JSON documents.

### Daily Worklog

| Day | Activities | Date | References |
| --- | --- | --- | --- |
| Friday | - Completed hands-on Workshop `000004` (*Introduction to Amazon EC2*): <br> &emsp; + Built a **Windows Server 2025 Custom AMI** with **EC2Launch v2 Sysprep** (`agent-config.yml` / `agent.log`) and practiced instance access recovery. <br> &emsp; + Troubleshot `Not connected` status in **AWS Systems Manager (SSM) Session Manager** end-to-end by verifying IAM Role (`AmazonSSMManagedInstanceCore`), Public IPv4, Internet Gateway Route Table, outbound HTTPS Security Group rules, and Network ACLs. <br> &emsp; + Deployed a **LAMP Server on EC2 Linux** (`phpinfo.php` verification and MariaDB database administration). <br> &emsp; + Practiced **Cost & Usage Governance** (Section 8): authored JSON IAM Policies attached to IAM Groups restricting Region (`ap-southeast-1`), EC2 Instance Families, EBS volume types, and IP/time-based deletion conditions; performed complete EC2/VPC/RDS/CloudWatch cleanup. | 23 October 2026 | [Introduction to Amazon EC2 (000004)](https://000004.awsfcaj.com/) · [Keypair & SSM Windows](https://000004.awsfcaj.com/vi/5-amazonec2basic/5.5-keypair-ssm-windows/) · [LAMP Server on EC2 Linux](https://000004.awsfcaj.com/vi/6-awsfcjmanagement-linux/6.1-lampserveronec2linux/6.1.2-testlampserver/) · [Cost & Usage Governance](https://000004.awsfcaj.com/vi/8-costusagegovernance/) |

### Week 3 Achievements

* Gained practical proficiency in Custom AMI creation (Sysprep), Linux LAMP server deployment, and diagnosing SSM Session Manager connectivity across both IAM and VPC layers.
* Learned to enforce cloud governance guardrails with IAM Policies to control allowed regions, compute families, and cost exposure.
