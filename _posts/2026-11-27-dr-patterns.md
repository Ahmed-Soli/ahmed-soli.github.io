---
layout: post
title: "Disaster Recovery, Post 06: DR patterns: active-active, active-passive, and warm standby"
date: 2026-11-27
categories: [disaster-recovery]
tags: [sre, dr, databases, architecture]
description: "Active-active, active-passive and warm standby: three patterns, three bills, and why picking one everywhere is the usual mistake."
image:
  path: /assets/images/posts/dr-dr-patterns/cover.jpg
  alt: "Three ways to be ready, and three different bills"
---

Teased this in an earlier post and got a few questions about it, so here's the fuller answer: the three patterns most data layers end up choosing between, and why "just do active-active" is usually the wrong default.

Active-active. Every region accepts writes, all the time. The best possible RTO, close to zero, because there's nothing to fail over to, it's already live. The cost is real: you now have to solve distributed consistency, conflict resolution, and usually accept some constraints on your data model that wouldn't exist in a single-writer world. Fantastic for the systems that truly need it. Expensive and often unnecessary for the ones that don't.

Active-passive. One region takes all the writes, a second stays synced and ready to take over. Simpler to reason about, cheaper to run, and the RTO is however long promotion and cutover actually take, which is the part most teams underestimate until they've tested it. This is the right default for a large majority of systems.

Warm standby. A step down from active-passive in cost, and a step up in RTO. Infrastructure exists in the second region, but it isn't fully sized or fully synced in real time. You accept a longer recovery window to avoid paying for capacity that mostly sits idle. Often the right call for systems that matter, but don't need to survive a region loss in minutes.

The mistake I see most often isn't picking the wrong pattern, it's picking one pattern and applying it everywhere. Your core ledger and your internal admin dashboard do not deserve the same RTO, and pricing them identically means either overspending badly on the dashboard or underprotecting the ledger. The actual skill here is triage: knowing which systems justify active-active's cost, which are fine on active-passive, and which can genuinely live with warm standby or nothing at all.

That triage conversation is worth having explicitly, in writing, system by system. Most orgs have never had it. They've just inherited whatever pattern got set up first and never revisited it.

Next: replication, and why having a replica is not the same thing as being able to recover from one.

If you had to sort your top five systems into these three buckets right now, could you do it without a meeting?

---

*Part 6 of the Disaster Recovery series. Previously: [Why the data layer is the part that actually breaks DR]({% post_url 2026-11-26-data-layer-breaks-dr %}).*
