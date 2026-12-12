# TV Retention

A container that applies per-show retention to a TV library and deletes through Sonarr.
[README.md](README.md) is the usage record, [docs/PLAN.md](docs/PLAN.md) owns the safety list
and remaining work, and this file is the contributor contract. Put the reasoning for a change in
its commit message, not here.

## Tests

Merge gate: `tools\check-on-host.ps1` from Windows (or `./tools/check-on-host.sh`). It stages the
source under `/tmp` on `fatzserver-host`, runs the full unittest suite, imports every worker module
and syntax-checks every shipped module. Record the run in [docs/VALIDATION.md](docs/VALIDATION.md);
never quote a test count from memory.

Windows can't stand in for the host (`worker/main.py` imports `fcntl`; `core.normalise` needs POSIX
`normpath`); that is not a bug to fix. Fast local loop: the frontend suite
(`node --experimental-vm-modules --test tests/frontend/*.test.js`) and, with `$env:PYTHONUTF8=1`,
`test_build.py`, `test_migration.py`, `test_store.py`.

A test earns its place by failing when a user would notice something broken, not when a colour,
word or position changes. Exercisable behaviour goes in `tests/frontend/`. Live Sonarr checks are
read-only: a `/tmp` copy with `TVR_CONFIG` on copied settings, schedules off, Test Mode on, and no
saves, monitoring, recycle-bin changes, restore or Run. To see it running, build on the host against
a settings copy with the schedule forced off, never a container that could act.

## Layout

`worker/core.py` holds retention decisions and settings validation with no network or deletions
(`atomic_json` is its one file write). `store.py` is persistence only. `actions.py` is the RPC
surface, one function per thing the interface asks for, and imports `main`, not the reverse.
`server.py` is the front door; the integration clients also speak HTTP.

`app.js` is the frontend composition root. Sibling modules don't import each other; cross-feature
work goes through narrow capabilities the entry supplies. No event bus, registry or service locator.
Standard library only, everywhere.

## Project constraints

- A rule that doesn't resolve to exactly one Sonarr series is never processed. Rules are unique by
  `(instance_id, series_id)`; a never-matched rule's folder is its only identity.
- Sonarr owns the media filesystem: no media mounts, no path mapping, no setting duplicating Sonarr.
  Series and episode files are removed only through Sonarr's API.
- Retention unmonitors outside-window episodes (with or without files) and never monitors. Queued-
  removal monitoring is separate operator intent. Deleting a file requires confirmed unmonitoring of
  every affected episode first.
- Destructive card actions queue and stay undoable until execution. One-time monitoring passes apply
  on save over the whole keep window, saving also unmonitors outside it, and the previous window
  travels with the request. These writes take the same mode guard.
- Test Mode blocks external mutations through every entry point; settings stay editable. Defaults:
  Test Mode on, retention schedules off. Run confirmations state the actual plan; series removal
  needs typed confirmation.
- Exclusions outrank every rule and are set aside before the keep frame. One pass decides them and
  yields `excluded_causes`, `excluded_episodes` and `exclusion_summary`. Protect excluded episodes'
  monitored state and every file containing excluded content.
- Exclusions are stored by season and episode number, never Sonarr episode id. No episode number
  means the whole season, unaired episodes included.
- The per-series picker offers only hand-picked exclusions; Automation's global ones are shown,
  explained and disabled there.
- Specials are decided only by `retention.include_specials` and its per-series override.
- A cached reading always shows its age. Run may be hidden only on a complete, current plan.
- Settings are validated on load as well as save, so old rules gain new fields.
- Background Sonarr reads are per show, never raise the busy overlay, never hold another show.
- Every RPC action is one the interface uses, and a test says so.
- Listing a field in `SERIES_FIELDS`/`EPISODE_FIELDS` is the cache bump; a test fails if the mapping
  produces an unlisted key. Test the mapping from a Sonarr-shaped payload.
- A disabled rule raises no alerts. `alerts.managed_only` applies to interface and health checks
  alike. `announce_alerts` fires on first appearance and on content change. No outbound
  notifications or webhooks.
- Assets ship under `/assets/<digest>/<file>` from an in-memory snapshot; only `.js`, `.css`, `.png`
  are public, and an unknown digest is refused.
- Every module but `app.js` is side-effect-free at import; the purity test enforces it.
- Keep the button and field resets in `app.css`; the container doesn't load Unraid's WebGUI CSS.

## Deployment

Pushing a `v*` tag publishes the image, and CA Auto Update puts it live that night: tagging waits for
Keith's go. Compose runs the published image; the `Dockerfile` builds it. One `/config` volume, no
media mounts. Work through PLAN's acceptance ladder before any live write.

A replacement leaves exactly one running container. `--rm` for preflights; rollback is one
`tv-retention:rollback` tag plus one config archive. Cleanup is scoped to TV Retention, never a global
prune. Bump `BUILD` for every deployed code change and `VERSION` when the release meaning changes.
GPL-3.0. No plugin installer, WebGUI page, PHP bridge or host cron.
