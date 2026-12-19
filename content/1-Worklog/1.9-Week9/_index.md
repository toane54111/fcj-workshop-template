---
title: "Week 9 Worklog"
date: 2026-12-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Build an interactive Web GIS Workbench, design the official AWS4 architecture diagram in `draw.io`, and package the Docker Lambda Container Image.
* Deploy the complete Serverless + CloudFront OAC platform in `ap-southeast-1`, optimize ONNX CPU inference latency, pass E2E verification, and test on real Vietnam wildfire Sentinel-2 imagery.

### Daily Worklog

| Day | Activities | Date | References |
| --- | --- | --- | --- |
| Monday | - Redesigned the Web GIS Workbench using open-source libraries (Tabler UI + Leaflet + Plotly), adding Ground Truth overlay toggles, top burn cluster inspection, and instant reuse of cached DynamoDB results. <br> - Designed the finalized **AWS4 Architecture Diagram in `draw.io`** (exported `.xml`, `.drawio`, and high-resolution `.png`). <br> - Pushed the **Python 3.12 (AL2023) Lambda Container Image** to **Amazon ECR** and provisioned the full stack in `ap-southeast-1`: 2 private S3 buckets (CORS + Lifecycle auto-expiration), DynamoDB (`WildfireJobs` + TTL), SQS/DLQ, 2 SNS topics (wildfire alert & ops alarm), least-privilege IAM roles, HTTP API Gateway (throttling + CORS), CloudWatch Logs/Metrics/Alarms, AWS Budgets (`USD 5/month`), and parallel Amplify Hosting while engaging AWS Support on CloudFront account verification. <br> - Resolved live production bottlenecks: fixed `3008 MB` Lambda OOM/INIT timeout (`enable_cpu_mem_arena=False` + lazy-loaded ONNX sessions) and S3 `307 Temporary Redirect` errors on newly created buckets using regional SigV4 endpoints (`s3.ap-southeast-1.amazonaws.com`). | 30 November 2026 | [Amazon CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) · [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) · [Lambda Scaling for SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| Tuesday | - Committed a Git checkpoint and optimized ONNX CPU inference (`SLIDING_STRIDE=240` border-aligned smart grid, `ORT_ENABLE_ALL`, `batch_size=4`): **reduced end-to-end Lambda runtime by `3.1× – 3.6×`** (`EMSR239` down to `11.3s–11.9s`, `58.4 MB` scene cut from `138.7s` to `44.6s`, peak RAM `~1.5–1.6 GB` / `3008 MB` while keeping FP32 weights). <br> - Deployed the **full CloudFront + Private S3 OAC** architecture on the team AWS account (verified `HTTP 403` on direct S3 access vs `HTTP 200` via CloudFront HTTPS, and strict CloudFront-only CORS). <br> - Passed 3 live E2E tests: (1) `EMSR239` wildfire alert dispatched via SNS, (2) direct `24.08 MiB` Presigned S3 upload for non-fire `EMSR214` (`alert_sent=False`), (3) invalid 3-band GeoTIFF rejected with `ValidationError`, populating all 4 CloudWatch Custom Metrics in `WildfirePlatform`. <br> - Created a zero-API-key **Vietnam Sentinel-2 L2A GeoTIFF downloader** (streaming cropped AWS Earth Search Open Data COGs), validated on the **Hoang Lien National Park (Sa Pa, Lao Cai — March 2024)** fire, and pushed all updates to GitHub (`Wirefire_Detect`). | 1 December 2026 | [Wirefire_Detect Repository](https://github.com/toane54111/Wirefire_Detect) · [Earth Search Sentinel-2 Open Data](https://earth-search.aws.element84.com/v1) · [CloudWatch Custom Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html) |

### Week 9 Achievements

* The web interface ran through **CloudFront with OAC**. With models loaded, the worker processed EMSR239 and EMSR214 about 3.1× and 3.6× faster, respectively.
* Verified OAC security, SNS alerts, validation/DLQ error handling, real Vietnam wildfire segmentation, and clean GitHub synchronization — ready to finalize the bilingual FCAJ Proposal, Workshop Lab Guide, Blogs, and Cost Estimation.
