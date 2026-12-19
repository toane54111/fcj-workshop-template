---
title: "Week 11 Worklog"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 objectives

I reviewed the deployment guide in the order a new participant would follow it, from cloning the repository to finding the results on AWS. My goal was to show where to look when an upload succeeds but the user sees no result.

### Daily worklog

| Day | Activities | Date | References |
| --- | --- | --- | --- |
| Saturday | **Learning about CloudOps.** At Cloud Mastery x FCAJ, I learned how a service can still respond while some requests slow down. For our workshop, this means checking the processing time and status of individual jobs as well as API availability. | 12 December 2026 | [Cloud Mastery x FCAJ](../../4-eventparticipated/4.2-event2/) · [Monitoring and testing](../../5-workshop/5.6-monitoring-testing/) |
| Monday | **Deployment checks.** I added `git lfs pull` and a check for the sizes of both ONNX files before the Docker build. Comparing the Lambda setup commands with the worker code also revealed a mismatch in the alert topic variable. I corrected the guide to use `SNS_ALERT_TOPIC_ARN`. | 14 December 2026 | [Git LFS](https://git-lfs.com/) · [Lambda and SQS](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html) |
| Monday | **Tracing a job.** Using the AWS Console screenshots my teammate provided, I matched the `job_id` in the `WildfireJobs` table with the S3 result folder and the SNS email. I compared two cases with U-Net as the primary model. EMSR239 produced an estimate of 1,187.90 ha and an alert email. EMSR214 yielded 7.34 ha, below the 10 ha threshold. | 14 December 2026 | [Section 5.6 tests](../../5-workshop/5.6-monitoring-testing/) · [Worker](https://github.com/toane54111/Wirefire_Detect/blob/main/aws-serverless-deploy/backend/worker/worker_handler.py) |
| Monday | **Tracing an invalid image.** I followed a three-band GeoTIFF from the `ValidationError` in the logs to the `FAILED` record in DynamoDB. I matched its S3 key to the message in the dead-letter queue (DLQ) and documented how to check the alarm history in CloudWatch. | 14 December 2026 | [SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) · [CloudWatch Logs](https://docs.aws.amazon.com/lambda/latest/dg/python-logging.html) |

### Week 11 outcomes

* I updated sections 5.3–5.6 in both Vietnamese and English, adding screenshots and captions to show what to check at each step.
* I learned to verify an alert in three stages. The `alert_triggered` field records the threshold decision. The `alert_sent` field records a successful publish to SNS. To confirm delivery, I matched the job ID against the message in the test inbox.
