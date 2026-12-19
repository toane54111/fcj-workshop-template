---
title: "Week 7 Worklog"
date: 2026-11-20
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives

* Understand global content delivery via **Amazon S3 + Amazon CloudFront (CDN & Edge)**, enterprise identity with **AWS Managed Microsoft AD**, and automated posture checks with **AWS Service Screener v2**.
* Master asynchronous decoupling services (**Amazon SQS, Amazon SNS, Kinesis/EventBridge**) and practice end-to-end system architecture design.

### Daily Worklog

| Day | Activities | Date | References |
| --- | --- | --- | --- |
| Friday | - Studied Workshop `000094` (**Amazon S3 + CloudFront**): cache invalidation behavior on object updates, Edge Locations vs Regional Origins, and integrating Edge delivery with backend caching. <br> - Studied Workshop `000095` (**AWS Managed Microsoft AD / Directory Service**) and Workshop `000101` (**AWS Service Screener v2** — automated AWS Well-Architected checks). <br> - Studied asynchronous decoupling and event routing services (**Amazon SQS, Amazon SNS, Kinesis/EventBridge**) alongside AWS storage tiers. <br> - Completed a **6-layer system architecture design exercise** (*V-Ticket* high-concurrency concert ticketing scenario in `ap-southeast-1` using Route 53, CloudFront + WAF, S3, SQS, Redis, DynamoDB, RDS Multi-AZ) and solved a **20-question English AWS Solutions Architect practice quiz** with detailed rationales. | 20 November 2026 | [S3 & CloudFront (000094)](https://000094.awsfcaj.com/vi/) · [Managed Microsoft AD (000095)](https://000095.awsfcaj.com/vi/) · [Service Screener v2 (000101)](https://000101.awsfcaj.com/vi/) · [Amazon SQS Developer Guide](https://docs.aws.amazon.com/sqs/) |

### Week 7 Achievements

* Clarified Edge (CloudFront) vs Regional (Redis/DynamoDB/RDS) responsibilities and asynchronous decoupling design using SQS and SNS.
* Applied multi-service AWS architecture patterns to design a high-traffic resilient web platform and validated core concepts via practice testing.
