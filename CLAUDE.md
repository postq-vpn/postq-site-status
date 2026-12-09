# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install          # install dependencies
npm run dev          # start dev server on :3000 (Turbopack)
npm run build        # production build
npm run lint         # ESLint
docker compose up -d # start xray-checker + status app
docker compose logs -f postq-vpn-status  # view app logs
```

## Architecture

Two Docker services defined in `docker-compose.yml`:
- **xray-checker** (`kutovoys/xray-checker`) — monitors VPN servers via a RemnaWave subscription (fetched through `postq-vpn-status`'s `/api/subscription-proxy`, see below), exposes internal REST API at `http://xray-checker:2112` (Basic Auth protected)
- **postq-vpn-status** (this Next.js app) — fetches from xray-checker server-side, serves a public status page; also proxies the subscription URL back to xray-checker (patched)

**This project runs on a separate server from postq-site.** Caddy on that server reverse-proxies `status.postq.space` → `postq_vpn_status:3000`. Communication with postq-site happens entirely over the public internet via the `/api/status` endpoint (CORS-restricted to `https://postq.space`).

### Docker networks

- `internal` — isolated bridge network, xray-checker ↔ postq-vpn-status only, never exposed externally
- `caddy_net` — external network shared with Caddy on the status server; name may differ, adjust in `docker-compose.yml` to match the actual Caddy network (`docker network ls`)

### Data flow

```
RemnaWave subscription URL
        ↓
app/api/subscription-proxy/route.ts  (patches REALITY publicKey, secret-header gated)
        ↓
xray-checker  (SUBSCRIPTION_URL points here, not at RemnaWave directly)
        ↓
xray-checker /api/v1/proxies  (Basic Auth, internal only)
        ↓
src/lib/xray.ts            (fetchXrayServers/fetchServices — shared by page.tsx, the API route, and the sampler)
        ↓                                      ↓
app/page.tsx                          src/lib/sampler.ts (every 5 min, via instrumentation.ts)
app/api/status/route.ts                       ↓
(public JSON, revalidate 60s)         src/lib/history-db.ts (SQLite, 90-day retention)
        ↓                                      ↓
postq-site VpnStatusWidget            app/api/history/route.ts (same-origin, daily uptime per server)
(fetches /api/status every 60s)               ↓
                                       src/components/UptimeBar.tsx (90-day bar under each ServerCard)
```

### Key files

