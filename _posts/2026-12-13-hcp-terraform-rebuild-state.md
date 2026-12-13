---
layout: post
title: "HCP Terraform is down: how to rebuild your state yourself"
date: 2026-12-13
categories: [infrastructure-as-code]
tags: [terraform, infrastructureascode, devops, sre, incidentresponse]
description: "HCP Terraform is suspended and plans can't run. State can be rebuilt from config and reality. The order I'd work in, and how to set up an S3, GCS or OCI bucket with locking."
image:
  path: /assets/images/posts/terraform-state-rebuild/cover.jpg
  alt: "app.terraform.io is unreachable: your code, your cloud, and nothing that can apply changes between them"
---

On Dec 9, HashiCorp suspended HCP Terraform (formerly Terraform Cloud) after finding unauthorized access in the hosted environment. As I write this on Dec 13, [the status page](https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W) still shows a full outage. The latest update, on Dec 11, says a small subset of customers were impacted and have been told directly, and that the service stays suspended during security hardening before restoration. There is no restoration date. Self-managed products are said to be unaffected.

If your workspaces live there, your plans can't run and your state is out of reach. Your cloud is fine. It's still running exactly what you last applied. What you've lost is the ability to change it through code.

The good news is that state can be rebuilt. [Matthew Sanabria put it well](https://www.linkedin.com/posts/kelsey-hightower-849b342b1_share-7537607569482133504-R2O6/) in a post that Kelsey Hightower reshared: Terraform is state, config and reality, and given config and reality you can reconstruct the state. It's tedious, and it's destructive if you're careless, so the order matters. This is the order I'd work in.

## 1. Look for a copy first

A CI artifact, a backup, an earlier `terraform state pull`, any copy of a `terraform.tfstate`. A real copy beats a rebuild. You can't pull from HCP Terraform right now, so this only helps if the copy already exists.

If you find one, check how old it is. Plan will show you the gap between the copy and reality, and you need to read that before you apply anything.

## 2. Put the state in a bucket you control

S3, GCS and OCI Object Storage each have a native Terraform backend. Whichever you use, the bucket needs the same basics:

- **Versioning on.** The GCS and OCI docs both strongly recommend it, and I'd do the same on S3, so you can recover from a deleted or overwritten state.
- **Encryption at rest and public access blocked.**
- **Least-privilege access.** Your pipeline and the people who run Terraform, nobody else.
- **One state per stack,** each at its own key or prefix (network, IAM, apps), so a mistake in one doesn't touch the rest.
- **Created outside the stacks it stores.** A state bucket managed by the state it holds is a trap.

S3:

```hcl
terraform {
  backend "s3" {
    bucket       = "example-tfstate"
    key          = "network/terraform.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

GCS:

```hcl
terraform {
  backend "gcs" {
    bucket = "example-tfstate"
    prefix = "network"
  }
}
```

OCI:

```hcl
terraform {
  backend "oci" {
    bucket    = "example-tfstate"
    namespace = "example-namespace"
    key       = "network/terraform.tfstate"
    region    = "us-ashburn-1"
  }
}
```

For credentials, use environment variables or your platform's identity (instance or workload identity) and keep them out of the backend block. The OCI docs say the same.

If you already have a state file from step 1, point the backend at the new bucket and run `terraform init -migrate-state`, or push it with `terraform state push`. If you have no copy, start with an empty state and continue below.

## 3. Make sure it locks

Two people running apply at the same time against one state is how you corrupt it, so check that your backend locks.

- **S3:** `use_lockfile = true` (Terraform 1.10 or later) keeps a lock file next to the state in the same bucket. No DynamoDB table is needed, and the DynamoDB arguments are deprecated. Your credentials need get, put and delete on the lock object as well as the state.
- **GCS:** the backend supports locking natively.
- **OCI:** the backend (Terraform 1.12 or later) writes a lock object in the same bucket as the state, using a conditional write.

In each case the lock lives in the bucket with the state, so there's one less system to run.

## 4. Import what already exists

Import blocks let you do the import in code, which is reviewable:

```hcl
import {
  to = aws_s3_bucket.logs
  id = "example-log-bucket"
}
```

For resources that were never written down, `terraform plan -generate-config-out=generated.tf` can draft the config for you. Treat the draft as a first guess: review it, trim it, and expect to fix it before the first plan passes. Config generation started as an experimental feature, and it can't be combined with `for_each`.

## 5. Foundations first, plan after each stack

Start with the layers everything else depends on (network, IAM), then work up, one stack at a time. After each stack, run a plan. The goal is "no changes". Anything else is drift or a mistake, and it's much cheaper to fix before you apply.

## 6. Never apply from an empty state

With no state, Terraform will try to create everything in your config, including things that already exist. Until the plan reads "no changes" for a stack, treat apply as off limits.

## Alongside the rebuild

- **Rotate** the secrets and tokens that were stored in the platform: workspace variables, cloud credentials, API and VCS tokens. This is my own advice, not something the vendor has stated. HashiCorp hasn't said how the access happened, so I'd assume nothing.
- **Write down every manual change** you make to keep something alive while plans can't run. Reconcile each one in code when you're back, or you've just built drift.

## When it's over

Keep a versioned copy of your state outside the platform that runs your plans. That turns a rebuild into a restore.

I'm planning a follow-up with an example repo: running many workspaces on one bucket you own, including how locking behaves with several people and pipelines.

## Sources

- [HashiCorp status page for the incident](https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W) (read Dec 13)
- Backend docs: [S3](https://developer.hashicorp.com/terraform/language/backend/s3), [GCS](https://developer.hashicorp.com/terraform/language/backend/gcs), [OCI](https://developer.hashicorp.com/terraform/language/backend/oci)
- [Generating configuration for imports](https://developer.hashicorp.com/terraform/language/import/generating-configuration)
- [Terraform state pull](https://developer.hashicorp.com/terraform/cli/v1.15.x/commands/state/pull)
