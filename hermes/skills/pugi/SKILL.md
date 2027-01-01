---
name: pugi
description: Build, change, publish and check websites with Pugi.
---

# Pugi

## When to use

The person wants a website, a web app or a logo, a change to something Pugi built, or a security check of a public website or public GitHub repository.

## Steps

1. Use only facts the person gave: business name, services, contacts. Never invent prices, hours or reviews. Ask for what is missing.
2. Before `build_site`, `build_app`, `edit` or `scan_repo`, say that it can use the plan allowance or credit, and wait for a yes.
3. Call `build_site` or `build_app` once. Keep the returned job id.
4. Call `job_status` about once a minute until the job is finished, stopped or failed. A build takes several minutes. Do not start a second build while one runs.
5. Give the preview link. For changes use `edit` with the same project, not a new build.
6. Call `publish` only when the person asks to put it online.
7. Do not call `card_publish`, `card_answer`, `card_state`, `build_progress` or `console_session`: they serve Pugi's own cards in other apps.

## If something stops

- Sign-in needed: ask the person to run `hermes mcp login pugi`. Never ask for a password or a code.
- Spending is off: the account owner turns it on in Pugi Settings, AI assistants.
- A limit is reached: say what Pugi answered. Do not retry in a loop.

## Check

Finish only when `job_status` says finished, or `publish` returned an address.
