---
layout: post
title: "Disaster Recovery, Post 05: Why the data layer is the part that actually breaks DR"
date: 2026-11-26
categories: [disaster-recovery]
tags: [sre, dr, databases, dataengineering]
description: "Stateless services fail over in minutes. The data layer remembers everything, which is why it usually owns most of your recovery time."
image:
  path: /assets/images/posts/dr-data-layer-breaks-dr/cover.jpg
  alt: "Stateless fails over in minutes. State doesn't."
---

Every domain in this series so far, network, DNS, Kubernetes, CI/CD, has one thing in common: none of them remember anything. Restart them in a new region and they come up clean, because there's nothing to reconcile.

The data layer is the opposite. It remembers everything, and that's precisely the problem. A database doesn't just need to "come back up." It needs to come back up with the right data, in the right order, consistent with whatever the application layer believes happened.

This is why, in almost every real DR exercise I've been part of or heard about from peers, the data layer ends up owning the majority of the actual recovery time. Not because databases are badly engineered. Because the problem itself is harder. Compute is stateless and disposable. Data is neither.

A few reasons this specifically bites teams that haven't dealt with it before:

Replication lag is invisible until you need it not to be. A replica that's a few seconds behind looks perfectly healthy on every dashboard, right up until it's the thing you're failing over to and those few seconds turn into lost transactions.

Promotion is a decision, not a button. Something, or someone, has to decide the standby is now the source of truth, and that decision has real consequences if it's wrong or made twice.

Consistency doesn't travel for free. Multi-region setups have to choose, explicitly or by accident, how much consistency they're willing to trade for availability, and most teams never actually make that choice on purpose.

None of this means the data layer can't be made resilient. It absolutely can. It means the resilience has to be designed in deliberately, tested on its own, and never assumed to inherit from how well the rest of the stack fails over.

This is where the series is heading for the next few posts: replication, point-in-time recovery, split-brain, and how a major-version migration gets done without an outage window. All of it in service of the same question, what actually happens to your data the moment a region disappears.

What's the part of your data layer's DR story you're least confident would actually hold up?

---

*Part 5 of the Disaster Recovery series. Previously: [Maintenance windows are a DR skill, not a scheduling problem]({% post_url 2026-11-25-maintenance-windows %}).*
