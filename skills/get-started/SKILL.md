---
name: get-started
description: Set up and orient a new Lightsage plugin user. Use when the user has just installed or connected Lightsage, asks what the plugin can do, asks how to get started, or when another Lightsage skill cannot proceed because the Lightsage connection is missing or unauthenticated. Do not use to analyze prompt runs or eval runs once the connection works.
---

# Get started with Lightsage

Confirm the Lightsage connection works, then point the user at the workflow
that fits what they want to do. Keep it short: one check, one recommendation.

## Confirm the connection

Use the connected Lightsage MCP capability to check the user's Lightsage auth
status.

- If it returns the user's account and organization, say which organization
  the connection uses and continue.
- If the capability is unavailable or unauthenticated, tell the user to
  connect Lightsage and sign in with their Lightsage account, then stop. Do
  not fabricate data or switch to another interface without being asked.
- If the user belongs to several organizations and the wrong one is
  connected, tell them to connect again and choose the right organization.
  Connecting again replaces the organization the existing connection uses.

## Bring in OpenAX results

If the working directory has `ax/lightsage-bundle.json` (written by the free
OpenAX skill, `"schema": "openax.bundle/v1"`), offer to bring it into the
connected organization first. Say what it holds (counts of topics, prompts,
evals, Agent Preference evals and tasks) and ask before saving anything. Then,
in order:

1. `set-up-prompts` with the bundle's topics and prompts.
2. `set-up-evals` with its evals and Agent Preference evals.
3. Each of its `tasks` with the available **create task** operation: `title`,
   `task_type`, `action_type`, `effort` and `priority` as given, and `why`
   plus each evidence `summary` as the `description`.

Nothing runs after the import. Offer `run-evals` for a first run.

## Point to the right workflow

Ask what the user wants to do if they have not said, then hand off:

- **Understand how AI assistants and coding agents talk about their brand** —
  mentions, recommendation position, sentiment, and citations in stored
  prompt runs. Use `from-prompt-runs-to-actions`.
- **Find out why an eval failed or regressed and what to change** — use
  `from-eval-runs-to-actions`.
- **Start tracking prompts, or change which platforms run them and how
  often** — use `set-up-prompts`.
- **Test whether coding agents can build with their docs, API, SDK, CLI, MCP
  server or skills, or pick them over a competitor** — use `set-up-evals`.
- **Run or rerun an eval or prompts now** — use `run-evals`.
- **See step by step what an agent did in one eval run** — use
  `investigate-eval-run`.
- **Work from a terminal, a shell script, or CI** — point the user to the
  Lightsage CLI documentation at https://lightsage.com/docs, and only when they
  explicitly ask for the command line.

If the organization has no prompt runs or eval runs yet, say so plainly and
offer `set-up-prompts` and `set-up-evals`.
