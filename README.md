# Groundwork

A starting repo for agent-built projects. It carries the instructions, skills and templates
that get an AI coding agent to finish the job properly: not just working code, but a README
a stranger can follow from a fresh clone to a running project. Use it for anything from a
one-file Python script or a notebook to a landing page or a deployed Azure web app.

The thing it actually fixes: agents write good code and then describe how to run it from
memory. Groundwork makes the setup instructions a checked artefact. Every command in a
README has to have been executed, and `scripts/readme_check.py` fails the build on
placeholders, missing sections, an install line pointing at a file that does not exist, a
notebook with no kernel step, em dashes, and invisible Unicode characters.

## Requirements

| Thing | Version | Check with |
|---|---|---|
| Python | 3.9 or newer, for the checker only | `python3 --version` |
| Git | any | `git --version` |
| VS Code with GitHub Copilot | current | Copilot Chat sidebar opens |

Nothing to install. `scripts/readme_check.py` uses the standard library alone, so it runs
before any environment exists.

## Quickstart

This repo is registered as a GitHub template, so with the GitHub CLI:

```bash
gh repo create my-project --template omega1119/groundwork --private --clone
cd my-project
code .
```

Without `gh`, clone it and start the history over:

```bash
git clone https://github.com/omega1119/groundwork.git my-project
cd my-project
rm -rf .git && git init
code .
```

Then in Copilot Chat:

```text
/new-project a script that pulls my Strava activities and charts weekly distance
```

The agent picks a track, scaffolds it, creates the environment, runs it, writes the README
from the template with real values, and verifies:

```bash
python3 scripts/readme_check.py
```

Success looks like `ok   README.md`. Anything else lists the exact lines to fix.

## Usage

Four slash commands, defined in `.github/prompts/`:

| Command | What it does |
|---|---|
| `/new-project` | Classifies the request, scaffolds, sets up the environment, runs it, writes and verifies the README. |
| `/update-readme` | Re-derives the README from the code, runs every documented command, reports what had drifted. |
| `/write-spec` | Turns a vague idea into `docs/spec.md` before any code exists. |
| `/new-infra` | Scaffolds `infra/` in Bicep or Terraform, records which and why, gates on build, lint and what-if. |

`.github/agents/` holds 18 agent files in three groups:

- **Hand-written, 4.** `planner` (read-only planning and review), `developer` (writes and
  runs code), `runner` (runs commands and reads files, does not edit) and `shipwright`
  (builds a project and will not report it done until the README has been verified). All
  four can be picked from the agent dropdown. The first three are the source of truth for
  how each role behaves.
- **Routing agents, 5.** `route-anthropic`, `route-balanced`, `route-quality`, `route-lean`
  and `route-openai`. Each one splits a request and hands every step to a worker, and
  edits nothing itself. They are generated and show in the dropdown.
- **Workers, 9.** `plan-opus`, `plan-astra`, `plan-sol`, `code-sonnet`, `code-sol`,
  `code-opus`, `run-haiku`, `run-luna` and `run-mai-flash`. Each is a copy of `planner`,
  `developer` or `runner` set to a different model. They are generated and hidden from the
  dropdown (`user-invocable: false`), so only a `route-*` agent can call them.

### Model routing

**For work in this repo, start chats from the `route-anthropic` agent.** It is the
intended default entry point: it sends planning to Opus, code to Sonnet and mechanical work
to Haiku, so you never switch the model picker by hand. Without a `route-*` agent the whole
chat runs on one model. To keep a whole chat on one model on purpose, pick `planner`,
`developer` or `runner` directly.

VS Code has no setting that maps task types to models. This repo uses custom agents, one
per role and model, and each `route-*` agent hands every step to the right one as a
subagent. The default combination:

| Agent | Model | Does |
|---|---|---|
| `route-anthropic` | Claude Sonnet 5.5 | Splits the request and routes it. Edits nothing. |
| `plan-opus` | Claude Opus 5.5 | Planning, architecture, trade-offs, reviews. Read-only. |
| `code-sonnet` | Claude Sonnet 5.5 | Writes and edits code, tests and docs, and runs them. |
| `run-haiku` | Claude Haiku 5.5 | Runs commands, reads files, reports git state. Does not edit. |

To compare other mixes of models, pick another `route-*` agent:

