---
title: "Always-on AI coding agents without giving them production credentials"
description: "How we built the Build Factory runtime at Codebasics: isolated Docker sandboxes, approved-host networking, preview environments, and a human-approved merge loop."
pubDate: 2026-12-18
tags: ["AI", "Agents", "Docker", "DevOps"]
relatedProject: codebasics-io
---

Running an AI coding agent on your laptop is easy because you are watching every command it runs. Running always-on agents that pick up tasks on their own and open pull requests is a different security and reliability problem.

At Codebasics, I built the Build Factory runtime (using Claude Code, Docker, Coolify, Postgres, and Notion webhooks) to run three specialized agents continuously: a builder agent, a website builder agent, and a tester agent. The system consists of a controller, isolated sandboxes, and a dashboard to watch runs.

## How a task moves to a pull request

Work enters the pipeline from Notion webhooks when a task card is ready. From there, the controller coordinates a fixed sequence:

1. A task card triggers a fresh sandbox run for the builder or website builder agent
2. The agent writes code and opens a pull request
3. A preview environment spins up for that PR
4. The tester agent runs automated checks against the preview
5. An engineer reviews the diff and test output and decides whether to merge

No agent has permission to merge its own code. Engineers approve every merge.

## Keeping real credentials out of the sandboxes

The main design constraint was simple: never put real production secrets inside a container where an autonomous agent executes arbitrary shell commands and third-party packages.

Real credentials stay outside the sandboxes in the controller boundary, and each sandbox is restricted to an explicit list of approved hosts. If an agent run goes sideways or encounters a bad dependency, it has no production keys to exfiltrate and no open egress to talk to arbitrary servers.

## Why the preview and tester step matters

Opening a pull request is only half useful if a human reviewer still has to pull the branch, seed data, and check whether the UI or API broke. Pairing the builder agents with on-demand PR previews and a dedicated tester agent shifts the reviewer's job from manual setup to verifying a working preview and a readable diff.

Running agents inside strict network and credential boundaries, with Postgres tracking state and a dashboard showing live runs, lets us use autonomous agents on everyday work while keeping engineers in control of what ships.
