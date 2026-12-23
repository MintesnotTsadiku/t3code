# Privacy fork

This fork rebuilds upstream T3 Code nightlies without product telemetry.
Each GitHub Release here is an upstream nightly version with the same version
string, rebuilt from the `privacy` branch. Only the Linux x64 runtime archive
is built.

## Use it

Set this in the environment of `t3` and of the T3 Code server:

```sh
T3CODE_RELEASE_BASE_URL=https://github.com/MintesnotTsadiku/t3code/releases/download
```

Then `t3 update <version>` installs the fork build. To roll back, run
`t3 update <older version> --allow-downgrade`. Every release stays published.

## What the patch changes

- `apps/server/src/telemetry/AnalyticsService.ts`: `layer` is a no-op. `record`
  and `recordError` return false, `flush`, `recordOwners` and `watchOwners` do
  nothing, and no HTTP client is used. The status is always `off` and locked by
  "the privacy build", so `setTier` is refused and the app cannot turn telemetry
  on. The ingest host has no default. Upstream's sender stays as `layerSender`
  for its own tests. Health events and web client errors go through this service,
  so they are never sent.
- `apps/server/src/telemetry/Identify.ts`: no change since upstream #42299
  (24 Nov 2026) stopped reading `~/.codex/auth.json` and `~/.claude.json`.
  `Privacy.test.ts` still proves it reads no provider file.
- `apps/server/src/telemetry/AnalyticsService.test.ts`: the sender tests use
  `layerSender`.
- `apps/server/src/telemetry/Privacy.test.ts`: proves the shipped layer sends no
  HTTP request and the identity reads no provider file.

Relay traces to Axiom need a build-time endpoint and token. The fork build does
not set them, so the runtime has none. A user can still export traces to an
OTLP receiver they configure. Agent feedback reports go through the analytics
layer, so they are never sent.

`scripts/privacy/patched-files.txt` lists every file the fork may change. Keep
it current when the patch changes.

## Daily build

`.github/workflows/privacy-nightly.yml` runs once a day and on demand:

1. It picks the newest upstream nightly with no release here.
2. It checks out the upstream tag and merges `privacy` into it.
3. It raises Node.js to the security floor when upstream is below it.
4. It runs the telemetry tests, builds the archive, checks the embedded Node.js
   version, and runs the egress guard.
5. It publishes `v<version>` as a prerelease with the archive and `SHA256SUMS`.

To test a change without a release, run the workflow on your branch with
`publish` off.

## Node.js security floor

The runtime embeds the Node.js version from `engines.node` in upstream's
`package.json`. When Node.js has a security fix that upstream does not use yet,
raise `NODE_FLOOR` in the workflow and run it. It has no effect once upstream is
at that version or newer.

## When the merge conflicts

The workflow opens an issue named `Privacy patch conflict: v<version> (...)`
and publishes nothing. To fix it:

1. Fetch the upstream tag and merge it into `privacy`. Do not rebase or
   force-push.
2. Resolve the conflict and keep the patch as small as before.
3. Run `vp test run src/telemetry/` in `apps/server`.
4. Push `privacy`, run the workflow for the version, and close the issue.

After the merge, disable any new upstream workflow in the fork's Actions
settings. Only `Privacy nightly` and `Upstream archive` should run here.

## Egress guard

`scripts/privacy/egress-guard.sh <archive or dir>` scans every file in a built
runtime, binaries too, for the T3 ingest host, PostHog keys and hosts, and Axiom
hosts and tokens. It prints the matching files and exits 1 when it finds one.
Key matches print only the file name. Host matches that were reviewed and are
not telemetry, such as a domain list in a provider SDK, go in
`scripts/privacy/egress-allow.txt` as narrow fixed strings.

## Upstream archive

`.github/workflows/upstream-archive.yml` runs daily. For each upstream stable
release that this fork has no `upstream-v<version>` release for yet, it copies
every asset (desktop installers, CLI archives, `SHA256SUMS`) unchanged into a
prerelease here. These are upstream's builds, telemetry included. They exist
only so the installers survive if upstream deletes them or goes private.
Machines install fork builds (`v<version>`), never `upstream-v<version>`.
