---
layout: post
title: "Disaster Recovery, Post 14: NAT gateways, egress, and the quiet single point of failure"
date: 2026-12-05
categories: [disaster-recovery]
tags: [sre, dr, networkengineering, cloudinfrastructure]
description: "NAT gateways and egress: the unglamorous single point of failure nobody diagrams until it's the reason failover didn't work."
image:
  path: /assets/images/posts/dr-nat-gateways/cover.jpg
  alt: "Nobody diagrams the exit until it's the reason nothing works"
---

Ask most engineers to draw their region's architecture from memory and you'll get compute, databases, load balancers, DNS, all confidently sketched. Ask them to draw the NAT gateway and egress path and you'll usually get a pause.

That gap between "diagrammed" and "not diagrammed" tends to map exactly to "well understood" and "quietly load-bearing." NAT gateways sit in the unglamorous part of the network, they just let outbound traffic leave, and because they're rarely the star of any architecture conversation, they're also rarely stress-tested as part of a DR plan.

A few ways this becomes the actual bottleneck during a failover:

Capacity limits are real and easy to forget. NAT gateways have connection and bandwidth limits per unit. A DR region sized for light background traffic can hit those limits the moment it suddenly takes full production load, and the failure mode looks like random timeouts to third-party APIs, not an obvious "NAT is the problem" signal.

Everything egress-dependent is a hidden coupling. Payment providers, external APIs, SaaS integrations, license servers, all of it depends on outbound connectivity working cleanly through this one path. If it's undersized or misconfigured in the DR region, services can be technically "up" and still fail in ways that look unrelated to networking at all.

It's a single point of failure by default in a lot of setups. Depending on the architecture, there can be one NAT gateway per availability zone, or fewer, and losing it takes down egress for everything behind it, even if compute and the data layer are both perfectly healthy.

None of this requires exotic engineering to fix. It requires putting NAT and egress capacity on the same checklist as compute and database sizing when a DR region gets built, and testing actual egress-dependent traffic during a failover drill, not just checking that pods can start.

The pattern across this whole series keeps repeating in different forms: the things that get diagrammed get tested, and the things that don't, don't. NAT gateways are one of the clearest examples of infrastructure that's completely mundane until the day it's the entire incident.

When your team last ran a failover test, was NAT/egress capacity actually part of what got checked, or assumed fine?

---

*Part 14 of the Disaster Recovery series. Previously: [CI/CD is part of your DR plan, not separate from it]({% post_url 2026-12-04-cicd-is-part-of-dr %}).*
