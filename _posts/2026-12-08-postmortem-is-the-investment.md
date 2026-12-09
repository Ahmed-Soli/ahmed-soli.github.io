---
layout: post
title: "Disaster Recovery, Post 17: The postmortem is the DR investment, not the incident"
date: 2026-12-08
categories: [disaster-recovery]
tags: [sre, dr, postmortems, incidentresponse]
description: "The ROI of DR work shows up in the second incident, not the first, and the postmortem is where it's earned."
image:
  path: /assets/images/posts/dr-postmortem-is-the-investment/cover.jpg
  alt: "The ROI shows up the second time, not the first"
---

There's a strange expectation a lot of organizations carry into their first serious incident: that the incident itself is where the value gets extracted. It isn't. The incident is the expensive part. The postmortem is where you actually get paid back for having gone through it.

A postmortem that's worth writing has a specific job: turning a bad day into a permanent change, not a story everyone nods along to and then forgets. A few things separate the postmortems that actually do this from the ones that don't:

It's blameless, genuinely, not just in the opening paragraph. The moment a postmortem starts assigning fault to a person instead of a system, people stop being honest in the next one, and the whole exercise quietly loses its value going forward.

It asks why the system allowed the mistake, not just what the mistake was. Every domain in this series has examples: a hardcoded connection string, an untested promotion path, a NAT gateway sized for the wrong traffic. The interesting question is never "who typed that," it's "why was it possible for that to matter this much."

The action items get real owners and real dates, and someone actually checks later. A list of good intentions with nobody assigned is a list that quietly disappears the moment the next sprint starts.

It gets read by people who weren't in the incident. The teams that improve fastest treat postmortems as shared institutional memory, not paperwork for the people who were already there. A well-written one teaches the next engineer something they'd otherwise have to learn the hard way.

The pattern across every post in this series has been some version of: untested assumptions are where DR quietly fails. The postmortem is the mechanism that turns "we found out the hard way" into "we fixed it before it mattered to anyone else." Skip that step, or do it badly, and you've paid the full cost of the incident without collecting any of the return.

The second incident is always cheaper than the first, if the first one's postmortem actually did its job. That's the whole economic case for taking them seriously.

What's a postmortem finding from your team that actually changed something, not just got documented?

---

*Part 17 of the Disaster Recovery series. Previously: [Game days: the only honest way to know your DR works]({% post_url 2026-12-07-game-days %}).*
