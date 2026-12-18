# CLAUDE.md

応答は日本語（本文は英語でも）。現状と次の候補は `PROGRESS.md`。

## Overview

"LESS, STILL. — 構造分解": a static, no-build 3D puzzle (Three.js + Rapier) where the player taps structural members to hear them and removes them one by one without collapsing the structure. Published to GitHub Pages; UI text and README are Japanese. The physics is a game approximation, not a real structural safety check.

## Commands

Requires Node.js 24+.

- `npm ci` — install
- `npm start` — serve `dist/` at http://127.0.0.1:8770 via `tools/serve.mjs` (do not use python http.server: on Windows it serves .js as text/plain and the game fails to boot)
- `npm run verify` — syntax check + ESLint + Prettier check + `vendor:check` + unit tests. This is what CI runs before E2E.
- `npm run vendor` — copy three/rapier from `node_modules` into `dist/vendor/` after bumping their versions (`vendor:check` fails if they drift).
- `npm test` — unit tests (`node --test tests/unit/*.mjs`)
- Single unit test: `node --test --test-name-pattern="<name>" tests/unit/test-structure.mjs`
- `npm run format` — Prettier write
- `npx playwright install chromium` then `npm run test:e2e` — E2E; Playwright starts its own server on port 8770 (`reuseExistingServer: false`, so stop `npm start` first). Single test: `npx playwright test -g "<title>"`
- E2E uses SwiftShader software rendering with `workers: 1`. Do not run E2E of multiple 3D games concurrently — GPU contention makes them slow/flaky.

## Invariants

- No bundler: `dist/` is both source and the deployed site. Edit `dist/js/` directly. `dist/vendor/` is vendored (versions pinned in `package.json` must match) and excluded from lint/format.
- `structure.js` exposes `window.structureStudy` (`snapshot()` etc.); boot (`game-bootstrap.js`) and E2E tests read game state through it — keep it in sync when changing state shape.
- Logic modules (`structure-solver.js`, `structure-levels.js`, `structure-game.js`, …) stay pure (no DOM/Three); unit tests import them from `dist/js/` in Node, and the ranking Worker imports them too.
- Members whose both ends are fully fixed carry no load; `makeStructure` marks them `foundation: true` outside the first chapter (`入門`), and they cannot be selected or removed. Changing stages can make `target` unreachable — the unit test `attainable target` checks this.
- All storage keys live in `storage-keys.js`. `SAVE_KEY` is versioned; bump it if the record format changes. The "clear saved data" button uses `GAME_KEYS` from the same file.
- Limit mode (`LIMIT_RULES`): every removal/finish is logged in `game.actions` as `{ step, id }` / `{ step, finish }`, and `replayRound()` must reproduce the score bit-exactly. Keep all scoring/motion driven by fixed `STEP` advances and the seeded RNG — never wall-clock or `Math.random` inside a round. Limit rounds use `dailySeed(jstDay(), level)`.

## Deployment

`.github/workflows/check.yml`: on pushes to `main` and on PRs runs `npm run verify` and E2E; on `main` it deploys `dist/` + `LICENSE` to GitHub Pages. Online ranking (optional): `ranking/src/index.js` is a Cloudflare Worker + D1 (`ranking/schema.sql`) that only stores submissions as `pending`; `.github/workflows/ranking.yml` runs `tools/verify-scores.mjs` every 10 min, replaying each submission with `replayRound` and posting verdicts; boards show only `verified` rows. The client (`dist/js/ranking.js`) is disabled while `<meta name="ranking-endpoint">` in `dist/index.html` is empty. Setup steps are in the README. If the public URL changes, update the URLs/share links in `dist/index.html`, plus `dist/sitemap.xml`, `robots.txt`, `404.html`.
