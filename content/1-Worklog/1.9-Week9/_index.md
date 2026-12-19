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
| Monday | **Packaging and integration.** I drew the architecture in draw.io, packaged the Python 3.12 worker and pushed the image to ECR. To run within the configured 3,008 MB of Lambda memory, I loaded models inside the handler and disabled the CPU memory arena. <br> Tưởng and I checked uploads from the map interface to S3 and the display of results from DynamoDB. I fixed a `307` redirect by signing URLs against the Singapore S3 endpoint. We tested the interface on Amplify while waiting for CloudFront verification. | 30 November 2026 | [Amazon CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) · [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) · [Lambda Scaling for SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| Tuesday | **Optimization and testing on AWS.** I saved a Git checkpoint, changed the stride to 240 pixels, set the batch size to four and enabled `ORT_ENABLE_ALL`. With models loaded, the worker processed EMSR239 in 11.3 seconds and EMSR214 in 31.6 seconds. <br> Tưởng and I checked CloudFront and S3 access, then compared results for scenes above and below the alert threshold and a file with only three bands. I also wrote a script to download a Sentinel-2 scene from Hoàng Liên, Sa Pa for another test and pushed the code to GitHub. | 1 December 2026 | [Wirefire_Detect Repository](https://github.com/toane54111/Wirefire_Detect) · [Earth Search Sentinel-2 Open Data](https://earth-search.aws.element84.com/v1) · [CloudWatch Custom Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html) |

### Week 9 Achievements

* The web interface ran through **CloudFront with OAC**. With models loaded, the worker processed EMSR239 and EMSR214 about 3.1× and 3.6× faster, respectively.
* Verified OAC security, SNS alerts, validation/DLQ error handling, real Vietnam wildfire segmentation, and clean GitHub synchronization — ready to finalize the bilingual FCAJ Proposal, Workshop Lab Guide, Blogs, and Cost Estimation.
