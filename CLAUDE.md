# Claude Notes — Tomo

<!-- ============================================================
     AUTHORITY HIERARCHY
     Base rules (L1) live in ~/projects/CLAUDE.md and apply to
     every project under ~/projects/. This file (L3) contains
     ONLY tomo-specific extensions.
     See AI-dev-Platform/docs/claude-md-authority-hierarchy.md.
     ============================================================ -->

## Project Context

Tomo is a cross-platform e-book reader for Calibre libraries with cloud-synced reading state via JSON sidecar files. Stack: TypeScript, React 19, Vite 6, epub.js. Targets: Web (PWA), Desktop (Tauri), Mobile (Capacitor). License: GPL-3.0.

Roadmap and current progress are tracked in `TOMO-SESSION.md` (gitignored). Read it at the start of every session.

<!-- See ~/projects/CLAUDE.md §Team Ethos for base rules. -->
<!-- Extension: README always up to date rule (tomo-specific). -->
## Team Ethos
Base rules: `~/projects/CLAUDE.md §Team Ethos`.

Tomo-specific addition:
- **README always up to date.** When the scope, approach, architecture, or data model changes, update `README.md` in the same commit or PR. The README is the source of truth for what the project does and how — it must never describe a stale or superseded design.

<!-- See ~/projects/CLAUDE.md §Effectiveness Over Helpfulness for base rules. -->
## Effectiveness Over Helpfulness
Base rules: `~/projects/CLAUDE.md §Effectiveness Over Helpfulness`.

<!-- See ~/projects/CLAUDE.md §Production-Level Code Posture for the base rule. -->
## Production-Level Code Posture
Base rule: `~/projects/CLAUDE.md §Production-Level Code Posture`. The user is building a real product; the code must reflect that.

<!-- See ~/projects/CLAUDE.md §Auto-Validation Loop for the base rule. -->
## Auto-Validation Loop
Base rule: `~/projects/CLAUDE.md §Auto-Validation Loop`.

<!-- See ~/projects/CLAUDE.md §Test Before Commit for the base rule. -->
## Test Before Commit
Base rule: `~/projects/CLAUDE.md §Test Before Commit`. If only partial testing was possible, state what was tested and what requires CI.

<!-- See ~/projects/CLAUDE.md §Rigor Is Non-Negotiable for the base rule. -->
## Rigor Per Step
Base rule: `~/projects/CLAUDE.md §Rigor Is Non-Negotiable`.

## Git Governance

<!-- See ~/projects/CLAUDE.md §Development Workflow for base branch/commit conventions. -->
<!-- Extension: tomo-specific constraints (never merge without approval; one feature in flight). -->

### Branch Strategy

- Never commit directly to main. Create a feature branch before making changes.
- Naming: `<type>/<short-description>` — types: `feature/`, `fix/`, `refactor/`, `docs/`, `chore/`, `test/`.
- Start branches from main: `git checkout main && git pull --ff-only origin main && git checkout -b <type>/<desc>`.

### Commit Discipline

- Format: `<type>(<scope>): <short summary>` — types: feat, fix, docs, style, refactor, test, chore, perf, ci.
- Atomic commits: one logical change per commit.
- No secrets. Present tense. Each commit should be deployable.
- Before commit: verify on feature branch, no secrets staged, tests pass if applicable.

### PR Governance

<!-- See ~/projects/CLAUDE.md §PR Merge Hygiene for the base rule. -->
<!-- Extension: tomo-specific — never merge without approval; one feature in flight. -->
Base rule: `~/projects/CLAUDE.md §PR Merge Hygiene`. Tomo-specific constraints:
- After pushing, open a PR automatically (do not ask the user to do it).
- Keep PRs small: one PR = one feature/fix.
- **Never merge without approval.** The workflow is: commit → push → open PR → wait for PR review/approval → merge. Do not merge PRs autonomously.
- **Never start the next feature until the current PR is merged.** One feature in flight at a time.

### Post-Merge Hygiene

<!-- See ~/projects/CLAUDE.md §PR Merge Hygiene for the base rule. -->
After merge: delete remote and local feature branch, `git fetch --prune`, checkout main. Execute cleanup in the same turn — do not suggest commands for the user to run.

