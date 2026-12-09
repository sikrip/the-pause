# /implement-change — reference

Lookup material only: the config schema, how a rework spec is parsed, the subagent prompt, the state file and HITL detection. The procedure — what runs when, what halts, what each user answer does — lives in [SKILL.md](SKILL.md) and is not restated here. A rule that appears in both files will drift; if you find one, SKILL.md is right and this copy is deleted.

## Configuration

The skill reads a project-level config file. **Every field is optional** — without a config the skill falls back to the defaults listed below.

### Path

`<repo-root>/.implement-change.config.json`

(or `<repo-root>/.claude/implement-change.config.json` if the repo keeps `.claude/` un-gitignored). The repo-root path wins if both exist.

The state file at `.claude/implement-change-state.json` stays gitignored — it's per-developer-per-session and must never be committed.

### Schema

```json
{
  "default_feature": "graph-improvements",
  "integration_branch": "develop",
  "tests": {
    "unit":        { "all": ".venv/bin/pytest -m 'not integration and not e2e' -q",
                     "select": ".venv/bin/pytest {tests} -q" },
    "integration": { "all": ".venv/bin/pytest -m integration -q",
                     "select": ".venv/bin/pytest {tests} -q" },
    "e2e":         { "all": ".venv/bin/pytest tests/e2e -q",
                     "select": ".venv/bin/pytest {tests} -q" }
  },
  "features": {
    "graph-improvements": {
      "issue_dir": "docs/features/graph-improvements/issues/",
      "context_docs": [
        "docs/features/graph-improvements/prd.md"
      ],
      "feature_branch_template": "feature/{feature}",
      "rework_branch_template": "rework/{feature}",
      "commit_template": "{nn}: {title}"
    }
  }
}
```

The `features` map is keyed by change name in both lanes — a rework ticket key (`PROJ-123`) is a valid key.

### Field semantics + defaults

