---
title: "Moving a 280k-request/day LMS from Elastic Beanstalk to ECS Fargate"
description: "Migrating the Codebasics.io web tier, workers, and scheduler to AWS ECS Fargate with Terraform, Graviton Spot capacity, idle-shutdown PR previews, and an SES-to-Lambda pipeline."
pubDate: 2025-07-19
tags: ["AWS", "Terraform", "ECS", "DevOps"]
relatedProject: codebasics-io
---

Elastic Beanstalk got Codebasics.io a long way, up to roughly 280,000 requests a day. Over time, though, Beanstalk made routine infrastructure changes slow and opaque. Rolling custom PHP base images, matching worker setups to web containers, and spinning up clean test environments all meant fighting platform conventions.

We moved the LMS web tier, queue workers, and scheduler to AWS ECS Fargate, defined in Terraform across production, beta, and preview environments.

## Terraform, Graviton Spot, and weekly base images

The first step was getting reproducible containers and deploys in place. I built shared PHP 8.2 and 8.4 base images with weekly security rebuilds, then wired deployments through GitHub Actions using GitHub OIDC deploy roles so we did not have to store long-lived AWS keys in CI.

On ECS Fargate, the web tier runs with autoscaling and Graviton Spot capacity. Queue workers and the scheduler run as their own ECS services on the same image pipeline, with structured JSON logging shipped to CloudWatch and disk alerts routed to Microsoft Teams. Having production, beta, and preview share the same Terraform modules meant infrastructure changes stopped drifting between environments.

## On-demand PR preview environments

Testing LMS changes on a shared staging server gets messy fast when several pull requests are open at once. Using the same Terraform setup, I built on-demand preview environments for pull requests.

When someone needs to verify a PR before release, a preview environment spins up against that branch. When the preview sits idle, it shuts itself down automatically so forgotten branches do not burn AWS spend overnight. QA and reviewers can test real flows without blocking each other or leaving stale infrastructure running.

## Pulling email events off the web servers

Another heavy source of traffic on the LMS was email events. High-volume transactional and campaign emails generate waves of delivery, bounce, and complaint webhooks that used to hit the main web tier directly.

To keep those bursts away from learners browsing courses, I moved email event handling onto an SES → SQS → Lambda pipeline. SQS absorbs the spikes, Lambda processes the events asynchronously, and the Lambda consumer limits its database connections to two. Even during a large email send, RDS connection counts stay flat and the web servers never feel the spike.
