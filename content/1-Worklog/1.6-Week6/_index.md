---
title: "Week 6 Worklog"
date: 2026-11-10
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

* Understand the internals of high-performance NoSQL databases (**Amazon DynamoDB**), distributed in-memory caching (**Amazon ElastiCache for Redis**), and analytical **Data Warehouses (Amazon Redshift)**.
* Evaluate graduation workshop feasibility and select an AWS architecture for the Sentinel-2 wildfire detection project against official FCAJ guidelines.

### Daily Worklog

| Day | Activities | Date | References |
| --- | --- | --- | --- |
| Tuesday | - Completed theory, architecture walkthrough, and lab concepts for Workshop `000060` (**Working with Amazon DynamoDB**): Partition Keys, Sort Keys, distributed hashing, partition splitting, and **GSI** trade-offs compared with traditional RDBMS. <br> - Completed Workshop `000061` (**Amazon ElastiCache for Redis**) and studied **Data Warehouse (Amazon Redshift)** analytics: contrasting sub-millisecond in-memory caching vs persistent NoSQL access patterns and columnar OLAP storage. <br> - Scoped and evaluated the graduation workshop topic (**Wildfire Burned Area Detection on 12-band Sentinel-2 Imagery** combining U-Net, UPerNet, and a traditional baseline) against `hcm-rules.awsfcaj.com` criteria, examining model/image storage requirements and expected AWS costs. | 10 November 2026 | [Amazon DynamoDB (000060)](https://000060.awsfcaj.com/vi/) · [Amazon ElastiCache for Redis (000061)](https://000061.awsfcaj.com/vi/) · [FCAJ Workshop Guidelines](https://hcm-rules.awsfcaj.com/) |

### Week 6 Achievements

* Built solid intuition on DynamoDB partitioning/GSI indexing, Redis caching patterns, and Redshift columnar analytics for cloud architecture design.
* Validated the Sentinel-2 wildfire detection project as a practical, cost-efficient AWS graduation workshop candidate.
