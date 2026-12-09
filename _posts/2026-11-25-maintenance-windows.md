---
layout: post
title: "Disaster Recovery, Post 04: Maintenance windows are a DR skill, not a scheduling problem"
date: 2026-11-25
categories: [disaster-recovery]
tags: [sre, dr, platformengineering]
description: "Shrinking a planned maintenance window is the same engineering as shrinking an unplanned outage, and a good way to practice for one."
image:
  path: /assets/images/posts/dr-maintenance-windows/cover.jpg
  alt: "Planned downtime and unplanned downtime are the same muscle"
---

Most teams treat maintenance windows as a calendar problem: pick a quiet hour, send the notice, do the work, close it out. Reasonable, and also a missed opportunity.

Shrinking a planned maintenance window is the exact same engineering as shrinking an unplanned outage. Both are really the same question: how much can you change safely, how fast, with the least user impact. If you can't get a patch or an upgrade done in a tight, predictable window with everyone awake and prepared, you have very little chance of hitting a good RTO during an actual incident, when nobody is prepared and the clock started without asking permission.

The teams that are genuinely good at DR tend to be obsessive about this in a way that looks unrelated at first. They treat every routine patch cycle, every upgrade, every planned failover test as practice for the real thing. Rollout sequencing, health checks between steps, a clear rollback point, a way to abort cleanly halfway through. All of that is DR muscle, just exercised on a schedule instead of under fire.

There's a second benefit that's easy to underestimate: a short, boring, predictable maintenance window is a trust signal. To the business, to your users, and honestly to your own team. When people believe patching "just works," they stop treating every upgrade as a small crisis, and that calm is exactly what you want available during the actual crisis.

The inverse is also true, and worth saying plainly. If your maintenance windows regularly run long, need a manual save, or require someone senior standing by just in case, that's not a scheduling inconvenience. That's your real, current DR maturity, showing itself in a lower-stakes setting where it's cheaper to notice.

Next in the series: we start on the data layer specifically, since it's usually the part of both planned and unplanned downtime that takes the longest.

How long is your last planned maintenance window compared to a year ago, and did that change happen on purpose or by accident?

---

*Part 4 of the Disaster Recovery series. Previously: [The DR lie everyone tells themselves]({% post_url 2026-11-24-the-dr-lie %}).*
