---
layout: post
title: "Disaster Recovery, Post 11: DNS is where DR plans quietly die"
date: 2026-12-02
categories: [disaster-recovery]
tags: [sre, dr, dns, networkengineering]
description: "The failover worked and nobody could reach the service. How DNS caching and TTLs quietly turn a clean failover into a long outage."
image:
  path: /assets/images/posts/dr-dns-quietly-dies/cover.jpg
  alt: "The failover worked. Nobody could find it."
---

Somewhere in almost every DR postmortem, there's a line that reads something like: the failover completed successfully, but users couldn't reach the service for another twenty to forty minutes. That gap is almost always DNS, and it's almost always avoidable.

The failure isn't usually DNS breaking. It's DNS working exactly as designed, which turns out to be the problem. A record with a high TTL gets cached everywhere, resolvers, ISPs, client libraries, and updating the record at the moment of failover doesn't instantly update every cache holding the old answer. Everything downstream of your control keeps confidently sending traffic to a region that's gone.

A few specific ways this bites teams that haven't planned for it:

TTLs set for normal operation, not failover. A perfectly reasonable TTL for day-to-day traffic can be a disaster during an incident, because nobody thought to ask what it should be when a fast cutover actually matters.

Client-side caching outlives the TTL anyway. Some libraries and platforms cache DNS answers longer than the TTL says, or don't respect it cleanly at all. Your infrastructure can be fully failed over and technically correct while a meaningful chunk of traffic still can't find it.

Health-check-based failover has its own lag. Even a well-configured DNS failover service still needs to detect the failure, which takes time, then propagate the change, which takes more time. Neither of those is instant, and stacking them is usually where the real twenty-plus minutes comes from.

The fix isn't a single setting, it's treating DNS as part of the DR test, not an assumption sitting underneath it. Lower TTLs deliberately for anything expected to fail over. Test actual propagation time during a real drill, not in theory. Know, specifically, how your failover mechanism detects a bad region and how long that detection genuinely takes, because that number is usually larger than whoever wrote the runbook assumed.

Everything else in this series can fail over cleanly and still lose you the better part of an hour if DNS wasn't planned for the same event.

Have you ever measured the real end-to-end time from "primary is down" to "DNS actually stopped sending traffic there," not the number in the runbook?

---

*Part 11 of the Disaster Recovery series. Previously: [Zero-downtime major-version migrations: the pattern, not the postmortem]({% post_url 2026-12-01-zero-downtime-migrations %}).*
