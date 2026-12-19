---
title: "Week 10 Worklog"
date: 2026-12-09
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 objectives

After deploying the application in week 9, I revisited the decisions that someone following the workshop would need to understand. I focused on packaging the models, transferring GeoTIFFs and estimating the cost of processing occasional batches of images.

### Daily worklog

| Day | Activities | Date | References |
| --- | --- | --- | --- |
| Saturday | **Building with Kiro.** I entered the 90-minute mini-hackathon and submitted my full-stack app. I learned to define what the frontend sends to the API and what it expects back before asking Kiro to implement each part. | 5 December 2026 | [Agenda](https://luma.com/2ji5zv18) · [Event notes and photo](../../4-eventparticipated/4.1-event1/) |
| Tuesday | **Packaging the models.** I checked the sizes of the U-Net and UPerNet ONNX files. Together they occupy about 261 MiB. I used this example to explain why we packaged the worker, Rasterio and ONNX Runtime in a Docker image, pushed it to Amazon ECR and deployed it to Lambda. | 8 December 2026 | [Lambda container images](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) · [Dockerfile](https://github.com/toane54111/Wirefire_Detect/blob/main/aws-serverless-deploy/backend/worker/Dockerfile) |
| Tuesday | **Uploading an image.** I drew the two paths that are easy to confuse in the architecture diagram. CloudFront uses OAC to read the web application from a private bucket. For a local image, the API Lambda function signs a URL so the browser can upload directly to the data bucket. I documented how a regional S3 endpoint resolved the `307 Temporary Redirect` we had encountered. | 8 December 2026 | [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) · [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| Wednesday | **Estimating costs.** I reviewed our estimate for 100 scenes per month. CloudWatch (USD 1.47) and CloudFront (USD 1.26) were the two largest items. I documented the retention periods for uploads, results and logs to explain how we control storage costs. | 9 December 2026 | [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=798350f6bc642f24bd325775f038c4c5cab0f0be) · [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |

### Week 10 outcomes

* I completed the diagrams for worker packaging and image uploads. I can now show where Lambda processes a request and where the browser communicates directly with S3.
* The estimate came to **USD 3.20 per month**. I distinguished it from our USD 5 alert budget and the amount on the actual bill. [View the team estimate](/attachments/budget_estimation.pdf).
