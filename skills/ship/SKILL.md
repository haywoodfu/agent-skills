---
name: ship
description: Implement a task end to end → self-verify → local code review → fix findings → commit → independent pre-push review → create PR. Use when asked to ship a ticket or task — invoked as /ship <ticket-or-task> in Claude Code (e.g. /ship ENG-123), $ship in Codex, or by an explicit request to run the ship pipeline. Works in any repository by discovering the project's own conventions, commands, and integration branch.
---

# Ship a Task End to End

## Task intake

The task is the text passed alongside the skill invocation (everything after
`/ship` or `$ship`), or the surrounding user request when the skill is
triggered implicitly. If no task can be identified, ask the user what to ship
and stop.

Complete the task end to end, following this pipeline. Do not skip or reorder
steps. If any step fails, fix the problem and re-run that step before moving
on — never carry a known failure forward.

## 0. Read the ticket (when referenced)

If the task references an issue in a tracker — a Linear id (e.g. `ENG-123`)
or linear.app URL, a GitHub issue (`#123` or a github.com/…/issues URL), a
Jira key or URL, or similar:

1. Fetch the issue — title, description, comments, and linked attachments —
   using whatever tooling the session has:
   - **Linear**: in Claude Code, load the Linear MCP tools via ToolSearch
     (query: "linear issue"); in Codex or other agents, use a configured
     Linear MCP server.
   - **GitHub Issues**: `gh issue view <number> --comments`.
   - **Jira / other trackers**: use a configured MCP server or CLI for that
     tracker.
2. Treat the ticket description and acceptance criteria as the task spec; the
   rest of the task text is supplementary instruction from the user.
