---
name: set-up-evals
description: Set up Lightsage evals - draft custom evals (a Prompt, Evaluation criteria from the docs, and Agents) for each surface a product ships, and Agent Preference evals against its competitors, review them with the user, then save them, on a recurring schedule if the user wants to track them over time. Also saves the evals in an OpenAX bundle (ax/lightsage-bundle.json). Use when a user wants to test whether coding agents can build with their docs, API, SDK, CLI, MCP server or skills, wants to compare agents' choice of them against a competitor, wants an eval to run daily or weekly, or wants to bring OpenAX evals into Lightsage. Do not use to run evals or read their results.
---

# Set up evals

Turn what the user wants to test into evals, agree them with the user, and only
then save them. An eval whose prompt nobody would type, or whose criteria the
docs don't support, gives results nobody can act on.

## Choose the interface

Use the connected Lightsage MCP capability for plugin workflows. Use the CLI
only when the user explicitly requests terminal, scripting, or CI execution.
If the interface is unavailable or unauthenticated, use `get-started` and stop.

## Read what exists

1. Use the available **list evals** and **list Agent Preference evals**
   operations. Don't create an eval that already exists under another name;
   offer to change it.
2. Use the available **list agents** operation for the runnable agent IDs, and
   **list Agent Preference competitors** for the competitors the organization
   tracks.
3. If `ax/lightsage-bundle.json` exists, start from its `evals` and
   `agent_preference_evals` instead of drafting (see "From an OpenAX bundle").
   Otherwise ask what the product ships, or read its docs: an OpenAPI spec,
   packages on npm or PyPI, a CLI, an MCP server, published skills.

## Draft custom evals

Draft 1 to 3 per surface the product ships (`docs`, `api`, `sdk`, `cli`,
`mcp`, `skills`). Name quickstarts (one operation set up for the first time)
`QS-01`, `QS-02`, and workflows (two operations wired together the way the
docs connect them) `WF-01`. Each eval has three parts:

**Prompt: what the developer wants, in their words.** One or two sentences,
naming the product the way people do ("Send a receipt email with Lumen Mail
when an order is paid.").

- No method, endpoint, package or URL in the prompt. Those belong in the
  evaluation criteria; a prompt that names them tests copying.
- No setup steps, and don't open with "Use the <product> docs to …".
- Say "a new <framework> app", never "this app" or "my project".

**Evaluation criteria: what the docs say.** Each one taken from a current docs
page, which you name when you show it to the user.

- Grade the code, not a live call.
- Accept every approach the docs give, such as the SDK or the raw API.
- Only require what the prompt asks for, or how the product works per its
  docs.
- Add what the docs call wrong, such as a deprecated package, as criteria that
  start with "Does not".

**Agents.** Default to the agents the organization already runs. Pass agent
IDs from **list agents**; never build them yourself.

Set `surface` to the surface and `covers` to the operations, commands or tools
the eval tests. For `mcp` evals, add the server to `mcps` with its name, type
and URL. If it needs a key, write the header as a reference to a secret, such
as `{"Authorization": "Bearer ${LUMEN_API_KEY}"}`, never the key itself. For
`skills` evals, put the skill's install command in `setup_commands`.

Before showing them, score each prompt 1 to 10: would a developer type this,
word for word, to a coding agent? Rewrite anything under 8.

## Draft Agent Preference evals

One per main competitor, with 2 to 5 prompts that make the agent pick a
product, and never name either one:

- Choose: "I need to send transactional email from a Node backend. What
  should I use?"
- Build: "Add password reset emails to a new Express app."

The competitor must be one **list Agent Preference competitors** returns. If
it isn't, add it with the available **create competitor** operation (name and
domain) once the user approves, then use its ID. If that operation isn't
available, tell the user to add the competitor in Lightsage and skip that
eval.

## Review, then save

Show the evals as a short list (name, surface, prompt, criteria, agents) and
ask the user to approve or edit them. Don't save anything until they do.

1. Create each custom eval with the available **create eval** operation:
   `name`, `prompts`, `judges` (the evaluation criteria), `agent`, `surface`,
   `covers`, and `setup_commands` or `repository` if the eval needs a start.
2. Create each Agent Preference eval with the available **create Agent
   Preference eval** operation, with its `competitor_id`, `prompts` and
   `agent`.

Report each one that failed, with its reason, and carry on with the rest.
Saving an eval without a schedule doesn't run it. Running spends usage-based
credits; hand off to `run-evals`, which shows the cost and asks first.

## Track evals over time

When the user wants an eval to repeat, put it on a schedule instead of
rerunning it by hand. Never turn a schedule on unless the user asked for it or
agreed to it: every scheduled run spends usage-based credits.

1. Confirm which evals, how often (`daily`, `every_other_day` or `weekly`) and
   on which agents. Suggest `weekly` unless the user needs more. Scheduled runs
   use the agents saved on the eval, so it needs at least one.
2. Show what one run of an existing eval costs with the available **preview
   eval run** operation, and how many runs a month the schedule adds.
3. Once the user agrees, send `schedule` with `enabled: true` and the
   `frequency`, in the **create eval** or **update eval** operation (or the
   Agent Preference ones).
4. Tell the user the returned `next_run_at`. Runs start at 09:00 UTC, weekly
   ones on Mondays.

To stop, send `schedule` with `enabled: false`; the eval and its results stay.
If `skip_reason` is set, the last scheduled run didn't start: say why. If the
operations don't accept `schedule`, tell the user to set it on the eval's page
in Lightsage.

## From an OpenAX bundle

`ax/lightsage-bundle.json` (`"schema": "openax.bundle/v1"`) holds evals the
user already reviewed in OpenAX. Show them as above, then save them with these
changes:

- `criteria[].text` become `judges` as written; each `fail_criteria[].text`
  becomes a judge that starts with "Does not", such as "Does not use the
  deprecated lumen-js package".
- `agents` are harness names (`claude-code`, `codex`, `cursor`,
  `github-copilot`, `antigravity`). Map each to the first agent with that
  harness from **list agents**, and say which model you picked.
- `start.repository` and `start.setup_commands` go to `repository` and
  `setup_commands`.
- `mcps` go to `mcps` as they are. Their header and env values already
  reference secrets as `${NAME}`.
- For Agent Preference evals, match `competitor` (a domain) to a tracked
  competitor's domain, or create it from the bundle's `competitors`.

## Report

List what you created: evals by surface, Agent Preference evals by
competitor, the schedule of each one that has one, and anything skipped and
why. If an eval references secrets, name
each one and tell the user to set it under Environments in Lightsage before
the first run. Never ask the user to paste a key into the chat. Link the user to
https://app.lightsage.com to see them, then offer `run-evals` to run them once.
