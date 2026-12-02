# Seerr Fork Memory

## Relationship to Upstream
This fork follows `seerr-team/seerr` on `develop`.

- Synced 2026-12-02: merged upstream `53e45647..e460211e` (73 commits) with a merge
  commit, not a re-base, because the fork's own commits are already published.
  Current base = `e460211e` (2026-12-01); fork delta is now two commits of its own
  (this merge plus the security/docs commits that precede it).
- Sync command: `git fetch upstream develop && git merge upstream/develop`, then
  rebuild the image (the container runs `pnpm dev` from the checkout, so new
  dependencies only land after a rebuild).
- Merge conflicts to expect: `README.md` (badge markup — take upstream's line and
  keep this fork's "About This Fork" section below it) and
  `server/routes/settings/index.ts` (the fork's middleware additions).

## What the Fork Actually Changes
1. **First-run admin provisioning** — `server/index.ts` creates an admin from
   `ADMIN_EMAIL` / `ADMIN_PASSWORD` when the user table is empty.
2. **Defense-in-depth per-route ADMIN middleware** on the settings routes in
   `server/routes/settings/index.ts`.

### Correction to an earlier claim (measured 2026-12-02)
The original note said the settings endpoints "lacked permission checks". They did
not: `server/routes/index.ts:156` has always mounted the router as
`router.use('/settings', isAuthenticated(Permission.ADMIN), settingsRoutes)` —
verified identical at the fork base `53e45647` and at upstream `e460211e`. The
per-route middleware added by this fork is therefore **redundant defense-in-depth,
not the primary gate**, and it had been applied two-to-three times per route by
accident. The duplicates were removed during the 2026-12-02 merge; exactly one
`isAuthenticated(Permission.ADMIN)` remains per protected route, and a route without
one is still gated by the mount.

Consequence for the fork's future: if this middleware is ever the reason to keep the
fork, say so plainly in a PR discussion — upstream does not need it for access
control, only for defence-in-depth.

## Deployed State (this host)
- Container builds from this checkout with `Dockerfile.local` (`pnpm dev`), so a
  source change needs an image rebuild; a `.env`-only change does not.
- `DB_PASS` must reach the container or it dies at boot with
  `SASL: SCRAM-SERVER-FIRST-MESSAGE: client password must be a string`. It is
  supplied by the stack `.env` / the deployment tool's secret store; keep one of
  them populated after any host-side compose cycle.
- Media servers wired 2026-12-02: Sonarr and Radarr over the stack network
  (quality profile `Any`, root folders `/tv` and `/movies`, `preventSearch` off),
  Plex unchanged. Acceptance evidence: a request logged
  `Sent request to Radarr` / `Radarr accepted request` and the movie was added with
  `searchForMovie: false` while `preventSearch` was temporarily enabled, then the
  movie and both test requests were deleted.

## Test Suite Notes
- `pnpm test` runs `node server/test/index.mts`; the test data source is **sqlite
  in-memory** whenever `NODE_ENV=test`, but entity column types resolve from
  `DB_TYPE`. In this deployment `DB_TYPE=postgres` is set, which makes every entity
  test fail with `Data type "timestamp with time zone" ... is not supported by
  "sqlite"`. Run the suite with `env -u DB_TYPE node server/test/index.mts`
  (343 pass, 0 fail on the merged tree) and treat a raw `DB_TYPE=postgres` run as
  environmental, not a regression.
- The runner exits 0 even when tests fail, so read the `ℹ pass / ℹ fail` block.

## Local Development Notes
- The code-review-graph was updated after making the original changes; rebuild it
  after any upstream merge so graph answers describe the merged tree.
- You fork, you support: keeping this fork current is the price of using it.