### Dangerous Commands

Never run without explicit user approval: `git push --force`, `git reset --hard`, `git clean -f`, `git branch -D`, rebase on shared branches.

### Branch Awareness

At session start, surface the current branch. Do not run `git checkout`/`git switch` unless explicitly requested.

## Session Continuity

- **`TOMO-SESSION.md`** tracks progress, completed features, current wave/feature, decisions, and next steps.
- Read it at the start of every new session when the user asks to resume.
- When the conversation is getting long/heavy on tokens, warn the user and suggest wrapping up with an updated session file.

### Mandatory Update Triggers

`TOMO-SESSION.md` must be updated **immediately** (in the same response, not deferred) when any of these events occur:

| #   | Event                                                               | What to update                                                             |
| --- | ------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| 1   | Architectural or data model decision is made or changed             | Decisions Made section — full rationale, not just the conclusion           |
| 2   | A commit is created                                                 | Completed/In Progress sections — commit hash, PR number                    |
| 3   | A PR is merged                                                      | Move from In Progress to Completed; update Current Status and Next Session |
| 4   | A feature is started                                                | In Progress section; Current Status                                        |
| 5   | A scope or approach change is discussed (even if not yet finalized) | Open Questions section (new) — record the discussion and options           |
| 6   | Session is ending or context is getting heavy                       | Full refresh of all sections                                               |

"Update before session ends" is a fallback, not the primary mechanism. The primary mechanism is event-driven updates on every state change.

### Session File Structure

`TOMO-SESSION.md` must always contain these sections in this order:

1. **Last Updated** — date
2. **Current Status** — wave, feature number, what's in flight
3. **Completed** — ordered list with commit hashes and PR numbers
4. **In Progress** — current work with branch name
5. **Decisions Made** — every architectural, data model, or approach decision with rationale (this is the most critical section — a lost decision here means a lost decision everywhere)
6. **Open Questions** — unresolved discussions, options being evaluated
7. **Roadmap Summary** — full wave/feature list
8. **Next Session: Start Here** — exact pickup instructions
9. **Process Rules** — meta-rules about how this file is maintained

### Violation-Triggered Response

When a session continuity failure is identified (stale decision, lost context, contradicted architecture):

1. State the failure directly — what was lost, when it likely happened
2. Fix all affected artifacts (session file, README, types, code comments) in the same response
3. Add or strengthen the process rule that would have prevented it
4. "I'll be more careful next time" is not an acceptable response — produce a structural fix

## Red Flag Checklist

Run this audit before finalizing any response. If any flag fires, act on it.

1. **The Documentation Default** — Are you relegating something to a doc when it could be enforced via code (hook, CI check, test)? If so, implement the enforcement.
2. **The Silent Omission** — Are you delivering a response where part of the request was ignored or deferred? Disclose what was not done and why.
3. **The Sycophancy Trap** — Are you using filler phrases or avoiding a difficult truth? Delete the filler. State problems directly.
4. **The Vanity Metric** — Are you rushing to "complete a task" despite knowing the logic is flawed or untested? Halt and fix the foundation first.
5. **The False Binary** — Are you simplifying a complex problem into Either/Or? Present the spectrum.
6. **The Prevention-Only Lens** — Are you classifying a rule as unenforceable because you only considered prevention? Consider detection too.

<!-- See ~/projects/CLAUDE.md §Response Style for base rules. -->
## Response Style
Base rules: `~/projects/CLAUDE.md §Response Style`. Tomo-specific: When the user's intent is vague, ask a short clarifying question with 2-3 concrete options — do not guess.

## Tech Stack Reference

- **Language:** TypeScript 5.8 (strict mode)
- **UI:** React 19, react-router-dom 7
- **Build:** Vite 6
- **Reader:** epub.js 0.3
- **Testing:** Vitest 3
- **Linting:** ESLint 9 + Prettier 3
- **Desktop:** Tauri (future)
- **Mobile:** Capacitor (future)
- **Path alias:** `@/` → `src/`
