---
title: "Sharing and Feedback"
date: 2026-12-01
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

### Personal Reflection & Feedback on First Cloud AI Journey

#### 1. Learning & Working Environment

The AWS Study Group labs introduced individual services. The workshop gave me a chance to use them together to solve a specific problem.

#### 2. Mentorship & Program Coordination

The mentors helped me pay closer attention to granting only the IAM permissions needed, setting cost alerts and cleaning up resources after each lab.

#### 3. Alignment Between Academic Major and Cloud Engineering

Working with Sentinel-2 burn scar segmentation taught me how to package a model and track results when moving from a local environment to AWS.

#### 4. Key Skills Gained

* Packaging PyTorch-free AI models via **ONNX Runtime + Amazon ECR + AWS Lambda Containers (AL2023)**.
* Designing resilient asynchronous event-driven pipelines (Regional S3 Presigned PUT → SQS/DLQ → Lambda → DynamoDB/SNS), securing static SPAs with **CloudFront OAC**, and monitoring with CloudWatch Custom Metrics & Alarms.
* Performing realistic cloud cost modeling, latency/memory tuning, and writing reproducible bilingual engineering documentation.

---

### Overall satisfaction and feedback

I am **satisfied** with the FCAJ internship. The guided sessions and hands-on labs helped me strengthen my AWS skills. The team project gave me a better understanding of the steps from architecture design to testing and cost monitoring.

* **What satisfied you the most during the internship?**

  Deploying an application on AWS helped me understand how the services work together. For example, I could use a job ID to follow an image from the S3 upload to the DynamoDB result and the SNS notification.
* **What could be improved for future FCAJ cohorts?**

  A short checklist covering account quotas and verification requirements before deployment would help teams plan their work with Lambda and CloudFront.
* **Would you recommend FCAJ to your friends? Why?**

  Yes. I would recommend FCAJ to students who want to learn AWS through practical exercises and apply what they learn to a project.
