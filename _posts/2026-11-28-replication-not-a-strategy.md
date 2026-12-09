---
layout: post
title: "Disaster Recovery, Post 07: Replication is not a DR strategy"
date: 2026-11-28
categories: [disaster-recovery]
tags: [sre, dr, databases, postgresql]
description: "Having a replica and being able to recover from it are two different claims. The gaps that show up the first time you promote one."
image:
  path: /assets/images/posts/dr-replication-not-a-strategy/cover.jpg
  alt: "Having a replica and being able to recover are two different claims"
---

"We have a replica" is one of the most reassuring sentences in engineering, and one of the least tested.

Replication answers a narrow question: is the data being copied somewhere else. It says nothing about whether that copy can actually become the source of truth cleanly, quickly, and without anyone finding out the hard way that something was missing.

A few gaps that show up constantly once someone actually tries to use the replica for real:

The replica has data, but not all the surrounding state. Sequences, triggers, extensions, permissions, connection routing, all the boring configuration that has to exist for an application to actually function against it, not just query it.

Lag becomes loss the moment you promote. Replication that's a few seconds behind looks perfect on a dashboard right up until the moment you promote it, and those few seconds are now permanently missing data, not a temporary delay.

Nobody has actually pointed the application at it. There's a real difference between "the database can become primary" and "every service that talks to that database knows how to find the new one, reconnect, and retry correctly." The second half is where most untested plans quietly fail.

The fix isn't more replication, it's a promotion drill. Actually failing over to the replica, on purpose, with the application pointed at it, and checking what breaks. Not a dry run in a spreadsheet, an actual cutover, ideally on a schedule, not just once when a new system launches.

The teams that do this regularly tend to find the same handful of issues the first few times: a hardcoded connection string somewhere, a permission that only exists on the primary, a background job that assumes it's always talking to the same host. None of these are hard to fix. All of them are invisible until you actually promote.

Replication is necessary. It has just never been sufficient on its own, and treating it as the finish line is how "we have backups" from the start of this series turns into "we have a replica" here. Same problem, one layer deeper.

Has your team ever actually promoted a replica in production on purpose, outside of a real incident, just to see what happens?

---

*Part 7 of the Disaster Recovery series. Previously: [DR patterns: active-active, active-passive, and warm standby]({% post_url 2026-11-27-dr-patterns %}).*
