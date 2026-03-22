# Kickstart Prompt — tomo

Last updated: 2026-03-22
Maintained by `scripts/update_kickstart.py` — do not edit manually.

---

## Paste this at the start of the next session:

```
Repo: tomo — continuing from previous session.

## Last completed (2026-03-22)
Wave 1 features #1-#4 complete (57 tests passing). OPF parser fully implemented with identifiers, cover detection, all fields. Main is clean.

## Repo: tomo
## Date: 2026-03-22

## Current branch
main

## Open PRs
  (none)

## Last 3 commits
  4b8655d Merge pull request #8 from rafaelsmoreno/chore/consolidate-claude-md
  a908e19 chore(claude): consolidate CLAUDE.md — merge root into .claude/, delete root
  3df8b9c chore(claude-md): Phase 3 — replace verbatim L1 duplicates with pointer comments (#7)

## Start here: Wave 1 Feature #5: scan-library.ts implementation. Wave 1 Feature #6: reading-state.ts.

- Read TOMO-SESSION.md (gitignored) for wave/feature status
- Check npm run test:run to confirm all 57 tests still pass
- Start Feature #5: implement lib/calibre/scan-library.ts stub

## Persistent context
- TOMO-SESSION.md (gitignored at repo root) is the primary session-continuity artifact — update it every session
- Never write to metadata.db or metadata.opf. Never place files in per-book dirs. Never store identity by folder path.
- TypeScript strict mode non-negotiable. Path alias @/ -> src/. No any.
- Wave rule: never start next feature until current PR is merged. One feature in flight at a time.
- 14 waves, ~93 features total. Full roadmap in Tomo Roadmap — Granular Breakdown.md at /projects/ root.

## Blockers / Watch out
none
Do not ask about optional parameters. Start working.
```
