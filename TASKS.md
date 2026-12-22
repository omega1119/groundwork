# Tasks

The working list. Carries the reasoning, not just the checkboxes, because the reason a
task exists is the part that gets lost.

Anything discovered and deferred lands here in the same turn it was discovered, with why
it was deferred. A deferred task with no reason gets silently dropped.

## Now

- [ ] Replace `.github/copilot-instructions.md` with instructions for this project.
- [ ] Replace `README.md` using `templates/README.template.md`.
- [ ] Write `docs/spec.md`, or note in one line why this project does not need one.

## Next

- [ ] Check the non-Claude `model:` strings in `scripts/build_agents.py` against the
  Ctrl+Space list in an `.agent.md` file, then rebuild. They were written from model
  names, and a wrong one silently falls back.
- [ ] Run the test prompt in `docs/model-routing.md` once on each `route-*` agent and
  compare the credit usage per subagent with `route-balanced`, the current default.
  Revisit the default if another route does the work as well at lower cost.

## Deferred

- [ ] <task>. Deferred because <reason>. Revisit when <trigger>.

## Done

- [x] Cloned the template.
- [x] Model routing tested.