| Agent | Routes with | Plans | Writes code | Runs commands |
|---|---|---|---|---|
| `route-anthropic` | Claude Sonnet 5.5 | Claude Opus 5.5 | Claude Sonnet 5.5 | Claude Haiku 5.5 |
| `route-balanced` | Claude Sonnet 5.5 | Claude Opus 5.5 | GPT-6.2 Sol, then Claude Sonnet 5.5 | GPT-6 Luna |
| `route-quality` | Claude Opus 5.5 | GPT-6.3 Astra | Claude Opus 5.5 | Claude Haiku 5.5 |
| `route-lean` | Gemini Helium | GPT-6.2 Sol | GPT-6.2 Sol | MAI Code 2 Flash |
| `route-openai` | GPT-6.2 Sol | GPT-6.3 Astra | GPT-6.2 Sol | GPT-6 Luna |

In `route-balanced`, Sol takes code first and Sonnet takes front end work, refactors across
many files, and any step Sol comes back stuck on. A step is escalated once at most. The
reasoning behind each mix is in
[docs/model-routing.md](docs/model-routing.md#model-combinations).

To use it, open Copilot Chat, pick `route-anthropic` in the agent dropdown, and leave the
model picker on Claude Sonnet 5.5, which VS Code selects from the agent file. Do not choose
Copilot Fusion, because it picks models itself and conflicts with the routing.

Do not edit the generated files by hand, because a rebuild overwrites them. To change how a
role behaves, edit `planner`, `developer` or `runner`. To swap a model or add a
combination, edit `WORKERS` or `STACKS` in `scripts/build_agents.py`. Then rebuild, and
check that nothing is stale (CI runs the same check):

```bash
python3 scripts/build_agents.py
python3 scripts/build_agents.py --check
```

The check prints `ok, 14 generated agents match their sources` when the 5 routing agents
and 9 workers are current. Otherwise it lists each file as `missing`, `stale` or
`orphaned`.

Two things are not confirmed: the exact `model:` strings (check them with Ctrl+Space after
`model:` in an agent file), and which VS Code settings subagent delegation needs. The full
setup steps, a test prompt, how to verify which model ran, and troubleshooting are in
[docs/model-routing.md](docs/model-routing.md).

Check a README at any time, from anywhere in the repo:

```bash
python3 scripts/readme_check.py                     # ./README.md
python3 scripts/readme_check.py apps/*/README.md    # several at once
```

It prints one line per file and, on failure, the specific problem and line number:

```text
FAIL README.md
  - missing required sections: Configuration
  - line 34: unfilled placeholder <entry-point.py>
  - Quickstart installs requirements.txt, which does not exist in this folder
```

Set up a Python environment with the same commands the README documents:

```bash
bash scripts/bootstrap.sh
```

## Project layout

| Path | What it is |
|---|---|
| `.github/copilot-instructions.md` | Always loaded. The definition of done, how to build, the layout, the conventions that bite. |
| `AGENTS.md` | The same pointer for agents that do not read Copilot's file. |
| `CLAUDE.md` | Imports `AGENTS.md` and the Copilot file, because Claude Code reads neither directly. |
| `.github/skills/project-bootstrap/` | How to start anything, with a reference per track: script, notebook, static site, CLI, web app, Azure. |
| `.github/skills/readme-writer/` | The README contract and the rule that documented commands must be run. |
| `.github/skills/spec-first/` | Turning a vague request into a spec, and when not to bother. |
| `.github/skills/iac-templating/` | Bicep or Terraform under `infra/`, Azure Verified Modules first, with a reference for each language. |
| `.github/skills/design-taste-frontend/` | Vendored. Landing pages and redesigns that do not look templated. |
| `.github/skills/swiftui-expert-skill/` | Vendored. SwiftUI state, performance and iOS 26/27 API migration. |
| `.github/skills/vendored.json` | Pins each vendored skill to an upstream commit. Never hand-edit a vendored directory. |
| `.github/instructions/` | Auto-applied rules scoped by glob: Python, Markdown, notebooks, shell, web UI. |
| `.github/prompts/` | The four slash commands. |
| `.github/agents/shipwright.agent.md` | Hand-written. An agent that refuses to finish on unverified docs. |
| `.github/agents/planner.agent.md`, `developer`, `runner` | Hand-written. The three roles that model routing is built from. Edit these to change how a role behaves. See [docs/model-routing.md](docs/model-routing.md). |
| `.github/agents/route-*.agent.md` | Generated. The 5 routing agents, one per model mix. Start chats from `route-anthropic`. Do not edit by hand. |
| `.github/agents/plan-*`, `code-*`, `run-*` | Generated. The 9 hidden workers, each a copy of a role on a specific model. Do not edit by hand. |
| `.github/workflows/checks.yml` | CI: the README contract, ruff, pytest. |
| `templates/README.template.md` | The section order every README follows. |
| `templates/spec.template.md` | Problem, success criteria, non-goals, rejected alternatives. |
| `templates/quickstart/` | Copy-paste setup blocks: Python venv, notebook, static site, Node, Docker, Azure, infrastructure. |
| `templates/env.example` | Copy to `.env.example` when the project reads environment variables. |
| `scripts/readme_check.py` | The checker. Standard library only. |
| `scripts/bootstrap.sh` | Creates `.venv`, installs, prints the commands the README should show. |
| `scripts/build_agents.py` | Generates the 5 `route-*` agents and 9 hidden workers from `planner`, `developer` and `runner`. `STACKS` and `WORKERS` in it set the models. `--check` reports drift. Standard library only. |
| `scripts/vendor_skills.py` | Refetches the vendored skills at their pinned commits. Standard library only. |
| `ruff.toml` | Lint and format settings, at 100 columns to match `.editorconfig`. |
| `docs/model-routing.md` | Why and how Opus, Sonnet and Haiku are used per task, and the VS Code setup. |
| `docs/spec.md`, `docs/decisions/` | The spec, and numbered decision records. |
| `docs/review-checklist.md` | Questions to put to a diff before calling it done. |
| `TASKS.md` | The working list, with the reasoning behind each item. |

## Configuration

Groundwork itself has none. There is nothing to set before using it.

Projects built from it copy `templates/env.example` to `.env.example`, list every key there
with a dummy value, and keep the README's Configuration table in agreement with what the
code actually reads.

## Development

```bash
python3 scripts/readme_check.py               # this README passes its own checker
python3 scripts/readme_check.py --text-only   # em dashes, hidden characters, all .md
bash -n scripts/bootstrap.sh                  # syntax check the shell script
python3 scripts/vendor_skills.py --check      # vendored skills match their pinned commits
python3 scripts/build_agents.py --check       # generated agents match their sources
```

Two skills come from other repositories, pinned by commit in
[.github/skills/vendored.json](.github/skills/vendored.json) and fetched by
`scripts/vendor_skills.py`. Each carries a `PROVENANCE.md` and the upstream MIT licence as
`LICENSE.upstream`. Do not edit those directories by hand, a refresh overwrites them. To
change how a vendored skill behaves, add a rule under `.github/instructions/`, which wins.
That is what
[.github/instructions/webui.instructions.md](.github/instructions/webui.instructions.md)
does: it holds the frontend skill to Tailwind rather than letting it reach for Material or
Carbon.

Lint and format, using the version CI pins:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install ruff==0.16.4
.venv/bin/ruff check .
.venv/bin/ruff format --check .
```

CI runs the checker against every `README.md` in the repo except the templates, then runs
`--text-only` over every markdown file except the vendored skills (which follow upstream
style), plus ruff and pytest when there is anything for them to do. Ruff is pinned to the
same version in [.github/workflows/checks.yml](.github/workflows/checks.yml), because an
unpinned formatter turns someone else's release into a red build on a commit that changed
nothing.

Ruff is configured in [ruff.toml](ruff.toml) rather than `pyproject.toml`. That is not a
style preference: a `pyproject.toml` at the root would make `readme_check.py` classify this
repo as a Python project and then fail its own README for having no venv in the Quickstart.

Changing the contract means changing three files together, or the checker and the docs
drift apart: `scripts/readme_check.py`, `templates/README.template.md`, and the contract
table in `.github/skills/readme-writer/SKILL.md`.

## Adapting it for a real project

1. Rewrite `.github/copilot-instructions.md` for the project. Keep the writing style,
   definition of done and "How to build it" sections, replace everything else. Keep it
   short, it is loaded on every request, and a file nobody reads to the end is worse than
   a shorter one.
2. Replace this README using `templates/README.template.md`.
3. Write `docs/spec.md`, or note in one line why the project does not need one.
4. Delete the tracks in `.github/skills/project-bootstrap/references/` that do not apply.
5. Add project-specific traps to the "conventions that bite" section as you hit them. That
   section is the highest-value part of the file, because it is the only place that knows
   what already went wrong here.

## How it works

Four layers, each loaded at a different time:

```mermaid
flowchart TD
  A["copilot-instructions.md<br/>always loaded, kept short"] --> B["instructions/*.instructions.md<br/>auto-applied by file glob"]
  A --> C["skills/*/SKILL.md<br/>loaded on demand by description"]
  C --> D["templates/ and references/<br/>read when a skill needs them"]
  A --> E["readme_check.py<br/>enforces it in CI"]
```

The split matters. Everything in the always-loaded file competes for attention with the
user's actual request, so detail lives in skills and gets pulled in when relevant. The
checker exists because instructions alone are a suggestion: an agent that skips the README
step is caught by CI rather than by a reader three weeks later.

## License

MIT. See [LICENSE](LICENSE).

Projects you build from this template are yours. Nothing here asks you to keep the
licence, the attribution or any of these files once the template has been adapted.

