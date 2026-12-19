---
title: "Technical blogs"
date: 2026-12-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

### Lessons from deploying the wildfire detection system on AWS

These three articles cover issues we encountered while deploying the workshop, from processing satellite imagery on Lambda to uploading files to S3 and estimating costs. Each article includes a diagram of the relevant components.

* Project team members are **Trần Quang Toản** and **Trần Văn Tưởng**.
* **Reference Repository:** [Wirefire_Detect / aws-serverless-deploy](https://github.com/toane54111/Wirefire_Detect/tree/main/aws-serverless-deploy)

### Posts in AWS Study Group

* [Post by Trần Quang Toản](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375215703243388/)
* Posts by Trần Văn Tưởng · [Post 1](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375318319899793/) · [Post 2](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375213479910277/)

---

### Articles

1. **[Running ONNX on AWS Lambda, from 113.5 to 31.6 seconds for one satellite scene](3.1-blog1/)**
   * On EMSR214, the number of tiles per model fell from 81 to 25. The article explains how we changed tiling, batch size and ONNX Runtime settings.
2. **[Direct GeoTIFF uploads to S3 and frontend delivery through CloudFront](3.2-blog2/)**
   * The browser uploads directly to S3 through a presigned PUT. API Gateway handles metadata and CloudFront uses OAC to serve the frontend from a private bucket.
3. **[The cost of processing 100 scenes per month and five AWS deployment lessons](3.3-blog3/)**
   * We estimated USD 3.20 for 100 scenes per month. The article explains how we limit concurrency, manage data retention and monitor the budget.