| Field | Default | Notes |
|---|---|---|
| `default_feature` | unset | When unset, the skill uses single-change auto-detect or requires a positional change-name arg. |
| `integration_branch` | `develop` | The branch the change branch was cut from in the planning session and the merge request will target. How it is resolved to a ref is in SKILL.md's pre-flight. |
| `tests.<tier>.all` | see below | Runs the whole tier. |
| `tests.<tier>.select` | the tier's `all` with `{tests}` appended | Runs named test files in that tier. `{tests}` is replaced by the space-separated paths. |
| `test_command` / `test_command_all` *(legacy)* | unset | Pre-tier config, read only when `tests` is absent so existing configs keep working. What each runs is in SKILL.md's "Test tiers" section. |
| `features.<name>.issue_dir` | `docs/features/<name>/issues/` (falls back to `temp/issues/<name>/`) | Feature lane only. Directory containing the issue stubs. |
| `features.<name>.context_docs` | feature lane: auto-discover `docs/features/<name>/prd.md`, falling back to `temp/prds/<name>_prd.md` and `docs/<name>*.md`; rework lane: `docs/rework/<name>/ticket.md` | Paths attached to every subagent prompt. |
| `features.<name>.feature_branch_template` | `feature/{feature}` | Branch template in the feature lane. Placeholder: `{feature}` (the change name). |
| `features.<name>.rework_branch_template` | `rework/{feature}` | Branch template in the rework lane. Placeholder: `{feature}` (the change name, i.e. the ticket key). |
| `features.<name>.commit_template` | `{nn}: {title}` | Template for the per-item commit subject line. Placeholders: `{nn}` (zero-padded item number), `{slug}` (kebab-cased title), `{title}` (the item's title), `{feature}` (change name). |

**No built-in test command.** With no `tests` block and no legacy keys, and for any tier a `tests` block leaves out, the user is asked for the command as SKILL.md's "Test tiers" section says.

With no config file at all: the integration branch is `develop`, the branch is `feature/<name>` or `rework/<name>`, the commit subject is `<NN>: <item title>`, and the change name comes from the argument or single-change auto-detect.

## Rework spec: step parsing

`docs/rework/<KEY>/ticket.md` is written by `to-rework`. The parts this skill reads:

- `## Acceptance` — the bar for the whole change. For rework it normally states that observable behaviour is unchanged and names the characterisation tests that define "unchanged". Attached to every subagent prompt.
- `## Steps` — one `### N. <title>` subsection per work item, `N` starting at 0. The body runs to the next `###` or the end of the section. `### 0.` is always the characterisation tests and must be present.

Each step body may carry the same markers as an issue stub (matched as "HITL detection" below says): `Type: HITL`, `Verification: HITL`, a `## Blocked by` line (ignored in the rework lane — steps are already ordered). Steps are never inferred from the ticket prose.

## Subagent prompt template

Tool call shape, one call per message:

```
Agent(
  subagent_type   = "general-purpose",
  run_in_background = false,
  description     = "Implement <NN>: <slug>",
  prompt          = <bundle>,
)
```

The `description` field stays short. The heavy briefing goes in `prompt`.

The `<bundle>` is assembled in this exact order:

1. **The work item.** Feature lane: the full issue stub text, inline. Rework lane: the spec's title line (`# <KEY> — <ticket title>`), the full `## Acceptance` section, then the full text of the current step, inline — in that order, so the subagent reads the bar before the task.
2. A context line. Resolve `<context_docs>` from config or auto-discovery. If non-empty, emit:
   ```
   Context: read <comma-separated paths> before starting. Read the project root CLAUDE.md too if present.
   ```
   If there are no context docs, just emit `Context: read the project root CLAUDE.md if present.`
3. The test guidance, inline:

   ```
   Use the /tdd skill for the red-green-refactor loop. You are unattended: where it
   says to confirm or get approval from the user, decide from the work item and name
   the decision in your return message.

   Tests follow the project's testing rules (.claude/rules/testing.md where present):
   each one names a domain scenario, not the structure of the code. If you cannot
   name a scenario in domain language, do not invent one from the production code:
   list it under "open questions" and the orchestrator will halt for the user.
   ```
4. The test-tier directive, inline. Substitute the resolved tier commands for this project:
   ```
   Tests are in three tiers:
   - unit        — no real IO, database, JVM, container, browser or network.
   - integration — real but local infrastructure, no external network.
   - e2e         — full stack, external services, real credentials.

   Follow the project's existing markers or paths where it has them. A test that
   builds a real session, container, driver or connection is integration however it
   is filed; mark or place it so the tier commands select it. Use the cheapest tier
   that can express the scenario.

   Commands:
     your own new tests:  <tests.<tier>.select>
     the whole unit tier: <tests.unit.all>

   The orchestrator runs the whole integration and e2e tiers once, at the end of the
   change, because they are slow: leave them to it. Report each new test file's tier
   in your final summary.
   ```
5. **Rework lane only** — the rework directive, inline (omit in the feature lane):
   ```
   This is a rework step. Observable behaviour must not change. The
   characterisation tests from step 0 are the definition of "unchanged": never
   modify, weaken or delete them. Run them before you finish, whatever tier they
   are in: <step-0 test files>. If one fails, the refactor is wrong, not the
   test. Their fixtures are protected the same way. A step after step 0
   normally adds no tests of its own. Do not widen
   scope beyond this step. If the step cannot be completed without changing
   behaviour, stop and report that as an unsatisfied acceptance criterion rather
   than changing it.
   ```
   For step 0 itself, replace the directive with:
   ```
   This is step 0 of a rework: write characterisation tests that pin the current
   behaviour of the code the later steps will refactor, at the boundaries the
   Acceptance section names. Do not modify production code. The tests must pass
   against the code as it is now; a failing test here means you have described
   behaviour the code does not have.
   ```
6. The in-place workflow directive:
   ```
   You are working in place on the branch the orchestrator checked out. Stay on it:
   no `git checkout`, `git switch`, `git branch` or other branch command, and no
   commit. Leave your changes uncommitted in the working tree. The orchestrator
   runs the tests and commits when they pass, and it halts the run if the branch
   or HEAD has moved.

   The planning files — the PRD, the issue stubs, the rework ticket, CONTEXT.md, the
   ADRs — are the bar your work is measured against, so they are not yours to edit,
   not even to tick an acceptance checkbox. Report which criteria you satisfied in
   your return message. If one is wrong or cannot be met, say so there.

   Hold your own diff to the project CLAUDE.md code-shape rules and name anything
   you left unresolved in your return message.
   ```
7. The return-message directive:
   ```
   Return in your final message: (1) one-paragraph summary of what was built,
   (2) the list of files you changed (paths only), (3) the list of new test files
   you wrote (paths only), (4) open questions, (5) any acceptance criteria you
   could not satisfy, (6) problems with the task or the environment that you had
   to work around — a missing fixture, a command that fails, a tool that is not
   installed, a work item that contradicts the code — or "none". Leave out branch
   names and commits: the orchestrator owns those.
   ```

### Push-back extension

When an item is respawned after `push back: <reason>`, the original bundle is extended with:

```
Previous attempt was rejected. Reason: <user's reason verbatim>.
Address this specifically before proceeding. Re-read the work item and the
relevant context docs. Start fresh — the working tree has been reset.
```

## State file

Path: `.claude/implement-change-state.json` (gitignored).

```json
{
  "feature": "PROJ-123",
  "lane": "rework",
  "spec": "docs/rework/PROJ-123/ticket.md",
  "feature_branch": "rework/PROJ-123",
  "integration_branch": "develop",
  "issues": {
    "00": { "status": "merged",        "commit": "abc123",
            "problems": ["pytest-xdist is not installed; ran the unit tier serially"] },
    "01": { "status": "in-review",     "halt_reason": "unit tier: 2 failures in test_orders_merge.py",
            "report": "<the agent's return message, verbatim>" },
    "02": { "status": "pending" }
  },
  "current_issue": "01",
  "updated_at": "2026-09-04T11:30:00Z"
}
```

`lane` is `feature` or `rework`; `spec` is the resolved spec path. The `issues` map holds items in both lanes (the key name is kept for compatibility with existing state files). Statuses: `pending` | `running` | `in-review` | `merged` (committed) | `done` (a HITL decision or out-of-repo action, no commit) | `skipped` | `hitl-pending` | `blocked-on-hitl` | `pending-verification`.

Optional fields: `report` holds the agent's return message for the item being verified, so its new test files, open questions and unsatisfied criteria survive into another session; `problems` lists what the item's agent reported as problems with the task or the environment, and stays after the item commits, for the end-of-run list; an item committed with `merge anyway` carries `"override": "<reason>"`; once the end-of-run gate has run the file carries `"tiers": {"integration": "passed", "e2e": "failed"}`, and a red tier there is the halt `--continue` resumes at when every item is finished. Otherwise `--continue` resumes at `current_issue`. Fix mode does not use this file.

## HITL detection

Both markers are matched at the start of a line, with or without bold on the label — the issue template writes `**Type:** HITL`, the rework template `Type: HITL`:

- **Decision gate:** `grep -E '^\*{0,2}Type:\*{0,2} +HITL'`
- **Verification gate:** `grep -E '^\*{0,2}Verification:\*{0,2} +HITL'`

An item is also a decision gate if its stub or step body contains `**HITL**` as a literal token, or a `## HITL` section header (a `#### HITL` header inside a step body counts too).
