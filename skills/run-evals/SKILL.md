---
name: run-evals
description: Run Lightsage evals and prompts now - show what a run covers and its estimated usage-based credits, start it only after the user agrees, follow it to completion, summarize the results, and cancel it if asked. Covers saved evals, groups of evals by tag, Agent Preference evals, and prompt runs on answer engines and coding agents. Use when a user asks to run, rerun, start, check on or cancel an eval or prompt run. Do not use to diagnose why a finished eval failed (use from-eval-runs-to-actions) or to set up prompts.
---

# Run evals

Start the run the user asked for, at a cost they have agreed to, and stay with
it until it finishes.

## Choose the interface

Use the connected Lightsage MCP capability for plugin workflows. Use the CLI
only when the user explicitly requests terminal, scripting, or CI execution.
If the interface is unavailable or unauthenticated, use `get-started` and stop.

## Resolve what to run

- **A saved eval or several:** find them with the available **list evals**
  operation (or **list Agent Preference evals**) and confirm the exact evals
  by name. A tag runs every eval carrying it.
- **Prompts:** find them with the available **list prompts** operation, or run
  all active prompts. To compare coding agents on the same question, list
  agent IDs with the available **list agents** operation.
- **A rerun:** use the eval and agents of the run the user names, from the
  available **list eval runs** operation.

To run an eval every day or week instead of once, use `set-up-evals`, which
puts it on a schedule.

Don't invent an eval. If the user wants a new one, say so and ask whether to
create it first.

## Show the cost, then ask

Evals: send the exact run request to the available **preview eval run**
operation. It returns the evals, the agents for each, the number of attempts
and the estimated credits without saving or charging anything. Tell the user
in one short block: what runs, on which agents, how many attempts, and the
estimated credits.

Prompts: there is no preview. Tell the user how many prompts on how many
platforms or agents the run covers.

Starting a run spends usage-based credits and sends work to outside AI
systems; neither can be taken back. Start only after the user agrees to this
run. An explicit request with a clear scope ("rerun eval X on Claude Code")
is agreement; a vague one ("run my evals") is not. Keep runs small when
testing: one eval, one agent, one run.

## Start and follow

1. Start with the available **start eval run** or **run prompts** operation,
   using the same request you previewed. If it fails for lack of credits, say
   so and stop.
2. Poll with the available **retrieve eval run** or **prompt run status**
   operation until the status is terminal (`completed`, `failed` or
   `cancelled`). Progress at 100 percent alone is not terminal. Wait between
   polls (about 30 seconds; longer for big runs) and tell the user the
   progress now and then rather than at every poll.
3. If the user asks to stop, use the available **cancel eval run** or **cancel
   prompt run** operation. For a run of several evals, you can cancel only
   some of them. Attempts that already finished keep their results.

If the user doesn't want to wait, give them the run ID and the link
https://app.lightsage.com and stop polling.

## Summarize

For an eval run, from the retrieved run:

- Status, and how long it took.
- Per eval: passed attempts of total, and per agent if there were several.
  For Agent Preference, how often the agent picked the brand, the competitor
  or neither.
- Attempts that errored before a verdict, counted separately from attempts
  the judge failed.
- One line on the most common failure reason, if any.

For a prompt run, report completed and failed prompts per platform, then offer
`from-prompt-runs-to-actions` to analyze mentions and citations.

When anything failed, offer `investigate-eval-run` to read the trace of a
failed attempt, or `from-eval-runs-to-actions` to turn the failures into fixes.
Write outcomes in plain words, not field names.
