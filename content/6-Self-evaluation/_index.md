---
title: "Self-evaluation"
date: 2026-12-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Throughout the **Workforce Bootcamp - First Cloud AI Journey (FCAJ)** internship at **Amazon Web Services Viet Nam Company Limited** (**01/10/2026 – 01/01/2027**), I (**Trần Quang Toản**) built practical hands-on mastery across core AWS services: identity and networking (IAM, VPC, EC2, SSM), high-availability web and data layers (S3, ALB, Auto Scaling, RDS, DynamoDB, ElastiCache Redis, CloudFront), and asynchronous observability (SQS, SNS, CloudWatch).

Together with my teammate (**Trần Văn Tưởng**), I successfully transformed a local Sentinel-2 wildfire deep learning segmentation project into a **100% Serverless Event-Driven AWS Platform (CloudFront OAC + Lambda Container ONNX Runtime)** in `ap-southeast-1` — directly solving production engineering challenges including `3,008 MB` Lambda memory constraints, `3.1×–3.6×` ONNX CPU latency optimization, regional S3 `307 Redirect` upload failures, and Scale-to-Zero cost control.

Below is an objective self-assessment across the core FCAJ evaluation criteria:

| No. | Criterion | Description | Good | Fair | Average |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 1 | **Technical Knowledge & Skills** | Understanding core AWS services and applying them cleanly to a Serverless AI system | ✅ | ☐ | ☐ |
| 2 | **Self-Learning & Research** | Independently researching AWS docs, debugging AL2023/ONNX issues, and testing fixes | ✅ | ☐ | ☐ |
| 3 | **Proactiveness** | Proactively optimizing `stride=240` latency and validating on real Vietnam wildfire data | ✅ | ☐ | ☐ |
| 4 | **Discipline & Compliance** | Following reporting rules, least-privilege IAM design, and zero credential exposure | ☐ | ✅ | ☐ |
| 5 | **Communication** | Explaining architecture trade-offs, writing bilingual documentation, and clear coordination | ☐ | ✅ | ☐ |
| 6 | **Teamwork** | Dividing responsibilities cleanly with Trần Văn Tưởng and cross-testing CloudFront OAC | ✅ | ☐ | ☐ |
| 7 | **Problem-Solving** | Root-causing Lambda INIT/OOM caps, S3 SigV4 `307` redirects, and account soft limits | ✅ | ☐ | ☐ |
| 8 | **Receptiveness to Feedback** | Iterating on AWS4 `draw.io` diagrams, GIS UI ergonomics, and latency expectations | ✅ | ☐ | ☐ |
| 9 | **Workshop Contribution** | Implementing ONNX Worker, API Handler, Vietnam STAC downloader, and E2E verification | ✅ | ☐ | ☐ |
| 10 | **Overall Performance** | Overall evaluation across the full FCAJ bootcamp and graduation project | ✅ | ☐ | ☐ |

### Areas for Further Improvement

* **More Consistent Weekly Worklog Cadence:** Record daily lab notes right after each study session rather than consolidating retroactively.
* **English Technical Presentation Fluency:** Practice explaining complex distributed AWS architectures concisely in English as I prepare for the **AWS Certified Solutions Architect – Associate (SAA-C03)** exam.
* **Declarative Infrastructure as Code (IaC):** Migrate the reproducible AWS CLI provisioning scripts into **AWS SAM or AWS CDK** templates for CI/CD automation in future production projects.
