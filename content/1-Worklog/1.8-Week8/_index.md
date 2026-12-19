---
title: "Week 8 Worklog"
date: 2026-11-26
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

* Finalize the event-driven architecture for **Serverless Wildfire Mapping and Alerts on AWS** to map burn scars in Sentinel-2 imagery and send alerts based on estimated area.
* Complete Phase 1 (local packaging): export PyTorch models to PyTorch-free ONNX, implement backend Lambda handlers, and pass end-to-end local smoke tests.

### Daily Worklog

| Day | Activities | Date | References |
| --- | --- | --- | --- |
| Thursday | - Audited FCAJ grading criteria (`hcm-rules.awsfcaj.com`) and structured a 5-phase implementation plan for the `ap-southeast-1` **Serverless Event-Driven** architecture (CloudFront OAC, S3, API Gateway HTTP API, SQS/DLQ, Lambda Container, DynamoDB, SNS, CloudWatch, IAM). <br> - Completed **Phase 1 — Local Packaging & Verification**: <br> &emsp; + Exported PyTorch **U-Net (31.04M)** and **UPerNet ResNet50 (37.31M)** checkpoints into single-file **ONNX** models (`export_onnx.py`), achieving **100%** pixel-level agreement on EMSR239 with the same tiling as the PyTorch run. <br> &emsp; + Implemented PyTorch-free geospatial inference (`inference_core.py` supporting U-Net ONNX, UPerNet ONNX, and Baseline V3 NBR/NDWI with latitude-adjusted area estimation), plus `worker_handler.py` and `api_handler.py`. <br> &emsp; + Prepared Copernicus EMS sample GeoTIFFs (4 valid 12-band scenes + 1 invalid 3-band GeoTIFF for validation/DLQ testing) and passed all mocked AWS tests in `local_smoke_test.py`. | 26 November 2026 | [AWS Lambda Container Images](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html) · [ONNX Runtime Documentation](https://onnxruntime.ai/docs/) · [S3 Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |

### Week 8 Achievements

* I moved inference to ONNX Runtime. With identical tiling on EMSR239, the masks matched the corresponding PyTorch outputs.
* Delivered verified API/Worker code, 3-layer GeoTIFF validation, and automated smoke tests ready for containerization and AWS deployment.
