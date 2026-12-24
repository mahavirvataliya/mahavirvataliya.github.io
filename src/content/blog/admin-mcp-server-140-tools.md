---
title: "Running a 140-tool admin MCP server in production"
description: "How we let Codebasics staff manage events, quizzes, bootcamps, and submission reviews from Claude using a Laravel MCP server with OAuth 2.1, access lists, confirmation tokens, and audit logs."
pubDate: 2026-10-12
tags: ["AI", "MCP", "Laravel", "Security"]
relatedProject: codebasics-io
---

Internal admin panels grow messy over time. At Codebasics, staff spend hours jumping between screens to update live events, adjust quizzes, manage bootcamp cohorts, and review learner submissions. Giving the team direct access to those operations from Claude sounded useful, so we built a production admin MCP server inside Laravel with about 140 tools (I wrote roughly 85% of the server commits).

Connecting an AI assistant to production admin actions raises an obvious problem: a misunderstanding in chat should never be able to delete records, expose data to the wrong person, or silently approve work a human was supposed to check. Most of the engineering went into the guardrails around the tools.

## Auth and per-user tool access

Every connection authenticates through OAuth 2.1, tied to the staff member's own account. On top of authentication, we enforce per-user access lists so a team member can only invoke tools that match their role.

If an operations coordinator manages live events, they see and run event tools. They cannot touch bootcamp administration or unrelated records just because the server exposes 140 tools overall.

## Confirmation tokens for risky actions

Read-only lookups and safe updates can run right away. Risky or high-impact actions require a confirmation token flow: the first tool call validates the request and returns a short-lived token describing what will change, and a second explicit call with that token executes it.

That extra step prevents accidental bulk edits when a prompt is ambiguous, and it forces the user to see the exact target before anything mutates.

## Audit logs and automated Pest tests

Every tool call is logged with who ran it, what arguments were passed, and what happened. When someone asks why an event date changed or who updated a quiz, the trail is right there.

We also covered the MCP tools with automated Pest tests. With ~140 tools wired into a live LMS database, manual spot-checking breaks down fast; test coverage catches regressions in permissions, validation, and confirmation checks before they reach staff.

## Human decision on AI-assisted submission reviews

One of the most useful workflows on the server is submission review. Instead of letting Claude approve or finalize a submission directly, the review tool lets Claude inspect the work and save a review. A human manager then reads it and makes the final decision.

Staff save the repetitive prep work, while accountability stays with the person making the call.
