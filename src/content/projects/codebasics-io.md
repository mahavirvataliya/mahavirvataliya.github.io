---
title: Codebasics.io
tagline: A learning platform used by 1M+ people — covering the Laravel LMS, AWS infrastructure, video delivery, virtual internships, mobile sign-in, and AI agents.
category: Web
period: Aug 2022 – Present
role: Full-Stack Engineer — LMS, AWS infrastructure, video delivery, virtual internships, mobile & AI agents
client: AtliQ Technologies
featured: true
order: 20
accent: cyan
stack:
  - Laravel
  - PHP 8.4
  - Next.js
  - NestJS
  - AWS (ECS Fargate, RDS, S3, SES, Lambda)
  - Terraform
  - TypeScript
  - React
  - React Native
  - Expo
  - Tailwind CSS
  - Blade
  - MySQL
  - PostgreSQL
  - Redis / Valkey
  - Horizon
  - BullMQ
  - SQS
  - CloudWatch
  - CloudFront
  - Docker
  - Nginx
  - GitHub Actions
  - GitLab CI
  - Cloudflare Stream
  - Coolify
  - MCP
  - OAuth 2.1
  - Claude Code
  - Razorpay
  - Stripe
  - Zoom
  - Discord
  - Vimeo
  - Gumlet
  - PostHog
  - Pest
  - Jest
  - k6
  - Sentry
highlights:
  - "Upgraded the production LMS from Laravel 9 to 13 and PHP 8.2 to 8.4, then fixed the login, search, and OAuth issues that followed the release"
  - "Moved the LMS web tier from Elastic Beanstalk to AWS ECS Fargate using Terraform, with autoscaling and Graviton Spot capacity (~280,000 requests/day)"
  - "Built most of an admin MCP server with ~140 tools so staff can manage events, quizzes, bootcamps, and submission reviews from Claude, with OAuth, access control, and audit logs"
  - "Cut database queries on the home page from ~900 to 7 and on the course page from ~400 to 75 (plus a critical stored procedure from 4s to 100ms)"
  - "Built a video management system (Next.js, NestJS, BullMQ) syncing lessons across S3, Vimeo, Gumlet, and Cloudflare Stream, with uploads over 5 GB"
  - "Main developer of the Virtual Internships platform: payments, quizzes, assignment review, and a visual certificate editor"
  - "Created on-demand PR preview environments that shut down when idle so changes can be tested before release"
  - "Built the runtime for always-on AI coding and testing agents that pick up tasks and open pull requests in isolated sandboxes, with engineers approving every merge"
  - "Merged 384 pull requests across 19 repositories since December 2025; platform scaled to 1M+ users at 99%+ uptime and 60% lower cloud spend via self-hosted Supabase"
metrics:
  - { label: "Users", value: "1M+" }
  - { label: "Uptime", value: "99%+" }
  - { label: "Daily traffic", value: "~280K req" }
  - { label: "Admin MCP tools", value: "~140" }
description: Codebasics.io — building and running a 1M+ user learning platform across the Laravel LMS, AWS ECS Fargate infrastructure, video delivery, virtual internships, mobile app, and AI agents.
---

## Overview

Build and run the **Codebasics** learning platform, covering the **Laravel LMS**, **AWS infrastructure**, **video delivery**, **virtual internships**, **mobile sign-in**, and **AI agents**.

The platform serves **1M+ users** at **99%+ uptime** and about **280,000 requests a day**. Earlier production tuning also cut a critical stored procedure from **4 seconds to 100ms** (+30% overall DB performance) and reduced cloud spend by **60%** by self-hosting Supabase on Aurora Serverless v2.

## Key projects

### Codebasics LMS (Aug 2022 – Present)

*Laravel, PHP, MySQL, Redis, Horizon, Swoole*

- Upgraded the production LMS from **Laravel 9 to 13** and **PHP 8.2 to 8.4**, then resolved the login, search, and OAuth issues that followed the release.
- Cut database queries on the home page from about **900 to 7**, and on the course page from about **400 to 75**.
- Worked across payments (**Razorpay**, **Stripe**), certificates, bootcamps, live events, affiliates, and email delivery.
- Added multi-account **Zoom** scheduling with conflict checks, live session attendance, and recordings.
- Built **Sign in with Apple** and **"Login with Codebasics" OAuth** for the company's other products.
- Strengthened security with login rate limits, tighter access checks, and output escaping.
- Added signed outgoing webhooks, an email audit dashboard, and reliable Discord role assignment.

