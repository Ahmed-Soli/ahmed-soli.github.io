---
layout: post
title: "Disaster Recovery, Post 10: Zero-downtime major-version migrations: the pattern, not the postmortem"
date: 2026-12-01
categories: [disaster-recovery]
tags: [sre, dr, databases, postgresql]
description: "How a major-version data layer migration gets done without an outage window, using the same muscle as a DR promotion drill."
image:
  path: /assets/images/posts/dr-zero-downtime-migrations/cover.jpg
  alt: "Upgrading the engine without stopping the car"
---

Major-version upgrades on a data layer have a reputation, and it's mostly deserved: risky, disruptive, usually scheduled for 3am with everyone hoping nothing goes wrong. It doesn't have to be that way, and the pattern that gets you out of that trap is closer to the replication and promotion posts earlier in this series than most people expect.

The shape of it: bring up the new major version as a replica of the old one, let it catch up fully, verify it's actually healthy under real read traffic, then cut writes over the same way you'd cut over during a planned failover. The upgrade stops being a special, terrifying event and becomes a rehearsed operation you already know how to do, because it's the same muscle as a DR promotion drill.

A few things that make the difference between this working cleanly and becoming its own incident:

Application compatibility gets checked before cutover, not during. Deprecated features, changed defaults, subtly different query planner behavior. All of it needs to be verified against the new version while the old one is still fully serving traffic and nobody's under pressure.

Read traffic goes to the new version first. Before a single write depends on it, real production reads should be hitting it, ideally for long enough to catch anything that only shows up under real load, not synthetic tests.

The cutover itself should be boring. If promoting the new version is a novel, one-off procedure invented for this migration, that's a sign the org hasn't been practicing promotions regularly. If it's the same drill as every other failover test, it's just another Tuesday with better documentation.

Rollback has to be real, not theoretical. Which means keeping the old version viable and in sync for a defined window after cutover, not deleting it the moment the new one looks fine.

None of this makes a major-version migration effortless. It makes it boring, which is the actual goal. The teams that dread these upgrades are usually the same teams that have never practiced a clean promotion outside of this one high-stakes moment. The ones that treat it as just another drill tend to walk away from it without a postmortem, which is exactly the point.

That closes out the data-layer arc. Next: the domains around it, starting with DNS, and why it quietly kills more failovers than people expect.

Has your team ever done a major-version data migration with genuinely zero downtime, and if so, what made that possible?

---

*Part 10 of the Disaster Recovery series. Previously: [Split-brain: the failure mode DR testing has to catch]({% post_url 2026-11-30-split-brain %}).*
