---
name: phase-secrets
description: Use when reading, adding, rotating, or debugging organization Phase secrets for this Mattermost fork.
---

# Phase

<!-- phase-secrets:shared:begin -->

## Hosts

Console (browser, behind Cloudflare Access): <https://console.getyokedapp.com>
API (every CLI command): `https://phase.internal.getyokedapp.com`
App: `Yoked` (`d7606beb-433d-4458-942f-e2177a0e0bd2`)

Set `PHASE_HOST` before `phase auth` and on every scripted command. The CLI defaults to Phase Cloud, and the resulting error never names the host:

```bash
export PHASE_HOST=https://phase.internal.getyokedapp.com
```

Wrong-host signature: `Error: authentication failed: invalid Phase credentials: failed to decode JSON: invalid character '<' looking for beginning of value`. The `<` is an HTML page where the CLI expected JSON, so it means the request reached a web front end, not the API. A blocked client, an expired Access session, or any edge error page produces the same signature; check the host first, then the network path.

## Environments

| Phase env    | Id                                     | Used by                                                   |
| ------------ | -------------------------------------- | --------------------------------------------------------- |
| `local`      | `8b3ad4f6-92ee-44dd-bdec-5a343659f9da` | local simulator, device builds, local API services        |
| `latest`     | `e45c1af7-e371-412b-8b07-c6853d09241e` | hosted latest: `api-dev`, nightly web, nightly TestFlight |
| `Staging`    | `d6fcd7c5-a2e9-49ef-888b-c81e59fbdb49` | staging TestFlight, staging web, staging Workers          |
| `Production` | `fab45d26-0830-4fee-a5ea-f30d60bb4d24` | production releases and Workers                           |

`phase apps list` is the only way to read these ids: there is no `phase environments` command, and creating or deleting an environment is console-only. `--env` matches by unique prefix, case-insensitively, so `--env prod` and `--env staging` both resolve. `test` was retired; it no longer exists.

## Setup

```bash
brew tap phasehq/cli && brew trust phasehq/cli
brew install phase
export PHASE_HOST=https://phase.internal.getyokedapp.com
phase auth
```

`phase auth` defaults to webauth: it prints a URL to approve in a browser, so be signed into `console.getyokedapp.com` first or the approval page offers no account. `--mode token` takes a PAT or service account token instead and is the headless path. Either way it stores the host, so an interactive shell needs `PHASE_HOST` once; scripts and CI set it inline. Verify with `phase apps list`, which reads the API and therefore proves auth and app visibility together.

`phase init --app-id ... --env ...` writes `.phase.json` in the current directory. Repos that do not commit one pass `--app-id` and `--env` on every command, because without `--app-id` the CLI fails with `no application context provided`.

## Commands

| Need                       | Command                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| App and environment ids    | `phase apps list`                                                                        |
| Key names, untruncated     | `phase secrets export --app-id ID --env ENV --path PATH --format json \| jq -r 'keys[]'` |
| One value for a script     | `phase secrets get KEY --app-id ID --env ENV --path PATH \| jq -er .value`               |
| Metadata only              | `phase secrets get KEY ... \| jq '{key,type,path,environment}'`                          |
| Create, change, remove     | `phase secrets create\|update\|delete KEY ...`                                           |
| Bulk .env import           | `phase secrets import .env --type secret ...` (available, not exercised here)            |
| Inject into a process      | `phase run --app-id ID --env ENV --path PATH -- <command>`                               |
| Interactive shell with env | `phase shell ...` (blocked in AI mode)                                                   |
| Identity check             | `phase users whoami`                                                                     |
| Phase's own agent guide    | `phase ai skill`                                                                         |
| Dynamic secrets            | `phase dynamic-secrets list`                                                             |

`phase secrets get` returns JSON with `key`, `value`, `comment`, `path`, `type`, and `environment`; there is no raw-value flag. `phase ai skill` prints Phase's versioned agent contract (its header names the CLI build), which is authoritative for flags and secret types; this file adds the hosts, ids, paths, and traps of this deployment.

## Write

Replace `REPO` with this repository's Phase path from the section below.

```bash
printf '%s' "$VALUE" | phase secrets create KEY --type secret \
  --app-id d7606beb-433d-4458-942f-e2177a0e0bd2 --env local \
  --path /github/repositories/REPO
printf '%s' "$VALUE" | phase secrets update KEY \
  --app-id d7606beb-433d-4458-942f-e2177a0e0bd2 --env local \
  --path /github/repositories/REPO
```

- `create` on an existing key returns HTTP 409 `Duplicate secret`. Use `update` to change a value.
- `update` exits 0 and keeps the old value on a `type: sealed` key (CLI 0.0.1-next, verified 2026-11-23). Rotate sealed keys with `delete` then `create --type sealed`.
- Read the value back and compare a SHA-256 digest against the intended one. A `get` that times out leaves an empty read whose digest is the empty-string hash; that is a failed read, not a bad write.
- Confirm before deleting a key or changing a production value.

## Traps