### AWS platform and delivery (2025 – 2026)

*Terraform, ECS Fargate, Docker, GitHub Actions, CloudWatch, Lambda*

- Migrated the LMS web tier from **Elastic Beanstalk** to **AWS ECS Fargate** with autoscaling and **Graviton Spot** capacity, serving about **280,000 requests a day**.
- Wrote the Terraform for production, beta, and preview environments, with **GitHub OIDC** deploy roles.
- Created on-demand preview environments for pull requests that shut down when idle so changes can be tested before release.
- Wrote the ECS setup for queue workers and the scheduler, and added JSON logging and disk alerts to Teams.
- Built shared **PHP 8.2 and 8.4** base images with weekly security rebuilds.
- Built an **SES → SQS → Lambda** pipeline that takes email event traffic off the web servers and limits database connections to two.
- Continued supporting **Multi-AZ RDS**, **CloudFront**, **Laravel Octane**, **New Relic**, **CloudWatch**, and **Uptime Kuma** observability.

### Admin MCP server (Jun 2026 – Present)

*Laravel, MCP, OAuth 2.1, Pest*

- Wrote about **85%** of the commits to the production server code (~140 tools).
- Enabled staff to manage events, quizzes, bootcamps, and submission reviews directly from **Claude**.
- Added confirmation tokens for risky actions, per-user access lists, call logging, and automated tests.
- Added an AI-assisted submission review flow where Claude saves a review and a manager makes the decision.

### Video management system (Jan 2026 – Present)

*Next.js, NestJS, Bun, TypeORM, BullMQ, Redis, S3*

- Wrote about **88%** of the commits.
- Built migration and sync across **S3**, **Vimeo**, **Gumlet**, and **Cloudflare Stream**, with uploads over **5 GB**.
- Implemented duplicate detection, backup copies, and queued retries.
- Added player fallback in the LMS so learners can switch provider when a video fails.

### Virtual Internships and CareerTorch (Apr 2026 – Present)

*Next.js, NestJS, PostgreSQL, TypeORM*

- Wrote about **84%** of the commits to the standalone internships platform.
- Built enrolment, payments, quiz grading, assignment review, and certificates with a visual template editor and PDF export.
- Connected it to the LMS so bootcamp learners receive internships free.

### Build Factory AI agents (Dec 2026 – Present)

*Claude Code, Docker, Coolify, Postgres, Notion webhooks*

- Wrote the controller, sandboxes, and dashboard that run a builder, a website builder, and a tester agent.
- Kept real credentials outside the sandboxes and limited each agent to approved hosts.
- Connected the full path: task card → pull request → preview → automated test → human review, with engineers approving every merge.

### Codebasics mobile app (Jul – Oct 2026)

*React Native, Expo, Node.js, PostgreSQL*

- Contributed native Google and Apple sign-in, email verification, account deletion, and store update prompts.
- Built much of the backend API and admin panel with one other main developer.

## Technical skills

- **Backend:** PHP, Laravel, Node.js, NestJS, REST APIs, OAuth 2.0, JWT
- **Frontend and mobile:** TypeScript, React, Next.js, Tailwind CSS, Blade, React Native, Expo
- **Data and queues:** MySQL, PostgreSQL, Redis/Valkey, Horizon, BullMQ, SQS
- **Cloud and DevOps:** AWS (ECS Fargate, RDS, S3, SES, Lambda, CloudWatch), Terraform, Docker, Nginx, GitHub Actions, GitLab CI, Cloudflare, Coolify
- **AI engineering:** MCP servers, Claude Code agents, sandboxed agent runtimes
- **Integrations:** Razorpay, Stripe, Zoom, Discord, Vimeo, Gumlet, Cloudflare Stream, PostHog
- **Testing and monitoring:** Pest, Jest, k6, Sentry

## My role

Full-Stack Engineer owning the platform end-to-end — Laravel LMS architecture and performance, AWS infrastructure as code, multi-provider video delivery, virtual internships, mobile backend/sign-in, and AI agent/MCP tooling. Merged **384 pull requests across 19 repositories** since December 2025.