- `app/api/subscription-proxy/route.ts` — sits between xray-checker and the real `SUBSCRIPTION_URL`. Stopgap for [kutovoys/xray-checker#188](https://github.com/kutovoys/xray-checker/issues/188): its JSON parser only reads `realitySettings.publicKey`, not the `password` alias some panels (RemnaWave included) emit, so REALITY outbounds get silently dropped from monitoring. This route backfills `publicKey` from `password` before xray-checker ever sees the payload — no fork of the upstream image needed. Gated by a shared-secret header (`SUBSCRIPTION_HEADERS` on the xray-checker container, checked against `SUBSCRIPTION_PROXY_SECRET`) since the route is otherwise reachable through the same public Caddy path as the rest of the app, and the payload carries live server/user credentials. Remove this hop once upstream fixes the parser.
- **`SUBSCRIPTION_JSON_FORMAT=true`** (on the xray-checker container) is load-bearing, not optional: RemnaWave only serves real proxy configs to recognized client User-Agents and silently returns a fake "subscription not found" placeholder to anything else, including xray-checker's own default UA. This flag makes xray-checker impersonate the Happ app (`User-Agent: Happ/1.0`), which RemnaWave does recognize. Without it, the subscription proxy above receives nothing to patch — this cost real debugging time, don't remove it without confirming RemnaWave's UA allowlist another way.
- `src/lib/xray.ts` — shared fetch-and-normalise logic against xray-checker (`fetchXrayServers`) and the two service health checks (`fetchServices`). Used by `app/page.tsx`, `app/api/status/route.ts`, and `src/lib/sampler.ts` — the single place to update if a new xray-checker version changes field names.
- `app/api/status/route.ts` — the only public cross-origin API endpoint (CORS-restricted to `https://postq.space`). Returns 200 even on upstream errors so the widget never enters an error state.
- `app/page.tsx` — server component. Renders everything the page shows (servers, services, 90-day history, incidents, "обновлено в HH:MM") into the first HTML so nothing swaps in after hydration; the client (`StatusClient.tsx`) then polls `/api/status` every 30 s and `/api/history` + `/api/incidents` every 5 min, paused while the tab is hidden, and only re-renders when the payload actually changed.
- `src/lib/status.ts` — `getStatusSnapshot()`: one 30-second in-memory snapshot of servers+services (xray-checker + HEAD probes + CDN TLS checks), shared by `app/page.tsx` and `/api/status`, with concurrent callers sharing one in-flight check. Also `getHistorySafe`/`getPublicIncidents` (incident label normalisation lives here). The sampler deliberately bypasses this cache and fetches fresh.
- `src/lib/dev-mock.ts` — fixtures used by `app/page.tsx` when `NODE_ENV=development` and `XRAY_CHECKER_URL` is unset (plain `npm run dev`); rendered server-side, polling disabled.
- `public/redesign/status/server-{ok,warn,bad}-{300,600}.{avif,webp}` — 3D status art in the top card, trimmed to alpha bounds (1275×1312 source), served via `<picture>` like postq-site's card art.
- `src/lib/sampler.ts` / `instrumentation.ts` — background sampler started once when the Next.js server boots (Next's `register()` hook). Snapshots all servers+services every 5 minutes into SQLite. No-ops quietly if `XRAY_CHECKER_*` env vars aren't set (e.g. plain `npm run dev` without Docker).
- `src/lib/history-db.ts` — SQLite (`better-sqlite3`) storage for snapshots, 90-day pruning, and daily aggregation (`getDailyHistory`). A day is `offline` only if every 5-min sample that day was dead; any dead sample mixed with alive ones is `partial` (incident, not full outage); day bucketing uses fixed Moscow time (`UTC+3`, no DST) to match the rest of the UI.
- `app/api/history/route.ts` — same-origin only (no CORS headers needed), returns `{ [serverName]: DayStatus[] }` for the last 90 days.
- `src/components/UptimeBar.tsx` — renders the 90-day bar; `src/components/ServerCard.tsx` takes an optional `history` prop to show it.
- `src/components/ServerCard.tsx` — otherwise purely presentational, no client JS needed beyond the optional history bar.

**Single-replica assumption:** the sampler and SQLite file assume exactly one running container. If this service is ever scaled to multiple replicas sharing the volume, multiple concurrent 5-minute samplers would write to the same SQLite file — fine for readers (WAL), but a real contention risk for concurrent writers.

**xray-checker is built locally, with a newer Xray:** xray-checker doesn't run an `xray` binary — it compiles xray-core (and XTLS's libXray share-link parser) in as Go libraries, so the Xray version is whatever its `go.mod` pins (upstream v1.3.1 = a June 2026 xray-core). To check nodes with the same Xray they run, `xray-checker/Dockerfile` rebuilds upstream v1.3.1 from source with Xray-core + libXray bumped (currently v26.11.9 both; they're released in lockstep and must move together). That needed three things, each explained in the Dockerfile: Go 1.27; `xray-checker/libxray_compat.go`, which restores the libXray wrapper upstream's `parser.go` calls (removed in libXray v26.7+); and one upstream test fixture switched to TLS, because Xray v26.x refuses plain-VLESS-without-TLS to public hosts. Upstream's full test suite runs during the image build, and a failure fails the build. To bump Xray: update the refs in the Dockerfile and the image tag in `docker-compose.yml`, then `docker compose build xray-checker && docker compose up -d xray-checker` (the build takes ~5 minutes). Drop the compat file once upstream moves to the new libXray. The explicit image tag matters for the same reason the old upstream pin did: `docker compose up` never rebuilds or re-pulls an image tag it already has, so an unchanged tag silently keeps the old build (this bit us before: a server ran v1.2.4 for months while `latest` was v1.3.1, missing the `SUBSCRIPTION_HEADERS` support that `/api/subscription-proxy` depends on).

**better-sqlite3 version pin:** pinned to `11.10.0` (not `^`) in `package.json` because it's the last major with a published Node 20 (ABI v115) musl prebuild matching the `node:20-alpine` base image — 12.x has no Node 20 prebuild, 13.x requires Node ≥22. Don't let `npm update`/renovate bump the major without also bumping the Dockerfile's base image.

### Environment variables (see `.env.example`)

| Variable | Description |
|---|---|
| `SUBSCRIPTION_URL` | RemnaWave subscription URL, fetched by `postq-vpn-status` via `/api/subscription-proxy` (not by xray-checker directly) |
| `SUBSCRIPTION_PROXY_SECRET` | Shared secret xray-checker must send to `/api/subscription-proxy`; without it the route 404s |
| `XRAY_CHECKER_USER` | Basic auth username for xray-checker |
| `XRAY_CHECKER_PASS` | Basic auth password for xray-checker |
| `XRAY_CHECKER_URL` | Internal URL of xray-checker (`http://xray-checker:2112` in Docker, `http://localhost:2112` locally) |
| `HISTORY_DB_PATH` | SQLite file path for uptime history (`/app/data/history.db` in Docker, backed by the `history-data` named volume; defaults to `./data/history.db` locally) |

None of these are exposed to the browser (`NEXT_PUBLIC_` prefix is intentionally avoided).

### Design system

Identical to `postq-site` — same CSS variables, GT Eesti Pro fonts, Tailwind colour tokens. The source of truth for colours/fonts is `app/globals.css`. Font OTF files are in `public/fonts/` (copied from postq-site).

### xray-checker API compatibility note

The field names in xray-checker's `/api/proxies` response may vary between versions. The normalisation in `src/lib/xray.ts` handles multiple aliases (`name`/`remark`/`tag`, `alive`/`online`, `latency`/`delay`). If a new xray-checker version breaks the response shape, update that one file — it's shared by every caller.

`fetchXrayServers` calls `/api/v1/proxies` (not `/api/v1/public/proxies`) — the "public" variant deliberately omits the server host/IP, and we need it to derive the `subdomain` display field (e.g. `de5` from `de5.postq.space`, shown next to each server's uptime bar; Russia CDN servers get `ruN` instead, see below). It needs the same Basic Auth as `/metrics` (already configured via `XRAY_CHECKER_USER`/`PASS`), which xray-checker requires for `/api/*` whenever `WEB_PUBLIC=true` (set in `docker-compose.yml`).

**Russia CDN servers:** "Россия #1–#5" sit behind a Beeline CDN because Beeline blocks non-Russian IPs directly, so xray-checker can't probe them — `src/lib/cdn-override.ts` TLS-checks each one's origin host instead, via `CDN_ORIGIN_MAP` keyed by the `#N` in the RemnaWave host remark. That map is hand-maintained and silently goes stale when hosts are renumbered or re-pointed in RemnaWave (it has: a dead origin made a live server read as down for days) — re-check it against the panel's host list after any change there. The same file also replaces their display `subdomain` with `ruN` (instead of `cdn-xx` / `?` for the raw-IP one), so the public page doesn't reveal which origin backs which Russia entry. `isHiddenServer` in `src/lib/xray.ts` drops hosts that shouldn't be on the status page at all (currently "Россия | Обратный VPN"); `/api/status` still lists them in a separate `hiddenServers` field (not counted in `online`/`total`) so Reshala's Telegram report covers every profile.
