---
layout: post
title: "Disaster Recovery, Post 02: The cast of characters behind surviving a region loss"
date: 2026-11-23
categories: [disaster-recovery]
tags: [sre, dr, kubernetes, cloudinfrastructure]
description: "A region failover is never one thing failing. The cast of network, DNS, data, Kubernetes, CI/CD, NAT and testing that has to work together."
image:
  path: /assets/images/posts/dr-cast-of-characters/cover.jpg
  alt: "Surviving a region loss takes more than one hero"
---

A region failover is never one thing failing.

It's six or seven things, all working at once. Most teams have only ever tested one of them.

Here's the cast, in the order people usually forget them.

Network. Can traffic even reach the other region. Peering, routing, VPNs. Invisible until it isn't.

DNS. Failover can succeed and users still can't find you. TTLs, caching, propagation delay. This one quietly kills more failovers than people expect.

The data layer. The hardest one. Everything else can come up in minutes. State takes real engineering, and this series is about to spend several posts here.

Kubernetes, or whatever runs your compute. A second cluster existing is not the same as a second cluster that's ready. Right node pools, right version, warmed up, today.

CI/CD. Can you ship a hotfix to the DR region on day one of an incident? A lot of teams find out the answer is no, mid-incident.

NAT gateways and egress. Nobody diagrams this one. It's the reason outbound calls to a payment provider start failing in the region that's supposedly "up."

Testing. Not a separate item. The thing that proves the other six aren't just claims.

Most orgs have real depth in one or two of these. Real blind spots in the rest. That's normal, and it's exactly why each one deserves to be understood on its own, not lumped together as "DR" like it's a single skill.

An architecture diagram with six boxes on it is not six things that have been tested. It's six things somebody hopes will work.

I'm going domain by domain from here, starting with the data layer, since it decides most of your actual recovery time.

Which of these would your team admit is the weakest link, honestly, not the one that looks best in the diagram?

---

*Part 2 of the Disaster Recovery series. Previously: [What DR actually means (RPO and RTO, plainly)]({% post_url 2026-09-11-what-dr-actually-means-rpo-rto %}).*
