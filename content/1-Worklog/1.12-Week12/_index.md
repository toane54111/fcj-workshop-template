---
title: "Week 12 Worklog"
date: 2026-12-19
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 objectives

I checked the measurements in my draft about ONNX on Lambda and reviewed the bilingual report. I wanted readers to see which timing came from the image processing code and which came from Lambda.

### Daily worklog

| Day | Activities | Date | References |
| --- | --- | --- | --- |
| Friday | **Reviewing the optimization.** I revisited how we split EMSR214 into 256 × 256 pixel tiles. Increasing the stride from 128 to 240 pixels and aligning the last tile with the image edge reduced the count from 81 to 25 per model. I also documented the changes to batch size and ONNX Runtime settings in the draft. | 18 December 2026 | [ONNX Runtime](https://onnxruntime.ai/docs/api/python/api_summary.html) · [Lambda REPORT](https://docs.aws.amazon.com/lambda/latest/dg/python-logging.html) |
| Friday | **Checking the demo.** I compared the API address in the web application served by CloudFront with the deployment guide. The `/health` endpoint returned `healthy`, and `/samples` returned five entries, including a three-band image for the failure test. I recorded these connectivity checks separately from the test that runs inference on a new image. | 18 December 2026 | [API Lambda](https://github.com/toane54111/Wirefire_Detect/blob/main/aws-serverless-deploy/backend/api/api_handler.py) · [Workshop 5.5](../../5-workshop/5.5-api-cloudfront-frontend/) |
| Friday | **Reviewing the submission.** I built the website locally with Hugo and checked internal links, screenshots and the cost estimate PDF in both languages. After comparing the FCAJ requirements with the architecture diagram, I gave each AWS service a clear role in a dedicated section of `summary.md`. | 18 December 2026 | [FCAJ Submission](https://hcm-rules.awsfcaj.com/instructions/fcaj-submission) · [FCAJ Worklog](https://hcm-rules.awsfcaj.com/scoring/attentions) |
| Saturday | **The Software Factory and final review.** I attended a talk about engineers’ responsibility when working with AI. During the report review, I checked the event notes against the photos and separated test-set model quality from Lambda processing times. | 19 December 2026 | [The Software Factory](../../4-eventparticipated/4.3-event3/) · [Evaluation results](https://github.com/toane54111/Wirefire_Detect/blob/main/ket_qua_danh_gia_tong_hop/ket_qua_so.txt) |

### Week 12 outcomes

* For the reference run on EMSR214, the image processing code recorded **31.61 seconds** and Lambda reported **32.39 seconds** for the invocation. I explained the difference in my draft.
* Both versions of the workshop use the same 47 images. I checked the links in the Hugo build, including the three event pages and their check-in photos.
