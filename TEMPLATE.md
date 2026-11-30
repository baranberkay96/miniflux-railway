# Miniflux 2.3 Minimalist RSS Reader (Postgres): composer spec

## Listing

| Field | Value |
|---|---|
| Name | **Miniflux 2.3 Minimalist RSS Reader (Postgres)** |
| Description | Fast, minimalist feed reader with Fever/Google Reader API; admin preset. (72 chars) |
| Category | Other |
| Icon | `https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/miniflux.svg` |

## Base market templates (checked 2026-11-30)

| Code | Active | Notes |
|---|---|---|
| `8W4qCG` | 33 | `miniflux:latest`, `postgres-ssl:latest`, admin from env, no healthcheck |
| `miniflux-railway` | 2 | `latest`, separate scheduler service |
| `miniflux` | 2 | `2.2.19`, Postgres 18 |

## Services

| Service | Source | Port | Healthcheck | Volume |
|---|---|---|---|---|
| Miniflux | `miniflux/miniflux:2.3.6@sha256:80e9be05…` + start command | 8080 public | `/healthcheck` (600 s) | — |
| Postgres | `postgres-ssl:18.6@sha256:f21aa09e…` | 5432 private | — | `/var/lib/postgresql/data` |

## Design

- Admin from `CREATE_ADMIN=1` (skipped if the user exists). Miniflux exits on a password under 6 characters, so the start command replaces one under 8 characters with a random value and logs how to reset (8.29).
- `RUN_MIGRATIONS=1`, `HTTPS=1`, `BASE_URL` from the Railway domain, `sslmode=disable` on the private network (8.36).
- The built-in scheduler and worker pool do the feed refresh; a separate scheduler service would add nothing.

## Improvements over market templates

- Digest-pinned images, healthcheck, safe admin bootstrap with odd passwords, base URL/HTTPS set, tuning variables documented.

## Verification checklist

- [ ] SUCCESS, `/healthcheck` 200.
- [ ] Admin login, add a feed, entries fetched.
- [ ] `ADMIN_PASSWORD=abc` redeploy: SUCCESS, old password still works.

## Open questions

- None.
