# Tomo — Agent Instructions

## What Tomo Is

Tomo is an e-book reader for Calibre libraries. The analogy: Obsidian is to Markdown notes what Tomo is to EPUB books.

The user points Tomo at their existing Calibre library folder. Tomo reads the books and Calibre metadata directly — no import, no upload, no duplication. Reading state (position, progress) and annotations (highlights, bookmarks, notes) are stored as lightweight JSON files inside the Calibre library. Any cloud drive already syncing that folder (Google Drive, Dropbox, OneDrive, Syncthing) automatically syncs reading state across all devices. No server required.

## Stack

- **Language:** TypeScript (strict mode, `noUncheckedIndexedAccess` enabled)
- **UI framework:** React 19 with react-router-dom 7
- **Build tool:** Vite 6
- **Testing:** Vitest 3
- **XML parsing:** fast-xml-parser 5 (for Calibre `.opf` metadata files)
- **EPUB rendering:** epub.js 0.3 (stub — not yet implemented)
- **Target platforms:** Web (dev) → Desktop via Tauri → Mobile via Capacitor (future waves)
- **Dev environment:** Docker (docker-compose.yml, Dockerfile) or native Node 22+

## Architecture

### The `.tomo/` directory

All Tomo-managed state lives in a `.tomo/` directory at the **Calibre library root** — not inside per-book subdirectories. This is a deliberate architectural decision with a verified rationale:

- Calibre's per-book directories (`Author/Title (ID)/`) are managed exclusively by Calibre. When a user edits a book's title or author, Calibre renames the directory and `rmtree`'s the old one — destroying any files Tomo placed there.
- Calibre does NOT touch unknown directories at the library root. `.caltrash/` and `.calnotes/` are existing proof. This was verified against Calibre source code (`database2.py`, `restore.py`).
- Calibre's Check Library dialog will flag `.tomo/` as "Extra author" but will NOT auto-delete it. Users should add `.tomo` to Calibre's Names to Ignore list (one-time setup).

```
Calibre Library/
├── .tomo/
│   ├── reading-state/
│   │   └── <book-uuid>.json     ← one file per book, keyed by Calibre UUID
│   └── annotations/
│       └── <book-uuid>.json     ← one file per book, keyed by Calibre UUID
├── metadata.db                  ← Calibre's database — never modified by Tomo
├── Author Name/
│   └── Book Title (123)/
│       ├── Book Title.epub
│       ├── metadata.opf         ← Tomo reads this, never writes it
│       └── cover.jpg
└── ...
```

Book identity is always the **Calibre UUID** (from `metadata.opf` `<dc:identifier scheme="uuid">`). Directory paths are volatile (rename on title/author edit). UUIDs never change.

### Module layout (`src/`)

```
src/
├── types/book.ts            ← BookMetadata, ReadingState, Annotation, AnnotationsFile
├── lib/
│   ├── calibre/
│   │   ├── parse-opf.ts     ← IMPLEMENTED + TESTED — parses metadata.opf → BookMetadata
│   │   └── scan-library.ts  ← STUB — directory traversal (Tauri FS API or File System Access API)
│   ├── reader/
│   │   └── epub-reader.ts   ← STUB — epub.js wrapper
│   └── sync/
│       ├── reading-state.ts ← STUB — read/write .tomo/reading-state/<uuid>.json
│       └── annotations.ts   ← STUB — read/write .tomo/annotations/<uuid>.json
├── components/              ← EMPTY — Wave 2+
├── pages/                   ← EMPTY — Wave 2+
├── App.tsx                  ← placeholder shell
└── main.tsx                 ← React 19 createRoot entry point
```

### What is implemented vs. stubbed

| Area | Status |
|---|---|
| `parse-opf.ts` | ✅ Fully implemented, 57 passing tests |
| `scan-library.ts` | 🔲 Stub — Wave 2 |
| `epub-reader.ts` | 🔲 Stub — Wave 3+ |
| `reading-state.ts` | 🔲 Stub — Wave 2 |
| `annotations.ts` | 🔲 Stub — Wave 2+ |
| UI (components, pages) | 🔲 Empty — Wave 2+ |

## Key Conventions

### TypeScript
- Strict mode is non-negotiable. All `noUnchecked*` and `noUnused*` flags are enabled.
- Path alias: `@/` → `src/`. Use it for all cross-module imports.
- No `any`. No `as unknown as X` escape hatches without an explicit comment explaining why.
- Optional fields use `?` — never `field: T | undefined` explicitly.

### OPF / metadata parsing
- Calibre stores ratings as 0–10; Tomo normalises to 0–5 by dividing by 2. Never store raw Calibre ratings.
- `dc:identifier scheme="uuid"` → `BookMetadata.uuid`. `scheme="calibre"` → silently dropped. All others → `identifiers` Record keyed by lowercase scheme.
- `dc:creator` with `opf:role` other than `"aut"` → skipped (not an author). `dc:creator` with no role → included (treat as author).
- Cover detection order: `<guide><reference type="cover">` href first; fallback to `<meta name="cover">` + manifest lookup.

### Testing
- Tests live in `src/__tests__/` with `.test.ts` extension.
- Fixture OPF files live in `src/__tests__/fixtures/`.
- Every new lib function must have a corresponding test file before the feature is considered done.
- Run: `npm run test:run` (single pass) or `npm run test` (watch mode).
- Type-check: `npm run check` (no emit, strict).

### State files
- `ReadingState.version` and `AnnotationsFile.version` are always `1` for the current schema. Increment on breaking changes.
- `ReadingState.progress` is `0.0–1.0` (never a percentage string).
- EPUB positions use CFI strings (`cfi` field). Never store page numbers — they are rendering-dependent.
- `lastDevice` is a human-readable string set by the writing device (e.g. `"desktop-linux"`, `"android-pixel7"`).

### What NOT to do
- Never write to or modify `metadata.db` — that is Calibre's database.
- Never write to or modify `metadata.opf` files — those are Calibre's.
- Never place files inside per-book `Author/Title (ID)/` directories — Calibre's `rmtree` will destroy them on rename.
- Never store book identity by folder path — always use the Calibre UUID.
- Never use `epub.js` APIs not available in the browser (Tauri ships a webview, not Node).

## Development

```bash
# Native (Node 22+)
npm install
npm run dev          # Vite dev server at http://localhost:5173
npm run test:run     # Run tests once
npm run check        # TypeScript strict check

# Docker
docker-compose up    # Dev server at http://localhost:5173
```

## Roadmap Context

The project is structured as 14 waves, ~93 features total. As of 2026-03-06:

- **Wave 1** (foundation + OPF parser): features #1–#4 complete, #5–#6 in progress
- **Wave 2**: Library Scanner (scan-library.ts, reading-state.ts, UI shell)
- **Wave 3+**: EPUB reader, annotations, UI, desktop (Tauri), mobile (Capacitor)

The full roadmap is in `Tomo Roadmap — Granular Breakdown.md` at `/projects/` root level.
