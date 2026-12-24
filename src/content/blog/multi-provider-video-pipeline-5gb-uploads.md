---
title: "Syncing 5 GB+ course videos across S3, Vimeo, Gumlet, and Cloudflare Stream"
description: "Why we stopped relying on a single video host for Codebasics.io, and how we built a BullMQ-backed sync service with 5 GB+ uploads, retries, and player fallback."
pubDate: 2024-11-08
tags: ["Video", "NestJS", "Next.js", "BullMQ"]
relatedProject: codebasics-io
---

Video is the product on a learning platform. When a lesson refuses to play, learners do not care which CDN or encoding provider is having a bad afternoon. They just see a broken course.

On Codebasics.io we serve over a million users, and tying the entire catalog to one video host eventually creates trouble. Providers have outages, encoding jobs stall, and migrating a large library later is painful when everything lives in one vendor. To handle video across hosts cleanly, I built a dedicated video management system using Next.js, NestJS, Bun, TypeORM, BullMQ, Redis, and S3 (writing about 88% of the commits).

## Handling files over 5 GB without timing out

Course recordings and high-resolution screen captures regularly pass 5 GB. Pushing files that size through a normal API upload request fails as soon as a connection hiccups or a proxy hits its timeout.

The service uploads raw masters straight into S3 first and treats S3 as the source of truth. Once an asset lands there, the backend records metadata in the database and hands the slow work off to BullMQ queues backed by Redis. Editors get a responsive upload flow, and the web API stays out of the transcoding and transfer loop.

## Syncing across four providers

From S3, background workers sync lessons across Vimeo, Gumlet, and Cloudflare Stream. Every provider has its own upload quirks, webhook timing, and transient failures, so the sync pipeline had to assume jobs would fail partway through.

We built three safeguards into the workers:

- Duplicate detection before starting a transfer, so re-uploads or retried jobs do not create orphaned copies across providers
- Backup copies tracked alongside primary playback URLs, so a missing encode on one host never means hunting for the original recording
- Queued retries with backoff in BullMQ when a provider API drops a request or stalls during processing

Keeping all of this inside one queue-driven NestJS service meant we could migrate large portions of the video library without freezing content publishing.

## Giving learners a way out when playback fails

Having redundant copies in Vimeo, Gumlet, and Cloudflare Stream only helps if the LMS can use them. We added a player fallback directly inside the Codebasics LMS so learners can switch to another provider when a video fails to load or buffers badly on their network.

In practice, that small UI control removes most playback support tickets. Instead of waiting for an engineer to check a provider status page, a learner clicks a fallback option and finishes the lesson.
