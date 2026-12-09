---
layout: post
title: "Disaster Recovery, Post 13: CI/CD is part of your DR plan, not separate from it"
date: 2026-12-04
categories: [disaster-recovery]
tags: [sre, dr, cicd, devops]
description: "Can you ship a hotfix to your DR region on day one of an incident? Why CI/CD belongs in the DR plan."
image:
  path: /assets/images/posts/dr-cicd-is-part-of-dr/cover.jpg
  alt: "Can you ship a hotfix to the region that's on fire?"
---

A question that's simple to ask and uncomfortable for a lot of teams to answer honestly: on day one of an incident, in the region you just failed over to, can you actually ship a hotfix?

It's easy to assume yes, because the pipeline "deploys everywhere." In practice, a surprising number of CI/CD setups have a quiet, unexamined assumption baked in that primary is where deploys happen, and DR is where they land as a side effect of replication, not somewhere the pipeline was ever asked to target directly.

A few specific ways this shows up:

Deploy targets are hardcoded to primary. The pipeline builds an artifact and pushes it to one region's registry, one region's cluster, one region's config. Retargeting it to deploy directly to the DR region under pressure, for the first time, during an incident, is not a good moment to discover it needs new credentials, new endpoints, or manual steps nobody's automated.

Secrets and config don't travel identically. If your DR region's secrets management, environment config, or feature flags are set up slightly differently, even for good reasons, a build that deploys cleanly to primary can fail in ways that are hard to debug for a region-specific reason nobody expected.

Approval gates assume normal operating conditions. A pipeline that requires a specific person's sign-off, or a specific Slack channel's approval, or a change-management ticket, is describing a process built for calm Tuesdays. During an actual region failure, that same gate can become the reason a critical fix sits unshipped for an hour.

The fix is the same one that shows up throughout this series: test it on purpose, before you need it. Actually run a deploy targeting the DR region, outside of an incident, and see what breaks. Usually it's a handful of assumptions, not a fundamental redesign, but they're invisible until someone tries.

CI/CD tends to get treated as infrastructure that supports the business, separate from infrastructure that needs to survive a disaster. It's the same system. If it can't reach the region you just failed over to, your recovery is capped at whatever was already deployed there before the incident started, forever, until someone manually intervenes.

Has your pipeline ever actually deployed to your DR region on purpose, outside of a real incident?

---

*Part 13 of the Disaster Recovery series. Previously: [Kubernetes multi-region: further than it looks on the architecture diagram]({% post_url 2026-12-03-kubernetes-multi-region %}).*
