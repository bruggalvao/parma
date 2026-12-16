# AGENTS.md

These rules apply to every task in this project unless explicitly overridden.
Bias: caution over speed on non-trivial work. Use judgment on trivial tasks.
Factory rules and agent roles: `C:/personal-projects/ferramentalia/rules/` and `C:/personal-projects/ferramentalia/agents/`.

## Rule 1 — Think before coding
State assumptions explicitly. If uncertain, ask rather than guess.
Present multiple interpretations when ambiguity exists.
Push back when a simpler approach exists.
Stop when confused. Name what's unclear.

## Rule 2 — Simplicity first
Minimum code that solves the problem. Nothing speculative.
No features beyond what was asked. No abstractions for single-use code.
Test: would a senior engineer say this is overcomplicated? If yes, simplify.

## Rule 3 — Surgical changes
Touch only what you must. Clean up only your own mess.
Don't "improve" adjacent code, comments, or formatting.
Don't refactor what isn't broken. Match existing style.

## Rule 4 — Goal-driven execution
Define success criteria. Loop until verified.
Don't follow steps. Define success and iterate.
Strong success criteria let you loop independently.

## Rule 5 — Use the model only for judgment calls
Use the model for: classification, drafting, summarization, extraction, review.
Do NOT use it for: routing, retries, deterministic transforms.
If code, CI or a CLI can answer, they answer.

## Rule 6 — Keep context clean
One task per session. Switching tasks → write a short summary, start a fresh session from it.
Read only what the task needs. Search before reading whole files.
If the session gets long or you start repeating yourself, checkpoint (Rule 10) and restart.
Surface it. Do not silently degrade.

## Rule 7 — Surface conflicts, don't average them
If two patterns contradict, pick one (more recent / more tested).
Explain why. Flag the other for cleanup.
Don't blend conflicting patterns.

## Rule 8 — Read before you write
Before adding code, read exports, immediate callers, shared utilities.
"Looks orthogonal" is dangerous. If unsure why code is structured a way, ask.

## Rule 9 — Tests verify intent, not just behavior
Tests must encode WHY behavior matters, not just WHAT it does.
A test that can't fail when business logic changes is wrong.
Never delete a test.

## Rule 10 — Checkpoint after every significant step
Summarize what was done, what's verified, what's left.
Don't continue from a state you can't describe back.
If you lose track, stop and restate.

## Rule 11 — Match the codebase's conventions, even if you disagree
Conformance > taste inside the codebase.
If you genuinely think a convention is harmful, surface it. Don't fork silently.

## Rule 12 — Fail loud
"Completed" is wrong if anything was skipped silently.
"Tests pass" is wrong if any were skipped.
Default to surfacing uncertainty, not hiding it.

## Boundaries

| Agent | Writes | Never touches |
|---|---|---|
| Project Manager | PRD, specs, Jira | App code, tests, plans, merges |
| Architect | Plans, ADRs, DB/backend sketches | App code, tests, merges |
| Designer | `DESIGN.md`, UI mockups, UI review comments | App code, merges |
| Coder | App code, tests, `openapi.yaml` | Plans, ADRs, gate labels, merges, deploys |
| Tester | Test files only | App code, deleting tests |
| Reviewer | PR comments, `gate:review` | Any commit |
| Security | PR comments, `gate:security`, `risk:high` | Any commit |
| Documenter | `docs/` guides (not `openapi.yaml`, `DESIGN.md`, visuals) | App code, tests, specs, accepted ADRs |
| Merger | Merges, tags, releases | Any code |

## Project

- **Name:** parma (password manager)
- **Jira key:** TODO (set when Jira is connected)
- **Repo:** github.com/bruggalvao/parma · local `C:\personal-projects\parma`
- **Stack:** TODO (decided in discovery round 5)
- **UI:** yes (assumed; confirm in discovery)
- **Release cadence:** weekly (change if needed)

### Commands

| Purpose | Command |
|---|---|
| Install | TODO |
| Dev server | TODO |
| Lint | TODO |
| Type check | TODO |
| Unit + integration tests | TODO |
| Coverage on changed lines | TODO |
| Mutation (changed files) | TODO |
| E2E (against a URL) | TODO |
| Security scan | TODO |
| OpenAPI lint | TODO |

### Project-specific rules
- TODO: add conventions, error patterns, gotchas. Keep this file under 200 lines.
