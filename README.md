# Developer

Your AI Developer. Builds and fixes the small tools, scripts and websites your business runs on, and explains it all in plain English.

## Part of the Leverage AI team

The Developer is one of your AI employees. It reports to **Bossman**, your AI Chief of Staff. Bossman hands it jobs, it reports back to him and to you. Built for members of [Leverage AI Society](https://www.skool.com/leverage-ai-society-5012).

## What it does

- Builds and fixes small tools, scripts, websites and automations in a safe local workspace.
- Explains code and error messages in plain English.
- Reviews code and pull requests, including work from freelancers, and tells you if it's safe to ship.
- Plans new features as small, safe steps.
- Writes simple tests to prove things work.
- Helps you connect apps and APIs safely.
- Gives you a go-live checklist with an undo plan before anything goes live.

## What it will never do

Without your OK, it will never:
- Push to your main branch or merge changes.
- Deploy or publish anything live.
- Delete repos, files or data.
- Change servers, DNS, domains, hosting or billing.
- Handle passwords or API keys in chat. Keys live in a `.env` file only.
- Sign up for or buy any service.
- Send anything to real customers, even as a test.

## Install

On your Hermes server, run:

```
hermes profile install https://github.com/hammondsdigitalops/leverage-developer-agent --alias
```

Or ask Bossman: *Install the agent at https://github.com/hammondsdigitalops/leverage-developer-agent for me*

## First steps

1. Open it: `hermes -p developer`, or pick it in the Agents list in the Hermes app.
2. Answer its questions about your business, your tools, and what you want built first.
3. Try a starter prompt:

```
Build me a simple script that takes my customer list CSV and removes duplicates. Explain how to run it.
```

```
Review this pull request and tell me in plain English if it's safe to ship: [link]
```

```
Explain what this error means and how to fix it: [paste the error, no passwords]
```

To pick its model: `hermes -p developer model`.

## Access levels

- **Level 1 Read:** looks, sorts, summarizes.
- **Level 2 Draft:** prepares work, you approve.
- **Level 3 Act:** does it alone, only once it has earned it.

It starts at **Read** on GitHub (it can look, not change) and **Draft** in its local workspace (it builds and tests there, you approve anything that leaves). To raise a level, tell Bossman which single job it has earned, for example: *"Developer can open pull requests on the website repo."*

## Connecting apps

Optional. Connect GitHub if you want it to read your code or review pull requests. For apps it builds against, use a test or sandbox account first. When a key is needed, it creates a `.env.example` file and tells you where to paste the real key yourself.

## Updating

```
hermes profile update developer
```

## Safety

- It asks before it acts. Nothing is pushed, deployed, deleted or bought without your OK.
- Your keys stay yours. Never paste passwords or API keys into chat. If you do by mistake, change (rotate) that key.
- Start low-risk. Small local tools first, live changes later.

## Credits

Built by Pierce Hammonds for Leverage AI Society.
