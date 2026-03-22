@.claude/NEXT_SESSION.md

# Tomo — Agent Instructions

## Start Here

Read `TOMO-SESSION.md` (gitignored, at repo root) for current wave/feature status.
If `KICKSTART.md` exists at repo root, read it first.

---

## What Tomo Is

E-book reader for Calibre libraries. Points at an existing Calibre library folder and reads books/metadata directly — no import, no upload. Reading state and annotations stored as JSON sidecar files inside the Calibre library; any cloud drive syncing that folder automatically syncs across devices.

**README always up to date.** When scope, approach, architecture, or data model changes, update `README.md` in the same commit or PR.

## Stack

- **Language:** TypeScript (strict mode, `noUncheckedIndexedAccess` enabled)
- **UI framework:** React 19 with react-router-dom 7 | **Build:** Vite 6 | **Testing:** Vitest 3
- **XML parsing:** fast-xml-parser 5 | **EPUB rendering:** epub.js 0.3 (stub)
- **Target platforms:** Web (dev) → Desktop via Tauri → Mobile via Capacitor
- **Dev environment:** Docker (docker-compose.yml, Dockerfile) or native Node 22+

## Architecture — `.tomo/` Directory

All Tomo-managed state lives in `.tomo/` at the **Calibre library root** (not per-book dirs).
Rationale: Calibre's `rmtree` destroys per-book dirs on title/author rename. Library root is safe — verified against Calibre source (`database2.py`, `restore.py`).

```
Calibre Library/
├── .tomo/
│   ├── reading-state/<book-uuid>.json
│   └── annotations/<book-uuid>.json
├── metadata.db                  ← Calibre's — never modified by Tomo
└── Author/Title (ID)/
    ├── Book.epub
    └── metadata.opf             ← Tomo reads, never writes
```

Book identity = **Calibre UUID** from `metadata.opf`. Directory paths are volatile; UUIDs never change.

## Module Layout (`src/`)

| File | Status |
|---|---|
| `lib/calibre/parse-opf.ts` | ✅ Implemented + tested (57 tests) |
| `lib/calibre/scan-library.ts` | Stub — Wave 2 |
| `lib/reader/epub-reader.ts` | Stub — Wave 3+ |
| `lib/sync/reading-state.ts` | Stub — Wave 2 |
| `lib/sync/annotations.ts` | Stub — Wave 2+ |
| `components/`, `pages/` | Empty — Wave 2+ |

## Key Conventions

**TypeScript:** Strict mode non-negotiable. Path alias `@/` → `src/`. No `any`. Optional fields use `?`.

**OPF parsing:** Calibre ratings 0–10 → normalise to 0–5. UUID from `dc:identifier scheme="uuid"`. `dc:creator` with `opf:role` ≠ `"aut"` → skipped. Cover: `<guide><reference type="cover">` first, fallback to `<meta name="cover">` + manifest.

**Testing:** Tests in `src/__tests__/*.test.ts`. Fixtures in `src/__tests__/fixtures/`. Every new lib function needs a test file before done. Run: `npm run test:run` | type-check: `npm run check`.

**State files:** `version=1` for current schema; increment on breaking changes. `progress` is `0.0–1.0`. EPUB positions use CFI strings. `lastDevice` is human-readable string.

**Never:** Write to `metadata.db` or `metadata.opf`. Place files in per-book dirs. Store identity by folder path. Use epub.js Node APIs.

## Development

```bash
npm install && npm run dev       # Native — http://localhost:5173
docker-compose up                # Docker — http://localhost:5173
```

## Git Governance (Tomo-Specific)

See `~/projects/CLAUDE.md §Development Workflow` for base rules. Tomo additions:
- **Never merge without approval.** Workflow: commit → push → open PR → wait for review/approval → merge.
- **Never start the next feature until the current PR is merged.** One feature in flight at a time.
- After merge: delete remote and local branch, `git fetch --prune`, checkout main — in the same turn.

## Session Continuity — TOMO-SESSION.md

`TOMO-SESSION.md` (gitignored) tracks progress, decisions, current wave/feature, and next steps.
Read it at the start of every session. Update it **immediately** (not deferred) when:

| Event | What to update |
|---|---|
| Architectural/data model decision | Decisions Made — full rationale |
| Commit created | Completed/In Progress — commit hash, PR number |
| PR merged | Move to Completed; update Current Status and Next Session |
| Feature started | In Progress section; Current Status |
| Scope/approach change discussed | Open Questions section |
| Session ending or context heavy | Full refresh of all sections |

**Required sections:** Last Updated, Current Status, Completed, In Progress, Decisions Made, Open Questions, Roadmap Summary, Next Session: Start Here, Process Rules.

**Violation response:** State the failure (what was lost), fix all affected artifacts in the same response, add/strengthen the process rule that would have prevented it.

## Roadmap

14 waves, ~93 features total. Wave 1 (foundation + OPF parser) features #1–#4 complete, #5–#6 in progress. Full roadmap in `Tomo Roadmap — Granular Breakdown.md` at `/projects/` root.
