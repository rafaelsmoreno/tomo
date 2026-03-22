# Next Session Kickstart — Tomo

## Resuming from
Wave 1 features #1–#4 complete (57 tests passing). OPF parser fully implemented.
Main is clean at 74a209f.

## Read first
`TOMO-SESSION.md` (gitignored, at repo root) for current wave/feature status.

## Immediate actions
1. Read `TOMO-SESSION.md` to confirm current wave and feature.
2. Confirm all tests pass:
   ```bash
   npm run test:run
   ```
   Expected: 57 passed.
3. Start Wave 1 Feature #5: `lib/calibre/scan-library.ts`

## Pending work (prioritised)
- **F#5** (next): `scan-library.ts` — scan a Calibre library folder, return list of `BookMetadata`
- **F#6**: `reading-state.ts` — read/write `.tomo/reading-state/<uuid>.json`
- **Full roadmap:** `Tomo Roadmap — Granular Breakdown.md` at `/projects/` root

## Key technical facts
- **TOMO-SESSION.md** (gitignored) is the primary continuity artifact — update it every session
- TypeScript strict mode, `noUncheckedIndexedAccess`. Path alias `@/` → `src/`. No `any`.
- Never write to `metadata.db` or `metadata.opf`. Never store identity by folder path.
- Wave rule: never start next feature until current PR is merged. One feature in flight.
- Dev: `npm install && npm run dev` → http://localhost:5173
- Type-check: `npm run check`
