---
layout: post
title: "Disaster Recovery, Post 12: Kubernetes multi-region: further than it looks on the architecture diagram"
date: 2026-12-03
categories: [disaster-recovery]
tags: [sre, dr, kubernetes, cloudnative]
description: "A second Kubernetes cluster isn't a ready one. Version drift, node pools and the discipline behind multi-region."
image:
  path: /assets/images/posts/dr-kubernetes-multi-region/cover.jpg
  alt: "A second cluster isn't a ready cluster"
---

On an architecture diagram, multi-region Kubernetes is one box, copied, with an arrow between them. In practice, that second box needs a lot more honesty applied to it before it deserves to be called ready.

A cluster that exists is not the same as a cluster that can absorb production traffic right now. A few gaps that tend to hide until the day they matter:

Node pools drift quietly. If the primary region's node pools get resized, retuned, or given new instance types over time and the DR region doesn't get the same care on the same cadence, the "identical" cluster is now a different shape than the one your capacity planning assumed.

Cluster version skew is normal and dangerous. Upgrades happen region by region, on their own schedule, and it's easy to end up with a DR cluster running a meaningfully older Kubernetes version than primary. That's fine, until an incident forces you to actually rely on it and something behaves differently than you tested.

Warm doesn't mean sized. A lot of DR clusters are technically running, with a handful of nodes, ready to scale up "when needed." Scaling up itself takes time, and cloud capacity for the instance types you want is not guaranteed to be instantly available in every region, especially during a wider regional event when everyone else is trying to do the same thing at once.

Autoscaling configuration is often untested under real failover load. HPA and cluster autoscaler settings tuned against your primary region's normal traffic patterns can behave very differently against a sudden full production load they've never actually seen.

None of this means multi-region Kubernetes doesn't work. It means the second cluster deserves the same operational discipline as the first: the same patch cadence, the same version, periodic real traffic tests, not just a health check that confirms the control plane is reachable.

The uncomfortable but useful exercise is picking a random Tuesday and asking, if primary disappeared right now, could this cluster genuinely take full production load in the next ten minutes. Most teams haven't asked that question honestly since the cluster was first built.

When did your DR cluster last actually take real production-level traffic, not a health check?

---

*Part 12 of the Disaster Recovery series. Previously: [DNS is where DR plans quietly die]({% post_url 2026-12-02-dns-quietly-dies %}).*