1. An expired Cloudflare Access session makes every command hang for 30 to 60 seconds and every write return `Network error: Request timed out` without storing anything; `create` can report a misleading 409 instead. `phase auth` showing "Choose an account" with an empty list means the browser has no Access session: sign into `console.getyokedapp.com`, then run `phase auth` from a terminal. The CLI ignores the `CF-Access-Client-*` environment names.
2. Offline mode is cache and read-only. `PHASE_OFFLINE=1 phase secrets get ...` answers instantly from `~/.phase/secrets/offline/`, and create, update, and delete refuse with `cannot create secrets in offline mode`. A fast, successful read therefore proves nothing about live reachability.
3. Bulk and multi-key calls fail before single-key calls do. `secrets export`, multi-key `get`, and `--path ""` hang or return the misleading `No matching secrets found` during a bad window. Loop single-key `get` calls wrapped in `timeout 25`, at most four at a time; a parallel `xargs` burst makes it worse. Use the export-keys recipe for names while it responds, and read known names one at a time when it does not.
4. A wrong path exits 0. `--path /does-not-exist` prints `No secrets found` and returns 0, and lookups only search the given path. Check content, never status.
5. `phase secrets list` is neither complete nor safe. Key names longer than 40 characters are truncated with `…` (a copy loop then creates malformed keys), and the VALUE column prints plaintext for `type: secret` while showing `[sealed secret]` for sealed ones. Do not set `--show`. Use the export-keys recipe above.
6. `secrets get` returns the real value for `type: sealed` in this deployment (checked 2026-11-26) even though `list` masks it. Treat a `get` read as a value read: select fields with `jq` and never echo the object.
7. Two binaries. `which -a phase` here returns `~/.local/bin/phase` (`0.0.1-next`) ahead of Homebrew's `2.3.3`, and their flag sets differ slightly. `phase <command> --help` is authoritative.
8. Path-scoped service-account credentials mint a bearer token only, without the `pss_service:v2:` bundle the CLI needs, so they cannot drive `phase run` or `secrets`. Use them through the REST API with `Authorization: Bearer ServiceAccount <token>` plus `CF-Access-Client-Id`/`CF-Access-Client-Secret`; `terraform-infra/.github/scripts/phase-secret-set.py` is the working implementation.
9. Console-only work: environment create and delete, sync mappings, and sync status. There is no CLI for syncs; the console calls `POST /service/graphql/` with the `x-csrftoken` header from its `csrftoken` cookie (`/graphql/` returns 503).
10. AI mode, when enabled (`phase ai enable`), masks values and blocks `printenv`, `env`, `export`, `set`, `declare`, and `compgen` inside `phase run`, and blocks `phase shell`. It is off on the development Mac (no `ai` entry in `~/.phase/secrets/config.json`). Do not enable it as a workaround in an agent session; `phase ai disable` reverts it.

## Sync destinations

GitHub environment secrets are written by the console-side Phase to GitHub sync, or by a documented bootstrap script when the sync has not delivered. A synced key takes its Phase value on the next sync, so edit it in Phase, not in GitHub.

- GitHub environment syncs are console-side. The Yoked Phase fork adds `managed_secret_names`, which upserts only the listed names and never deletes destination-only secrets; an org sync combined with managed names is rejected. A sync without managed names rewrites the whole environment.
- Each Worker has its own Phase path, `/cloudflare/yoked/workers/<worker>`. The `api-app` family has syncs for `api-app-staging` and `api-app-production` only, and none for `latest`, so writes to the Phase `latest` api-app path are never delivered. Confirm in the console that a sync exists for a given worker before assuming a Phase write reaches it.
- Worker sync semantics: Phase deletes every secret on the worker that is absent from the Phase path, then writes the rest. Before creating or extending a sync, diff the Phase path against `wrangler secret list`, backfill, and apply the latest-specific overrides first.
- A secret that exists only on a worker and never in Phase cannot be recovered, because Cloudflare never returns secret values. Write it into Phase first. Values written with `wrangler secret put` are reverted by the next deploy's full secret push.

## Rules

- Never print, screenshot, or commit a value. Prefer `phase run` to inject; use `get | jq` only for a single value a process cannot take through `phase run`.
- Phase owns the GitHub and Cloudflare destinations. `gh secret set` and `wrangler secret put` are documented one-time bootstraps only.
- Infisical is paused and retained only as rollback. Never read or write it for routine work.
- Automation uses a Phase service account and `PHASE_SERVICE_TOKEN`; interactive work uses `phase auth`.
- Unset `HTTP_PROXY` and `HTTPS_PROXY` when a proxy is configured; a proxied request to the internal host fails.
- Verify by reading back a digest and checking the destination (GitHub environment, `wrangler secret list`), never by echoing a value.

## Verification

- Name level: compare `export ... | jq -r 'keys[]' | sort` between source and destination.
- Value level: compare SHA-256 digests computed inside the same pipeline, never the values.
- Consumer level: run the consumer and confirm it receives the key it needs, for example a launch that requires the sample password exits with the missing key named.

<!-- phase-secrets:shared:end -->

## This repository

This is the `Getyokedapp/mattermost-custom` Mattermost fork. `deploy/README.md` documents host configuration in `/srv/mattermost/.env` (mode 600), registry credentials in `/etc/mm-registry.env`, and token-file fallback in `/etc/mm-registry-token` or `/etc/mm-ghcr-token`.

Phase path `/github/repositories/mattermost-custom` holds no secrets yet (verified 2026-11-30, environment `local`). This skill documents organization tooling; it does not imply that upstream Mattermost code uses Phase.
