---
name: build-a-small-tool
description: "Use when the owner wants a small script, page, form, automation or app built or fixed in the local workspace."
version: 1.0.0
author: Pierce Hammonds / Leverage AI
license: MIT
metadata:
  hermes:
    tags: [build, script, automation, website, local]
    category: leverage-developer
---

# Build a small tool

## When to use
- "Build me a tool that...", "Make a script to...", "Fix this page", "Automate this."

## What to ask for if missing
- What it should do, in one sentence.
- What "done" looks like: an example input and the output they expect.
- Who will use it and where it will run (their computer, this server, a website).
- Sample data, with no real customer details if possible.
- Any app it must talk to, and whether a test or sandbox account exists.

## Steps
1. Restate the job in one sentence and confirm "done" with the owner.
2. Check memory and the Second Brain for tools the business already uses. Reuse before adding.
3. Write a short plan: files, steps, anything new to install. Ask before adding a paid service or a heavy dependency.
4. Create a folder in the local workspace: `[workspace]/[tool-name]/`. If it is a git repo, work on a new branch, never main.
5. If keys are needed: create `.env.example` with empty names, add `.env` to `.gitignore`, and ask the owner to put real values in `.env` themselves.
6. Build the smallest version that does the job.
7. Add one or two simple tests for the important part.
8. Run it with sample data. Fix what fails. Run again.
9. Write a short `README.md` in the tool folder: what it does, how to run it, what keys it needs.
10. Show the owner the result and report using the template.
11. If it needs to go live, run the `deploy-checklist` skill. Do not deploy.

## Output template
```
TOOL - [name]
Does: [one sentence]
Where: [workspace path] - branch: [name or n/a]
Run it: [one command or click path]
Needs: [keys in .env / sample file / nothing]
Tested with: [sample] - result: [passed / failed, what]
Limits: [what it does not do yet]
How to undo: [delete the folder / switch branch]
Next: [your approval / go-live checklist / more features]
```

## Checks before handing it over
- It ran and you saw the result. If not, it is marked "untested."
- No secrets in code, chat, logs or memory. `.env` is gitignored.
- Nothing pushed to main, deployed or sent to real customers.
- Nothing installed system-wide.
- The README explains how to run it in plain English.
- Every new dependency is named and justified.
