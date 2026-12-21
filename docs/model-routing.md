# Model routing

How this repo sends planning to Opus, code to Sonnet and mechanical work to Haiku without
anyone switching the model picker by hand, why that is worth doing, and how to set it up in
VS Code.

**For work in this repo, start every chat from the `route-anthropic` agent.** It is the
intended default entry point. Without it the whole chat runs on one model, and the routing described
here does not happen.

Last checked against the VS Code documentation on 5 December 2026. The "What is verified
and what is not" section says which claims were confirmed and which were not.

## What you want, and why the picker does not do it

You use VS Code with GitHub Copilot and can pick from many models. The split you want is:

| Kind of work | Model |
|---|---|
| Planning, architecture, trade-offs, reviews, advice | Latest Opus |
| Writing and changing code, tests and docs | Latest Sonnet |
| Mechanical work: running a script, reading the file system, git state | Latest Haiku |

The model picker holds one model for the whole chat. It has no setting that says "use Opus
for planning and Haiku for running scripts". Auto and Copilot Fusion do choose models for
you, but by their own rules, not by the task types above.

What VS Code does offer is a `model:` line in a custom agent file, and the ability for one
agent to hand work to another as a subagent. This repo combines the two: one agent per
role and model, and a routing agent that hands each step to the right one.

## The default agents

All of them are in [.github/agents/](../.github/agents/) and all are generated. Only
`route-anthropic` shows in the dropdown. The three workers are the `planner`, `developer`
and `runner` roles from [scripts/roles/](../scripts/roles/) on Opus, Sonnet and Haiku, and
are hidden with `user-invocable: false`, so a routing agent calls them and you do not.

| Agent | Model line | Tools | Job |
|---|---|---|---|
| `route-anthropic` | `Claude Sonnet 5.5 (copilot)` | `agent`, `todos`. Names `plan-opus`, `code-sonnet`, `run-haiku` in `agents:`. | Splits your request into steps, hands each to the right agent, reports back. Edits nothing and runs nothing itself. |
| `plan-opus` | `Claude Opus 5.5 (copilot)` | `search`, `fetch`, `problems`, `changes`, `todos`. No edit. | Planning, architecture, trade-offs, reviews. Returns a plan or advice, not code. |
| `code-sonnet` | `Claude Sonnet 5.5 (copilot)` | `edit`, `search`, `runCommands`, `runTasks`, `problems`, `changes`, `todos` | Writes and edits code, tests and docs, then runs them. |
| `run-haiku` | `Claude Haiku 5.5 (copilot)` | `search`, `runCommands`, `runTasks`, `problems`, `changes`. No edit. | Runs commands, lists, reads and greps files, reports git state, returns the output verbatim. |

Each subagent runs in its own context, on the model named in its own file, whatever the
picker currently shows. `route-anthropic` itself is on Sonnet, so the picker shows Sonnet for
the whole chat and never needs to change.

## Why it matters

1. **Cost and quality.** Each model has its own cost multiplier (the VS Code docs call the
   unit AI credits). Opus is the expensive one and is worth it for reasoning, so `plan-opus`
   is read-only and kept to reasoning. Sonnet writes the code. Haiku does the cheap
   mechanical steps. Routing does not make a chat cheaper by itself: subagents make their
   own model requests, and the VS Code docs say a smaller main context does not
   necessarily mean lower total usage. The saving comes from Haiku doing work that Sonnet
   or Opus would otherwise do.
2. **No mid-chat switching.** The model picker shows a banner saying that switching models
   in the middle of a session resets the prompt cache and may cost more. Switching by hand
   during a chat is therefore the costly way to do this. Subagents start in their own
   context and do not disturb the main chat's cache.
3. **Repeatable.** The routing is in the repo, so every clone gets the same behaviour and
   a change to it shows up in a diff.

## Using it

1. Open Copilot Chat and pick `route-anthropic` in the agent dropdown.
2. VS Code applies the `model:` line from the agent file, so the model picker should switch
   to Claude Sonnet 5.5 by itself. Leave it alone.
3. **Do not choose Copilot Fusion.** Fusion picks or combines models itself, which
   conflicts with the explicit routing.
4. Talk normally. The routing agent splits the request and delegates.

The workers are hidden, so none of them can be picked to keep a whole chat on one model.

## Set it up in VS Code

1. Use a recent VS Code with the GitHub Copilot Chat extension, signed in to an account
   that has access to the three models.
2. Open this repo as the workspace folder, so VS Code finds `.github/agents/`. Check that
   `route-anthropic.agent.md`, `plan-opus.agent.md`, `code-sonnet.agent.md` and
   `run-haiku.agent.md` are all there.
