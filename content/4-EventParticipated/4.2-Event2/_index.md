---
title: "Event 2 · Cloud Mastery x FCAJ: Practical CloudOps"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

### 1. Attendance Information

| Field | Details |
| :--- | :--- |
| **Event** | Cloud Mastery x FCAJ — Practical CloudOps Workshop |
| **Organizers** | FPT University & First Cloud AI Journey (FCAJ) |
| **Date & Time** | Saturday, December 12, 2026 · 09:00 – 12:00 |
| **Venue** | 26th Floor, Bitexco Financial Tower, Ho Chi Minh City, Vietnam |
| **Role** | Attendee |

---

### 2. What I Learned About CloudOps

On personal projects, I usually focus on getting the application to run. The four sessions with speakers from NAB, LPC, Styl Solutions, and the FCAJ community gave me a better idea of how **CloudOps** teams keep production systems secure and reliable when things go wrong.

* **Integrating security early and shipping without downtime (Shift-Left & Safe Release):** In smaller student projects, security scans and rollout strategies are often treated as afterthoughts. Hearing how enterprise teams run automated vulnerability scanning (such as Snyk) right during development and pair **Rolling, Blue/Green, and Canary** deployments with **Feature Flags** clarified how real teams ship changes safely without disrupting users.
* **Automating operational toil through Build – Break – Heal:** Manual ticket-driven infrastructure operations do not scale. Learning how self-service developer portals (**Backstage** with ephemeral PR environments), controlled fault testing (**Chaos Engineering with AWS FIS**), and automated remediation loops (**Agentic Ops**) fit together provided a much clearer roadmap for modern CloudOps.
* Most of my AWS networking labs involved a single VPC. The banking example helped me see why **VPC peering** is a simple, cost-effective option for a few connections. With many VPCs, **AWS Transit Gateway** can centralize routing, and an **inspection VPC** can help teams inspect traffic in one place. For connectivity to an on-premises network, teams can use **AWS Site-to-Site VPN** or **AWS Direct Connect**.
* When I read the host’s recap, the section on **Multi-AZ resilience and gray failures** stood out to me again. A service can still respond slowly or fail on only some requests, even in a Multi-AZ deployment. I learned more about **RTO/RPO/SLO**, **static stability**, and how **ARC zonal shift** can move traffic away from an affected Availability Zone.
* **Collaborative review through the live Boss quiz:** Wrapping up the morning with the interactive `CHAOS-GREMLIN` boss battle built by the FCAJ team kept energy high and immediately reinforced tricky CloudOps and AWS networking concepts rather than leaving them as passive lecture notes.

---

### 3. Key Takeaways & Future Application

I want to put three lessons into practice on my smaller AWS projects.

1. **Check security early.** I plan to include dependency scans and automated tests in my development workflow and have a rollback plan ready in case a release goes wrong.
2. **Design around realistic partial failures.** Always evaluate how an architecture behaves under degraded latency or partial zonal trouble — not just binary up/down states — by isolating failures, decoupling components, and surfacing alerts quickly.
3. **Match architecture complexity to real scale.** Understanding the concrete cost and security trade-offs behind services (such as VPC Peering vs. Transit Gateway) helps avoid over-engineering small projects while knowing how to scale cleanly in enterprise environments.

---

### 4. Check-in Photo

![Check-in photo at Cloud Mastery x FCAJ CloudOps at Bitexco on December 12, 2026](/images/4-EventParticipated/event2_checkin.jpg)
