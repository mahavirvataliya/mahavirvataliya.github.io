---
title: "Upgrading Laravel 9 to 13 and cutting home page queries from 900 to 7"
description: "What broke after a four-major-version Laravel and PHP 8.4 upgrade on a 1M+ user LMS, and how we trimmed home page queries from ~900 to 7 and course pages from ~400 to 75."
pubDate: 2026-09-14
tags: ["Laravel", "PHP", "Performance", "MySQL"]
relatedProject: codebasics-io
---

Staying on an old framework version feels safe right up until security patches stop, dependencies freeze, and every new package conflicts with your PHP runtime. On the Codebasics.io LMS, we upgraded the production application from Laravel 9 to Laravel 13 and from PHP 8.2 to PHP 8.4, then tackled the query load on the busiest pages.

## Surviving a four-major-version jump in production

Jumping four major framework releases on a codebase that handles payments, bootcamps, live events, affiliates, and OAuth for sister products rarely goes without surprises. Even after tests and staging checks pass, real user traffic finds edge cases that synthetic checks miss.

Right after the release, three areas misbehaved in production:

- Login flows that relied on older session and middleware assumptions
- Search behavior where query building and parameter handling shifted across versions
- OAuth flows, including "Login with Codebasics" used by other company products

Having observability in place (CloudWatch, New Relic, Sentry) let us spot the exact failing paths immediately, patch them cleanly, and keep the platform on PHP 8.4 and Laravel 13 without rolling back.

## Cutting ~900 queries down to 7

Once the runtime was modern, the next drag on response times showed up in the query logs: the home page was running roughly 900 database queries per request, and the course page was running around 400.

Years of feature additions across Blade templates and Eloquent models had accumulated N+1 queries, repeated lookups inside loops, and per-item counts executed one row at a time. Each change looked small on its own, and together they hammered MySQL on every uncached hit.

Working through the query trace page by page, we eager-loaded the needed relations, consolidated repeated lookups, and removed redundant queries inside view loops. The home page dropped from about 900 queries to 7, and the course page dropped from about 400 to 75.

## Keeping it fast after the cleanup

Upgrading PHP and Laravel brought the codebase back onto supported releases, and removing hundreds of redundant queries per request took immediate load off RDS. Doing both together meant we stopped fighting old framework limits and database overhead at the same time.