3. Open Chat and choose `route-anthropic` from the agent dropdown. If it is missing, see
   Troubleshooting below.
4. Confirm the model picker now shows Claude Sonnet 5.5.
5. Run the test prompt below and check the result.

### Test prompt

Paste this into a chat with `route-anthropic` (or another `route-*` agent) selected:

```text
Do these three steps, then output a table of step, agent, model.
1. Plan whether this repo should add a CHANGELOG.md.
2. List the files in .github/agents and report git status verbatim.
3. Add a one-line note to TASKS.md and run python3 scripts/readme_check.py --text-only.
```

Expected routing:

| Step | Should go to | Why |
|---|---|---|
| 1. Plan whether to add a CHANGELOG.md | `plan-opus` | A trade-off, so reasoning. |
| 2. List files, report git status | `run-haiku` | Mechanical. |
| 3. Edit TASKS.md and run the check | `code-sonnet` | An edit followed by a run. |

Step 3 changes `TASKS.md`. Revert it afterwards if you only ran this as a test.

### How to verify which model ran

**Look at the subagent entries in the chat UI, not at the table the routing agent prints.**
In the test run, none of the subagents could say which model it was running on, so the
routing agent's table is its own claim and is not proof. In the Chat view, each subagent shows
an indicator in the main conversation, and **Open Subagent** (when available) opens the
delegated conversation so you can see its model and tool calls. The setting
`chat.subagents.showCreditUsage` adds credit usage to the indicator and its hover details.
It is off by default.

## Model combinations

`route-anthropic` is the all-Claude baseline. Four more entry points route the same three roles
to other models, so combinations can be compared on real work. Each one shows in the agent
dropdown as `route-<name>`:

| Agent | Routes with | Plans | Writes code | Runs commands |
|---|---|---|---|---|
| `route-anthropic` | Claude Sonnet 5.5 | Claude Opus 5.5 | Claude Sonnet 5.5 | Claude Haiku 5.5 |
| `route-balanced` | Claude Sonnet 5.5 | Claude Opus 5.5 | GPT-6.2 Sol, then Claude Sonnet 5.5 | GPT-6 Luna |
| `route-quality` | Claude Opus 5.5 | GPT-6.3 Astra | Claude Opus 5.5 | Claude Haiku 5.5 |
| `route-lean` | Gemini Helium | GPT-6.2 Sol | GPT-6.2 Sol | MAI Code 2 Flash |
| `route-openai` | GPT-6.2 Sol | GPT-6.3 Astra | GPT-6.2 Sol | GPT-6 Luna |

In `route-balanced`, GPT-6.2 Sol takes code first and Claude Sonnet 5.5 takes front end
work, refactors across many files, and any step Sol comes back stuck on. A step is
escalated once at most.

Why these four, as of December 2026:

- **Copilot bills per token**, so what a model costs per finished task matters more than
  its list price. GPT-6.2 Sol and Claude Sonnet 5.5 have the same list price, but Sol used
  far fewer tokens per task in public agentic coding benchmarks, a few points behind on
  score. That is the bet `route-balanced` makes.
- **Claude Haiku 5.5 costs five times as much above 100K input tokens.** GPT-6 Luna has
  the same base price and holds it to 272K, which suits runners that read long logs.
- **GPT-6.3 Astra and Gemini Helium are new** (11 and 18 December 2026) and most of their
  scores are vendor-reported. `route-quality` and `route-lean` are trials, not defaults.

Compare them on the same task, with `chat.subagents.showCreditUsage` on, and read the
credit figure on each subagent entry.

### Where the combination agents come from

Every agent is generated. The only hand-written sources are the role files
`planner.md`, `developer.md` and `runner.md` in [scripts/roles/](../scripts/roles/), which
are plain files and not agents. [scripts/build_agents.py](../scripts/build_agents.py)
copies each role's instructions and tools onto the models listed in `WORKERS`, and writes
one routing agent per combination. Each generated file says so on its first line under
the header.

| Kind | Name | Example | Picked from the dropdown |
|---|---|---|---|
| Entry point | `route-<combination>` | `route-balanced` | Yes |
| Worker | `<role>-<model>` | `plan-astra`, `code-sol`, `run-luna` | No, `user-invocable: false` |

Workers are hidden so the dropdown lists only entry points. The names leave out version
numbers on purpose, so an upgrade changes a `model:` line and not every routing table.

To change how a role behaves, edit its file in `scripts/roles/`, then rebuild. To
add a combination or swap a model, edit `STACKS` or `WORKERS` in the script, then
rebuild. CI fails if the generated files are out of date.

```bash
python3 scripts/build_agents.py
python3 scripts/build_agents.py --check
```

