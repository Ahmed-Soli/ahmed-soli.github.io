---
layout: post
title: "Disaster Recovery, Post 15: The security stack has its own DR problem"
date: 2026-12-06
categories: [disaster-recovery]
tags: [sre, dr, securityengineering]
description: "Access, secrets and audit trails have to survive a region loss too, not just the application."
image:
  path: /assets/images/posts/dr-security-stack-dr-problem/cover.jpg
  alt: "Access has to survive the disaster too"
---

Everything in this series so far has assumed that once your app and your data are back, the incident is basically over. There's a category of infrastructure that quietly has to fail over too, and it rarely gets planned for with the same rigor: access.

Secrets management is the clearest example. If your DR region can't reach a healthy instance of wherever secrets actually live, nothing else you've carefully engineered matters, because services can't authenticate to anything. Secrets infrastructure needs its own DR story, tested on its own, not assumed to inherit health from the rest of the stack.

Access brokering has the same problem from a different angle. Whatever grants humans and services access to production, if it's a single-region dependency, becomes the reason your own engineers can't get into the systems they're trying to recover. It's a particularly bad failure mode: the incident responders locked out of the incident.

Audit and logging pipelines matter here too, for a less obvious reason. Regulated businesses need an unbroken audit trail, and a DR event is exactly the moment that trail is most likely to have a gap, right when scrutiny of what happened is highest. If the logging and audit path doesn't fail over cleanly, you can end up compliant on paper and unable to actually answer basic questions about what happened during the exact window that matters most.

The general principle underneath all of this: least-privilege access and emergency "break glass" procedures need to work when the primary region is the thing that's down, not just when everything is healthy. A break-glass process that only exists as a document, never exercised, has the exact same problem as every other untested plan in this series, it's a hypothesis until proven otherwise.

I'm deliberately keeping this one at the pattern level rather than naming specific tools or configurations. The lesson generalizes regardless of what you run: security and access infrastructure is production infrastructure, and it needs the same DR discipline as everything else in this series, not an assumption that it'll just be fine because it usually is.

Does your access and secrets infrastructure get tested as part of a DR drill, or does it just get assumed healthy?

---

*Part 15 of the Disaster Recovery series. Previously: [NAT gateways, egress, and the quiet single point of failure]({% post_url 2026-12-05-nat-gateways %}).*
