---
layout: post
title: "Disaster Recovery, Post 08: Point-in-time recovery: the insurance policy nobody reads the fine print on"
date: 2026-11-29
categories: [disaster-recovery]
tags: [sre, dr, databases, postgresql]
description: "PITR only covers what's inside the retention window. The fine print most teams read during the incident instead of before."
image:
  path: /assets/images/posts/dr-point-in-time-recovery/cover.jpg
  alt: "PITR only covers what's inside the window"
---

Point-in-time recovery gets sold, internally, as the safety net that makes almost any mistake reversible. Drop a table by accident, corrupt some rows, ship a bad migration, just roll back to two minutes before it happened. In theory, that's exactly what it does.

In practice, PITR has fine print, and most teams find out what's in it during the incident instead of before.

The retention window is a business decision disguised as a technical setting. If your window is three days and the corruption isn't noticed for five, the insurance policy has already expired. Silent data corruption is the classic case: something subtly wrong ships, nobody notices because nothing crashes, and by the time a report looks off, the clean point in time you needed is gone.

Restore time isn't the same as retention. Being inside the window tells you the data exists somewhere. It doesn't tell you how long replaying logs up to that exact second actually takes at your data volume, and that number tends to surprise people the first time they measure it for real instead of assuming it.

Point-in-time is a moment, not a transaction boundary. Recovering to "2:14:07" can land you mid-transaction, referencing rows that technically didn't finish being written together. Applications built assuming perfectly consistent recovery points get an unpleasant surprise here.

None of this is an argument against PITR. It's one of the better tools available, and every serious data layer should have it. It's an argument for actually testing a restore against your real retention window and your real data volume, on purpose, before you need to trust it. That single exercise usually reveals the actual number that matters, not the setting in a config file, but how long a real restore takes and how far back you can genuinely go before the safety net has holes in it.

Insurance you've never filed a claim against isn't insurance you understand. It's a guess with a reassuring name.

When did your team last actually time a restore from your PITR window, start to finish, instead of trusting the setting?

---

*Part 8 of the Disaster Recovery series. Previously: [Replication is not a DR strategy]({% post_url 2026-11-28-replication-not-a-strategy %}).*