3. If the tracker is not accessible or unauthenticated, say so and ask the
   user to either authenticate (Claude Code: run `/mcp`; Codex: add the
   tracker's MCP server to `~/.codex/config.toml`) or paste the ticket
   content, then stop until resolved — do not guess the requirements from the
   ticket id alone.

## 1. Discover project conventions

Before writing any code, learn how this project works. Read, when present:

- **Agent and convention docs**: `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`,
  and anything they link to (anti-pattern lists, directives, style guides,
  commit/PR conventions). Treat every documented constraint as a hard
  constraint for the rest of the pipeline.
- **Task runner**: `justfile`, `Makefile`, `package.json` scripts,
  `Taskfile.yml`, or equivalent — these define the project's canonical
  format, lint, check, build, and test commands.
- **CI workflows**: `.github/workflows/*.yml` (or the host's equivalent).
  The exact commands CI runs are the ground truth for step 4.
- **Project-local skills**: `.claude/skills/`, `.agent/skills/`,
  `.codex/skills/`. If a project skill covers part of this pipeline (running
  the app, language conventions, component reuse, design references), follow
  it in the relevant step instead of improvising.

Record for later steps: the integration branch PRs target, the format/lint
command(s), the check/build command(s), the test command(s) as CI runs them,
and any code-generation steps. If something essential cannot be discovered
(e.g. no CI and no task runner), ask the user rather than guessing.

## 2. Branch

Determine the integration branch — the branch feature PRs target. In order
of authority:

1. What `CLAUDE.md` / `AGENTS.md` / `CONTRIBUTING.md` say.
2. Where recent merged PRs target:
   `gh pr list --state merged --limit 20 --json baseRefName`.
3. The repo default branch:
   `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.

Create a new branch from the latest `origin/<integration-branch>`, named
`<git-user>/<ticket>-<short-slug>` (e.g. `alice/eng-123-fix-login-redirect`).
If the task has no ticket id, use a descriptive slug.

## 3. Implement (TDD)

- Re-read any convention docs discovered in step 1 that apply to the files
  you are touching; treat every entry as a hard constraint.
- If the ticket (or task text) contains a design link (e.g. figma.com) and
  the change touches UI, fetch the design spec before writing code — via a
  project design-reference skill if one exists, otherwise the design tool's
  MCP tools or REST API available in the session.
- Write the failing test first, then the minimal implementation, then
  refactor. If the change has no testable unit seam (e.g. pure markup), note
  the deviation and rely on runtime verification in step 4.
- Search for and reuse existing components, helpers, and patterns before
  creating new ones — prefer the project's shared UI/library packages over
  bespoke code.
- Follow the project's language and testing conventions (project-local
  skills, lint configs, style docs).
- Respect any documented compatibility constraints (API stability, mobile
  client back-compat, schema migration rules).

## 4. Self-verify

Run the project's own verification, in order; all must pass. Mirror CI
exactly — when a task-runner command and the CI command differ, run what CI
runs.

1. **Format and lint** — run the project formatter, then the check-mode
   command CI enforces (e.g. a `--check` variant). They are not always the
   same command; the CI one is authoritative.
2. **Compile / type-check at full scope** — the whole workspace, all
   features, all targets, exactly as CI does. Do NOT substitute narrower
   variants (a single package, default features only, one target) — they
   skip code CI compiles, and the failure will surface after the PR instead
   of now.
3. **Build any additional targets CI builds** that plain checks don't cover
   (wasm/browser bundles, Docker images, mobile targets).
4. **Regenerate generated artifacts** — if the change touches inputs to code
   generation (API schemas, FFI/bridge types, GraphQL/protobuf definitions,
   utility-CSS classes, snapshots, lockfiles), run the project's generator
   and commit the regenerated outputs. Builds often do not refresh these
   automatically; stale artifacts fail silently at runtime or in CI.
5. **Run the test suite** with the same runner and flags CI uses (e.g. if CI
   uses nextest with `--all-targets`, so do you).
6. **Runtime verification for UI/behavior changes**:
   - If a `verify` skill is available in the session (built into Claude
     Code), use it.
   - In Codex, use a browser-control or `playwright` skill for real-browser
     runtime checks, screenshots, or console inspection.
   - Otherwise follow the project's run-the-app skill or docs to build,
     launch, and log into the app; then drive the changed feature in a real
     running instance, capture a screenshot as evidence, check the
     console/logs for errors, and state an explicit PASS/FAIL verdict.
   - Tests and compile checks do not count as runtime evidence — only the
     running app does.

## 5. Local code review (before commit)

This pass is author-side: you review your own change before it lands, using
whatever review tooling the session has. However thorough it is, it never
counts as the step 7 gate — that gate requires a reviewer that has not seen
the code, reading the committed branch.

1. Review the full pending change before committing:
   - If a `code-review` skill is available in the session (built into Claude
     Code), run it on the current diff at medium effort.
   - In Codex, explicitly perform a code-review pass over the current diff:
     findings first, ordered by severity, with file:line references, focused
     on bugs, regressions, missing tests, and behavioral risks. If
     multi-agent tools are available, use a separate review subagent for
     larger or riskier diffs.
   - Otherwise, self-review the diff plus any new untracked files in two
     passes: (a) correctness — logic errors, missed edge cases, error
     handling, regressions in conditionally-compiled or feature-gated code;
     (b) quality — duplication vs existing helpers, dead code, API misuse.
     Record each finding with file:line and a CRITICAL/HIGH/MEDIUM/LOW
     severity.
2. Fix all CRITICAL and HIGH findings; fix MEDIUM findings when the fix is
   straightforward. Briefly justify any finding you decide not to fix.
3. After applying fixes, re-run step 4 (verification) to make sure nothing
   regressed.
4. If fixes were substantial, repeat the review once to confirm no new
   CRITICAL/HIGH findings.

## 6. Commit

- Commit only the task-scoped files — unrelated working-tree changes stay
  behind.
- Follow the project's documented commit conventions if any; otherwise use
  `<type>: <description>` with an optional body (types: feat, fix, refactor,
  docs, test, chore, perf, ci).
- Prefer `git commit -F - <<'EOF' ... EOF` for multi-paragraph messages.
- When a ticket is referenced, link it in the body using the tracker's
  convention (`Fixes ENG-123` for Linear; `Fixes #123` auto-closes GitHub
  issues).
- No attribution footer.

## 7. Pre-push review gate (blocking)

Step 5 was self-review of an uncommitted diff. This gate is a **separate model
reading the finished branch cold** — it is what catches what the author's own
review talked itself past. Nothing is pushed until the gate comes back clean.

1. Assemble the review input: the full branch diff
   (`git diff origin/<integration-branch>...HEAD`) plus the branch's commit
   history. Review the **branch range, not the working tree** — the change is
   already committed by now, so a review scoped to uncommitted changes would
   look at an empty diff and pass vacuously.
2. Hand it to a model that did not write the code:
   - Claude Code: spawn a review subagent (Agent tool) with a fresh context.
     The built-in `code-review` skill at medium effort also works, but confirm
     it is reviewing the whole `origin/<integration-branch>...HEAD` range and
     not just uncommitted work.
   - Codex / other agents: use a review subagent if the session has
     multi-agent tools; otherwise re-read the full branch diff yourself in a
     deliberate reviewer stance, judging the code as written.
   - Give the reviewer the diff and the ticket / task spec — **not** your
     account of why the code is correct. Explaining your reasoning to the
     reviewer defeats the point of the gate; let it read the code and
     disagree.
3. Require the review to return findings first, ordered by severity, each with
   a file:line reference — focused on bugs, regressions, missing tests,
   behavioral risks, and violations of the convention docs found in step 1.
4. Fix every CRITICAL and HIGH finding; fix MEDIUM findings when the fix is
   straightforward. For each finding you decline, state the reason — "the
   reviewer was wrong" is acceptable only with a concrete explanation of why.
5. After any fix: re-run step 4 (verification), commit the fix, then re-run the
   gate on the updated branch diff. Repeat until a gate run reports no
   CRITICAL/HIGH findings.
6. Report the gate outcome to the user — findings raised, what was fixed, what
   was declined and why — before pushing.

## 8. Push and create PR

1. Push with `git push -u origin <branch>` — only once step 7's gate is clean.
2. `gh pr create --base <integration-branch>` — use the integration branch
   discovered in step 2, never assume the repo default branch is the PR
   target (many projects merge features to a staging/develop branch and
   reserve main/master for releases). For the body, use the project's PR
   template (`.github/PULL_REQUEST_TEMPLATE.md`) or the structure documented
   in its convention docs; otherwise default to `Problem` / `Solution` /
   `Notes` sections.
   - If the repo is not hosted on GitHub, use the host's equivalent CLI
     (e.g. `glab mr create`) or ask the user how PRs are created.
3. Output the PR URL as the final result.
