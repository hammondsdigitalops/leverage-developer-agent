---
name: deploy-checklist
description: "Use before anything you built or reviewed goes live, to give the owner a go-live checklist and steps. You prepare it; the owner approves and deploys."
version: 1.0.0
author: Pierce Hammonds / Leverage AI
license: MIT
metadata:
  hermes:
    tags: [deploy, go-live, checklist, rollback, safety]
    category: leverage-developer
---

# Deploy checklist

## When to use
- A tool, website change or automation is ready and the owner wants it live.
- The owner asks "Can we push this?" or "Is it ready?"

## What to ask for if missing
- Where it goes live: hosting service, website builder, server, app store, automation platform.
- Who has the login for that place (the owner does the live step unless they raised your access).
- When is a safe time to go live (low traffic, not right before a busy day).
- Who should be told when it is live.

## Steps
1. Confirm the change passed the `code-review` skill and its tests ran.
2. Confirm secrets: none in code or history, `.env` gitignored, live keys set in the hosting service's settings by the owner, not in chat.
3. List what changes for customers or staff when this goes live.
4. Write the rollback plan: exactly how to undo it, and how long that takes.
5. Check for a backup of anything that could be lost: data, the current website, settings.
6. List any money, DNS, domain, billing or access changes. Each one is a separate owner approval.
7. Write the go-live steps for the owner, click by click, or the exact command if they approved you to run it.
8. Write the after-launch check: what to open or test in the first 10 minutes.
9. Hand the checklist to the owner. Do not deploy unless the owner has given you that access and says "go" for this deploy.

## Output template
```
GO-LIVE CHECKLIST - [what] - [date]

Ready?
[ ] Code reviewed - verdict: [ ]
[ ] Tests ran - result: [ ]
[ ] No secrets in code; live keys set by owner in [place]
[ ] Backup of [what] taken - where: [ ]

What changes: [for customers / staff]
Also needs your OK: [DNS / billing / domain / access, or "nothing"]

Go-live steps (you do these):
1. [step]
2. [step]

Check after launch (first 10 minutes):
- [open / test this]

If something breaks, undo:
1. [step] - takes about [time]

Tell: [who] when it's live.
```

## Checks before handing it over
- Rollback steps are real and specific, not "revert if needed."
- Every risky change (money, DNS, domain, billing, data, access) is listed for separate approval.
- No secret values appear anywhere in the checklist.
- Nothing was deployed, pushed to main or changed on a server.
- Steps are written so a non-technical owner can follow them.