Every non-Claude worker lists a Claude model of the same tier as its second `model:`
entry. If VS Code treats an unrecognised name as unavailable, the agent falls back to
Claude rather than to whatever the picker shows. That fallback behaviour is not
confirmed, so check the subagent's model in the chat UI the first time each one runs.

## Changing a model

When a newer model appears, change it in one place: the model constants and `WORKERS`
or `STACKS` in [scripts/build_agents.py](../scripts/build_agents.py), then run
`python3 scripts/build_agents.py`. The role files in `scripts/roles/` carry no model
line, so there is nowhere else to edit.

The value must match a string VS Code accepts. To see the accepted strings, open an
`.agent.md` file, put the cursor after `model:` and press Ctrl+Space. The autocomplete
list shows them. `model:` also accepts a list, which VS Code reads as a preference order,
so a fallback can be named:

```yaml
model: ['Claude Opus 5.5 (copilot)', 'Claude Sonnet 5.5 (copilot)']
```

If the value does not match, VS Code silently uses whichever model is currently selected,
with no error. A mistyped line therefore looks like it works. After any edit to a `model:`
line, check the model of that subagent in the chat UI.

## What is verified and what is not

**Confirmed against the VS Code documentation** (custom agents, custom agent file
reference and use subagents pages):

- Selecting a custom agent applies the first available model in its `model:` field, and
  the field can be a string or a list in preference order.
- With the default `model-policy: preferred`, you can still pick another model, and your
  choice stays for that conversation. `model-policy: required` limits the picker to the
  agent's list. These agents do not set it.
- A worker agent can be used as a subagent as long as `disable-model-invocation` is not
  set to `true`. These agents leave it unset.
- `chat.subagents.showCreditUsage` exists and is off by default.

**Not confirmed. Treat as open:**

- **The exact `model:` strings.** They were derived from the picker labels plus
  `(copilot)` and have not been checked against the autocomplete list. This applies even
  more to the non-Claude names used by the `route-*` agents (`GPT-6.3 Astra`,
  `GPT-6.2 Sol`, `GPT-6 Luna`, `Gemini Helium`, `MAI Code 2 Flash`). The docs say the
  accepted form depends on the harness: Copilot completions insert runtime model IDs, while
  the Local harness uses `<model name> (<vendor>)` display names. Use autocomplete as the
  authority.
- **The `agents:` and `tools: ['agent']` lines in the `route-*` agents.** The docs describe this
  coordinator allowlist as a Local harness feature, and say the Copilot harness uses its
  own `task` tool for delegation. The docs also say the Local harness is deprecated and
  will be removed in February 2027. Which harness your chat uses, and whether the
  allowlist is enforced there, has not been checked.
- **A setting called `chat.customAgentInSubagent.enabled`.** It was suggested earlier from
  memory. It does not appear in the custom agents, file reference or subagents pages, and
  it is not in the user `settings.json` on the machine this was written on. Do not set it
  on the strength of this repo. Two real subagent settings do exist, and neither is needed
  here: `chat.subagents.showCreditUsage` and
  `chat.subagents.allowInvocationsFromSubagents` (lets a subagent call another subagent,
  which this setup does not do).
- **Cost tier checks.** For Local, the docs say a model explicitly requested for a subagent
  is checked against the main model's cost tier. Whether `plan-opus` on Opus, started by a
  `route-anthropic` on Sonnet, is affected has not been checked. The chat UI will show it if it
  is.

## Troubleshooting

**A `route-*` agent is not in the agent dropdown.**
Confirm the workspace folder is the repo root, so `.github/agents/` is visible, and check
the file for frontmatter errors. The VS Code docs list file errors and `user-invocable:
false` as the usual causes.

**The routing agent does the task itself instead of delegating.**
Ask for it explicitly: "hand step 2 to run-haiku". Then check the tool activity in the chat
to tell actual delegation from a reply that only describes it. This is the symptom listed
in the VS Code docs for the main agent not delegating.

**Subagents never run.**
Check the VS Code Copilot Chat documentation for the current subagent and custom agent
settings, and for which harness the chat is using, since the delegation tools differ by
harness.

**Every subagent shows the same model.**
A `model:` value did not match what VS Code accepts, and it fell back to the selected
model. Re-pick the value from the Ctrl+Space autocomplete list.

**Opus is used for something trivial.**
The routing agent tagged a mechanical step as planning. Say which agent the step belongs to,
and if it keeps happening, tighten the descriptions of that kind of work (`PLAN_WORK`,
`CODE_WORK`, `RUN_WORK`) in [scripts/build_agents.py](../scripts/build_agents.py) and
rebuild.
