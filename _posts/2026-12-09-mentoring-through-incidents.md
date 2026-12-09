---
layout: post
title: "Disaster Recovery, Post 18: Mentoring engineers through their first real incident"
date: 2026-12-09
categories: [disaster-recovery]
tags: [sre, dr, mentorship, engineeringleadership]
description: "Nobody is calm the first time. How to mentor engineers through their first real incident."
image:
  path: /assets/images/posts/dr-mentoring-through-incidents/cover.jpg
  alt: "Nobody is calm the first time, on purpose"
---

Everything in this series has been about systems: networks, data layers, pipelines, access. This last one is about the part that doesn't show up on any architecture diagram and still decides how well all of it actually gets executed under pressure: the people running it, especially the ones doing it for the first time.

A first real incident is a specific kind of stressful that no amount of documentation prepares someone for. The clock is real, the stakes feel enormous even when they're modest, and the instinct for a lot of engineers, especially strong ones, is to go quiet and try to solve it alone rather than admit they're unsure. That instinct is exactly the wrong one, and it's usually not their fault, it's what the culture around them trained them to do.

A few things that actually help, from having been on both sides of this:

Narrate your own thinking, especially when you're not sure. The most useful thing a senior engineer can model during an incident isn't confident certainty, it's calm reasoning through uncertainty out loud. It teaches far more than a clean, rehearsed answer ever could.

Separate "we need this fixed" from "you need to be the one who fixes it." Pulling someone in to observe, ask questions, and take small real actions under supervision builds the muscle without the full weight of ownership on their first attempt.

Debrief immediately, gently, and specifically. Not a generic "good job," and not a technical postmortem yet either. What did it feel like, what would you do differently, what wasn't clear in the moment. That conversation, right after, is where a lot of the actual learning gets locked in.

Normalize not knowing. The engineers who become genuinely good at this are the ones who got to say "I don't know what this is" out loud early in their career without it costing them anything. Teams where that costs you something quietly train people to hide uncertainty instead of surfacing it, which is precisely the opposite of what you want during an actual DR event.

This closes out the first arc of this series. Everything from RPO and RTO through game days and postmortems only works if the people running it were actually built up to handle it, not just handed a runbook and told good luck.

Who helped you stay calm during your first real incident, and what did they actually do or say?

---

*Part 18 of the Disaster Recovery series. Previously: [The postmortem is the DR investment, not the incident]({% post_url 2026-12-08-postmortem-is-the-investment %}).*
