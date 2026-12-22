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
| Python | 3.9 or newer, for the README, agent and vendoring scripts | `python3 --version` |
| Git | any | `git --version` |
| VS Code with GitHub Copilot | current | Copilot Chat sidebar opens |

The README checker, agent generator and skill vendor script use only the Python standard
library. They do not need a virtual environment.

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

In VS Code:

1. Open the repository root as the workspace folder, not a subfolder.
2. Install or enable GitHub Copilot Chat, as recommended in
   [.vscode/extensions.json](.vscode/extensions.json), and sign in with an account that has
   Copilot access. With the workspace open, Copilot picks up
   `.github/copilot-instructions.md`, applies rules from `.github/instructions/` to matching
   files, and loads skills from `.github/skills/` on demand. The workspace
   [.vscode/settings.json](.vscode/settings.json) enables prompt files with
   `"chat.promptFiles": true`.
3. Open Copilot Chat and choose a `route-*` agent from the agent picker. Use
   `route-anthropic` by default.
4. Type a slash command in the chat input. For example:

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

Run any of these slash commands from Copilot Chat and provide the request when prompted.
They are defined in `.github/prompts/`:

| Command | What it does |
|---|---|
| [`/new-project`](.github/prompts/new-project.prompt.md) | Scaffolds and runs the project, then writes and checks the README. |
| [`/update-readme`](.github/prompts/update-readme.prompt.md) | Updates the README from the code, runs its commands and reports what had drifted. |
| [`/write-spec`](.github/prompts/write-spec.prompt.md) | Turns an idea into `docs/spec.md` before writing code. |
| [`/new-infra`](.github/prompts/new-infra.prompt.md) | Creates or reviews `infra/` in Bicep or Terraform, records the language choice, runs validation and previews changes if credentials are available. |

### Model routing

In Copilot Chat, pick `route-anthropic` in the agent dropdown for work in this repo.
It is the default entry point. The five `route-*` agents split requests into steps and
delegate them to workers instead of editing files or running commands themselves.

The nine workers in [.github/agents/](.github/agents/) are hidden from the dropdown
(`user-invocable: false`). They are generated from three role files in
[scripts/roles/](scripts/roles/), which define their instructions and tools:

- `planner.md`: plans and reviews without editing or running commands. Workers:
  `plan-astra`, `plan-opus`, `plan-sol`.
- `developer.md`: edits code, tests and docs, and runs checks. Workers:
  `code-opus`, `code-sol`, `code-sonnet`.
- `runner.md`: runs commands, reads files and reports output without editing. Workers:
  `run-haiku`, `run-luna`, `run-mai-flash`.

The generated files configure these primary models and routing choices:

| Agent | Routes with | Plans | Writes code | Runs commands |
|---|---|---|---|---|
| `route-anthropic` | Claude Sonnet 5.5 | Claude Opus 5.5 | Claude Sonnet 5.5 | Claude Haiku 5.5 |
| `route-balanced` | Claude Sonnet 5.5 | Claude Opus 5.5 | GPT-6.2 Sol by default, Claude Sonnet 5.5 for selected tasks | GPT-6 Luna |
| `route-lean` | Gemini Helium, with GPT-6.2 Sol as fallback | GPT-6.2 Sol | GPT-6.2 Sol | MAI Code 2 Flash |
| `route-openai` | GPT-6.2 Sol | GPT-6.3 Astra | GPT-6.2 Sol | GPT-6 Luna |
| `route-quality` | Claude Opus 5.5 | GPT-6.3 Astra | Claude Opus 5.5 | Claude Haiku 5.5 |

`route-balanced` sends front end and UI work, refactors across many files, and steps Sol
cannot finish to `code-sonnet`. It escalates a step at most once. This is separate from the
model fallbacks in the worker files: `plan-astra` lists Claude Opus 5.5 as its fallback;
`plan-sol` and `code-sol` list Claude Sonnet 5.5; `run-luna` and `run-mai-flash` list Claude
Haiku 5.5.

Do not edit the generated files by hand. [scripts/build_agents.py](scripts/build_agents.py)
combines the role instructions and tools with model preferences in `WORKERS` to write the
workers. It uses `STACKS` to write the entry points, including each route's model and
worker assignments. Edit the role files to change behaviour, or the generator to change
models and routes. Then rebuild from the repository root and run the same check as CI:

```bash
python3 scripts/build_agents.py
python3 scripts/build_agents.py --check
```

The check prints `ok, 14 generated agents match their sources` when the 5 routing agents
and 9 workers are current. It exits with status 1 if any generated files are missing,
stale or orphaned, and lists those files. If the agent list still looks stale after
rebuilding, reload the VS Code window and open Copilot Chat again.

The table describes what the files configure, not what your Copilot session actually runs.
See [docs/model-routing.md](docs/model-routing.md) for VS Code setup, compatibility caveats
and how to verify which model ran.

Check the root README from the repository root:

```bash
python3 scripts/readme_check.py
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
| `.github/skills/project-bootstrap/` | Project setup for Python scripts, notebooks, static sites, Python CLIs, Python web apps and Azure. |
| `.github/skills/readme-writer/` | The README contract and the rule that documented commands must be run. |
| `.github/skills/spec-first/` | Turning a vague request into a spec, and when not to bother. |
| `.github/skills/iac-templating/` | Bicep or Terraform under `infra/`, Azure Verified Modules first, with a reference for each language. |
| `.github/skills/design-taste-frontend/` | Vendored from `Leonxlnx/taste-skill`. Design guidance for landing pages, portfolios and redesigns. |
| `.github/skills/swiftui-expert-skill/` | Vendored from `AvdLee/SwiftUI-Agent-Skill`. SwiftUI state, view composition, performance and iOS 26/27 API guidance. |
| `.github/skills/vendored.json` | Records the source, pinned commit and included files for each vendored skill. |
| `.github/instructions/` | Auto-applied rules scoped by glob: Python, Markdown, notebooks, shell, web UI. |
| `.github/prompts/` | The four slash commands. |
| `.github/agents/route-*.agent.md` | Generated. The 5 routing agents, one per model mix, and the only agents in the dropdown. Start chats from `route-anthropic`. Do not edit by hand. |
| `.github/agents/{plan,code,run}-*.agent.md` | Generated. The 9 hidden workers with role instructions and model preferences. Do not edit by hand. |
| `.github/workflows/checks.yml` | CI: README contract, Markdown text, generated-agent drift, Ruff lint and format, and pytest if `tests/` exists. |
| `.vscode/settings.json` | Workspace settings, including prompt files and Copilot subagent credit usage. |
| `templates/README.template.md` | The section order every README follows. |
| `templates/spec.template.md` | Problem, success criteria, non-goals, rejected alternatives. |
| `templates/quickstart/` | Copy-paste setup blocks: Python venv, notebook, static site, Node, Docker, Azure, infrastructure. |
| `templates/env.example` | Copy to `.env.example` when the project reads environment variables. |
| `scripts/readme_check.py` | The checker. Standard library only. |
| `scripts/bootstrap.sh` | Creates `.venv`, installs, prints the commands the README should show. |
| `scripts/roles/` | `planner.md`, `developer.md` and `runner.md`: source instructions and tools for the worker agents. |
| `scripts/build_agents.py` | Generates the 5 entry points from `STACKS` and the 9 workers from `WORKERS` and `scripts/roles/`. `--check` reports drift. |
| `scripts/vendor_skills.py` | Fetches vendored skills at their pinned commits. `--check` compares local provenance with the manifest. |
| `ruff.toml` | Lint and format settings, at 100 columns to match `.editorconfig`. |
| `docs/model-routing.md` | Model combinations, VS Code setup and troubleshooting. |
| `docs/repo-guide.md`, `docs/demo-infra.md` | Repository guide and Bicep walkthrough. |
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
python3 scripts/readme_check.py              # root README contract
python3 scripts/readme_check.py --text-only  # Markdown text outside vendored skills
bash -n scripts/bootstrap.sh                 # shell syntax
python3 scripts/vendor_skills.py --check     # vendored provenance matches the manifest
python3 scripts/build_agents.py --check      # generated agents match their sources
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

[CI](.github/workflows/checks.yml) checks `README.md` files outside `templates/`,
`node_modules/` and `.venv/`, scans Markdown outside vendored skills for em dashes and
invisible characters, and checks for generated-agent drift. It also runs Ruff lint and
format checks and runs pytest if `tests/` exists. The shell syntax and vendored-skills
checks above are local checks, not CI steps.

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

