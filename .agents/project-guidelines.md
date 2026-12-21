# alert-kit project guidelines

Transport-pluggable alert primitive: an `AlertTransport` contract, Discord webhook and bot-DM transports, a fallback composite, a pure alert-suppression state machine, and a deploy-kit monitor-event bridge. Zero runtime dependencies (global `fetch`).

## Commands and gates

Run everything through `lane run --repo alert-kit --lane default -- <cmd>` (`~/proj/CLAUDE.md`, *Tests and lanes*); the pre-push hook below runs bare, as the fast kit packages do.

| Command | What it does |
|---|---|
| `npm ci` | install from the lockfile |
| `npm run hooks` | once per clone: `git config core.hooksPath .githooks` |
| `npm run typecheck` | `tsc --noEmit -p tsconfig.typecheck.json` |
| `npm test` | `vitest run` (one file: `npx vitest run src/__tests__/<name>.test.ts`) |
| `npm run compile` | `tsc` into the committed `dist/` |
| `npm run verify:dist-fresh` | fails when `dist/` is stale against `src/` |
| `npm run verify:pack` | packs the tarball, installs it in a throwaway project, checks CJS and ESM named exports |
| `npm run verify` | the typecheck, test, compile, `verify:dist-fresh` and `verify:pack` rows above in one chain; the gate before calling work done |

`.githooks/pre-push` runs `npm install --prefer-offline` (fails if the lockfile changes), `deploy-kit verify-pins`, then `npm run verify`. `git push --no-verify` is the only bypass; use it for a WIP or docs-only branch, never to get past a red check.

Release: a change touching `src/` ships a fragment (`npm run release:note -- --kind <kind> --slug <slug> --summary "..."`; `npm run release:hygiene -- --base origin/main` checks it); `npm run release:cut` bumps the version and `CHANGELOG.md`. Steps in `RELEASING.md`.

## Architecture rules

- `AlertTransport.send` throws on any failure to deliver, including "no route for this severity"; `Alerter` (`src/alerter.ts`) is the one place that decides strict versus best-effort.
- Failures are `AlertDeliveryError` with a typed `code` and `retryable`; an error message never carries a webhook URL or bot token (`redactWebhookUrl`, `redactBotToken`). Never rethrow a raw `fetch` error.
- Host callbacks (`onSent`, `onSkipped`, `onDegraded`) never turn a completed delivery, or the unconfigured best-effort path, into a rejection: a throw is caught and logged.
- `createFallbackTransport` surfaces only typed, non-secret fields of a failed child (`code`, `retryable`, `destinationId`), never its error text.
- `src/suppression.ts` is pure: no clock, no I/O, no transport; the caller supplies `nowMs` and persists `SuppressionState`.
- An unrecognized deploy-kit status maps to `critical` (fail closed), never to a quiet severity.
- Webhook destination-URL checks are the host's: `validateUrl` is the hook, alert-kit ships no SSRF stack.

## Conventions

- TypeScript, `src/` compiled to `dist/` with `tsc`; `dist/` is committed and `verify:dist-fresh` enforces it, so run `npm run compile` after any `src/` edit.
- Tests: `src/__tests__/*.test.ts` (vitest).
- Every export is a compatibility commitment: add it to `src/index.ts`, and to the README `## API` in the same change.

## Pointers

- Public API, defaults and errors: `README.md` `## API` (source: `src/index.ts`).
- `CONTRIBUTING.md`, `RELEASING.md`, `.changes/README.md`: contribution and release mechanics.
- Fleet boundaries and catalog entry: `packages-meta`; code standards: `agent_brain/knowledge/shared-package-standards.md`.
- Personal workflow standards load from `~/proj/CLAUDE.md`; this file does not restate them.
