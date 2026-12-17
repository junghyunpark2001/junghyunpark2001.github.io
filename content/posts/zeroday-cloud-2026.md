---
title: "ZeroDay.Cloud 2026: 4th Place with CompSec@SNU"
date: 2026-12-17
draft: false
---

We placed **4th overall** at [ZeroDay.Cloud 2026](https://www.zeroday.cloud/2026-competition) after demonstrating zero-day container escapes in both the **Ubuntu kernel** and **NVIDIA Container Toolkit** categories. Our team, **CompSec@SNU**, was represented by **Jaeyoung Chung and me**.

{{< figure src="/zeroday-cloud-stage.png" alt="Jaeyoung Chung and me at ZeroDay.Cloud 2026 in London" width="480" >}}

ZeroDay.Cloud 2026 was hosted by Wiz Research at Black Hat Europe in London on December 9–10, in partnership with AWS, Google Cloud, and Microsoft. Competitors searched for zero-days in core open-source software and had to demonstrate working exploits live against the competition environment. This year, 15 finalist teams competed in 24 live hacking sessions, demonstrating 12 confirmed zero-days.

A Linux container shares its kernel with the host. We found a bug in the Ubuntu kernel that let us escape the container and run code on the host. Our live demonstration earned us $20,000.

The NVIDIA Container Toolkit lets AI workloads use the host’s GPUs from inside a container. For this challenge, we used a bug in the NVIDIA GPU driver to escape the container during our live demo. We earned $40,000 for this entry, bringing our total to $60,000.

{{< figure src="/zeroday-cloud-2026-award.jpg" alt="CompSec@SNU's $60,000 prize check at ZeroDay.Cloud 2026" width="480" >}}

We discovered both vulnerabilities using an AI-powered automated vulnerability discovery system developed in our lab. The results demonstrate its ability to find practical security flaws in core software used across cloud and AI infrastructure.

All vulnerabilities demonstrated at ZeroDay.Cloud are shared with the affected vendors and project maintainers for fixes. We plan to publish technical details once patches are available and the responsible disclosure process is complete.

See the [official competition results](https://www.wiz.io/blog/zeroday-cloud-2026-hacking-competition-results) for more details.

Originally published on the [CompSec blog](https://compsec.snu.ac.kr/blog/zeroday-cloud-2026), co-authored with Jaeyoung Chung.
