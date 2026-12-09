---
layout: post
title: "Disaster Recovery, Post 09: Split-brain: the failure mode DR testing has to catch"
date: 2026-11-30
categories: [disaster-recovery]
tags: [sre, dr, databases, distributedsystems]
description: "Split-brain: what happens when both sides of a failover believe they're the primary, and why quorum matters."
image:
  path: /assets/images/posts/dr-split-brain/cover.jpg
  alt: "When both sides think they're in charge"
---

Of every failure mode in this series, split-brain is the one that scares experienced engineers the most, and the one newer teams have usually never heard of until it happens to them.

The setup: a primary and a standby, connected by a network link that briefly fails, not the database, the network between them. Each side loses contact with the other and, depending on the failover logic, each side can independently and reasonably conclude the other one is down and it should take over. Now you have two nodes, both accepting writes, both believing they're the source of truth, and no shared agreement about which one is right.

By the time the network heals and both sides notice each other again, the damage is already done. Two divergent histories of writes exist, and there's no clean way to merge them. Someone has to choose which one wins, and whichever one loses, loses real data that real users generated in good faith.

This is exactly why automatic failover, the thing that sounds like the responsible, mature setup, is more dangerous than it looks if it isn't built with this specifically in mind. A dumb automatic failover reacts to "I can't see the primary" without being able to distinguish between "the primary is actually down" and "the network between us is down." Those look identical from one side and require completely different responses.

Good implementations solve this with quorum, a third party or a majority vote that both sides have to check with before assuming they're allowed to become primary. It's more infrastructure, and it's the difference between a DR mechanism that protects you and one that quietly creates the exact incident it was built to prevent.

This is also, not coincidentally, exactly the kind of failure mode a real DR test surfaces and a document review never will. Nobody designs a split-brain scenario into a plan on paper. It shows up when you actually pull the network cable, on purpose, and watch what both sides decide to do.

Has your failover logic ever been tested against a network partition specifically, not just a full node failure?

---

*Part 9 of the Disaster Recovery series. Previously: [Point-in-time recovery: the insurance policy nobody reads the fine print on]({% post_url 2026-11-29-point-in-time-recovery %}).*
