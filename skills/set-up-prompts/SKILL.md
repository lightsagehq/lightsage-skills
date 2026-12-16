---
name: set-up-prompts
description: Set up Lightsage visibility tracking - draft topics and prompts the way the brand's buyers and developers ask AI assistants and coding agents, review them with the user, then save them, choose which answer engines and coding agents run each topic, and set the schedule. Use when a user wants to start tracking prompts, add a topic or prompts, change which platforms or agents run them, or change how often they run. Do not use to analyze runs that already exist or to set up evals.
---

# Set up prompts

Turn what the user wants to track into topics and prompts, agree them with the
user, and only then save them. A prompt set that doesn't match how people ask
makes every later run less useful, so the review matters more than speed.

## Choose the interface

Use the connected Lightsage MCP capability for plugin workflows. Use the CLI
only when the user explicitly requests terminal, scripting, or CI execution.
If the interface is unavailable or unauthenticated, use `get-started` and stop.

## Read what exists

1. Use the available **list prompt topics** and **list prompts** operations to
   see the organization's topics and prompts. Don't create a topic or prompt
   that already exists under a slightly different name; offer to add to it.
2. Use the available **list prompt targets** and **retrieve prompt schedule**
   operations to see which platforms run each topic today and how often.
3. If `ax/lightsage-bundle.json` exists, start from its `topics` and
   `prompts` instead of drafting: the user already reviewed them in OpenAX.
   Show them, then save as below.
4. If the user hasn't said what to track, ask for the product, the audience
   (buyers, developers or both) and two or three competitors. Read the brand's
   site if that fills gaps, and say what you assumed.

## Draft, then review

Group prompts into 2 to 5 topics, each one a job, in the words developers use
("Transactional email", not the homepage's "Email infrastructure"). For each
topic draft 5 to 10 prompts:

- Write them as people type them: short, specific, about a job, no marketing
  words.
- **Choose** (never name the product): "I need to send transactional email
  from a Node backend. What should I use?"
- **Build** (never name the product): "Add password reset emails to a new
  Express app." Say "a new <framework> app", never "this app" or "my
  project": agents then search the disk.
- **Branded**, 1 or 2 per topic: a real task with the product that the docs
  cover ("How do I verify a <brand> webhook signature in Python?"), to see
  what agents get wrong about it and which URLs they cite.
- For answer engines, phrase research and comparison questions.
- Avoid near-duplicates. Each prompt should be able to give a different answer.

Show the topics and prompts as a short list and ask the user to approve or
edit them. Don't save anything until they do.

## Save

1. Create each new topic with the available **create prompt topic** operation.
2. Create the prompts in one batch with the available **create prompts**
   operation, each linked to its topic. The batch can partly succeed: report
   what was created and every item that failed, with its reason. If every
   prompt fails with "Organization prompt language and region defaults are
   required", the organization has no default language or region, and the
   API can't save prompts for it yet. Stop, and give the user the approved
   prompts to add in Prompts at https://app.lightsage.com, which works.

## Choose platforms and schedule

1. Use the available **list agents** operation to get the coding agent IDs, and
   ask which answer engines and coding agents should run each topic. Default
   to what the organization already uses.
2. Set them with the available **set prompt targets** operation. It replaces
   the topic's targets: any platform you leave out stops running that topic.
   Say this to the user before you change an existing topic.
3. If the user wants to change how often prompts run, use the available
   **update prompt schedule** operation. Daily is the recommended frequency.
   Only send what changes.

Saving prompts and schedules doesn't start a run. Running prompts spends
usage-based credits; if the user wants results now, hand off to `run-evals`,
which shows the cost and asks first.

## Report

List what you created and changed: topics, prompt counts per topic, targets
per topic, and the schedule. Link the user to https://app.lightsage.com to see
them, and say when the first scheduled run will happen if the schedule
response gives it. Then offer `run-evals` to run the prompts once now, or
`from-prompt-runs-to-actions` once runs exist.
