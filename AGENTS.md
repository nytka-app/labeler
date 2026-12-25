# Nytka labeler: rules for agents

A static web app (no build step, plain ES modules in `web/`) and a Caddy image that serves it and forwards
`/api/v1/labeling/*` to the Nytka server with its own token. The API contract is `docs/api.md`; the server
implements it (`nytka-app/server`, migration `0052_labeling.sql`), `test/fake-api.mjs` fakes it. The Android
client is `nytka-app/labeler-android`. Design and the taxonomy: `DESIGN.md`.

## Commands

```bash
npm ci
npx playwright install chromium-headless-shell
npm test                     # every answer saves, offline, retries, voice confirm, axe; desktop and phone
                             # runs on Periscope Test: needs `periscope-test` on PATH, see "Test runner"
npm run test:playwright      # the same suite on Playwright
./test/container.sh          # the image's proxy: token added, cookies dropped, other routes refused (needs Docker)
npm run dev                  # the app on the fake API at http://127.0.0.1:8787/
node test/screenshots.mjs    # README screenshots
```

## Test runner

The suite runs on [Periscope Test](https://github.com/Egoushka/periscope), which reads the Playwright specs and
`playwright.config.mjs` unchanged. Install the runner with
`cargo install --git https://github.com/Egoushka/periscope periscope-test`. Playwright stays a dependency: CI still
runs `npx playwright test` until `@periscope/test` is on npm (a source build would add about 90 s to each cold run),
and both use its browser. `periscope-test run` ignores flags it does not know, `--project`, `--retries` and
`--timeout` among them, so set those in the config.

## Invariants

1. **Real audio, transcripts and labels never enter this repository.** Fixtures are synthetic tones and invented
   lines (`test/fake-api.mjs`).
2. **An answer is saved only after the server's 200.** It waits in the IndexedDB outbox (`web/outbox.js`) with a
   `clientId` until then; delivery is at least once, the server dedupes by `clientId`.
3. **Button handlers capture their value in a closure** (`choice()` in `web/app.js`); never read a value back
   from the element, never inline `onclick`. An earlier labelling page lost every label that way.
4. **Every gesture, rail button and sheet value is covered by `test/answers.spec.mjs`**, which checks the bodies the
   fake server received. A new value, gesture or button gets a line there in the same change.
8. **The feed's question is fixed per task (`FEED` in `web/taxonomy.js`)** and the model's guess is shown only after
   the answer; never a "Is this {guess}?" question or a one-gesture "accept the guess".
9. **Nothing may cover the answer rail.** A toast or overlay over it once made taps scroll the feed and skip clips.
5. **The browser holds no token.** The proxy adds it (`deploy/Caddyfile`); only `/api/v1/labeling/*` is forwarded.
6. **Clips never reach a disk cache**: blob URLs in memory, `no-store`, the service worker skips `/api/`.
7. **Taxonomy codes are stable**: append values, never rename (`web/taxonomy.js`, `docs/api.md`).

## Landing

This repo lands directly through the landing service (`land = true` in the workspace `repos.toml`, chargehand `land serve`, D-274): `ws ship` hands the commit to the service, which merges it onto its own main, runs the check once on the merged tree, pushes GitHub (the saved copy) and answers with one verdict; no PR, no rebase turn. A change to a workflow, CODEOWNERS or a guard or secrets-policy path stays a PR (a second reader).
- Check: the landing service checks syntax only; the suite (both projects) runs in CI, and a failed `ci` run on `main` stops further landings. `test/container.sh` needs Docker and stays in CI.
- After a landing GitHub sees an owner push to `main`: `ci` and `release` run as after a merge. `release` is release-please: it opens or updates the release PR from the conventional commits, and merging that release PR tags and builds the image. That release PR stays a PR; a landing never releases by itself.
- Gotcha: use conventional commit messages (`feat:`, `fix:`) as before, release-please reads them from the landed commits.
- On a heavily loaded box the long feed tests can pass their 30 s default under either runner.
