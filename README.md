# Deploy and Host Miniflux with Railway

Miniflux is a minimalist, fast and privacy-friendly feed reader written in Go. It reads RSS, Atom and JSON Feed, strips tracking pixels, and offers keyboard shortcuts, full-text fetching, categories, integrations and the Fever and Google Reader APIs for mobile apps. This template runs Miniflux 2.3 with PostgreSQL 18 and your admin account created on the first deploy.

## About Hosting Miniflux

Miniflux is a single Go binary that stores feeds, entries and users in PostgreSQL and refreshes feeds with a built-in scheduler and worker pool, so no extra queue or cron service is needed. This template runs migrations on start, creates the admin from `ADMIN_USERNAME` and a generated `ADMIN_PASSWORD`, and connects to Postgres over Railway's private network. HTTPS is terminated by Railway; secure cookies and the public base URL are set from your Railway domain.

## Common Use Cases

- Personal news and blog reader without ads or algorithms
- Backend for mobile RSS apps through the Fever or Google Reader API
- Following release notes, changelogs and security advisories
- Shared reader for a small team, with one account per person
- Saving articles to Wallabag, Pinboard, Notion or other services through integrations

## Dependencies for Miniflux Hosting

- Miniflux 2.3.6 (official `miniflux/miniflux` image, pinned by digest)
- PostgreSQL 18 (Railway's `postgres-ssl` image)

### Deployment Dependencies

- Miniflux: https://miniflux.app/ and https://github.com/miniflux/v2
- Configuration reference: https://miniflux.app/docs/configuration.html
- API and client apps: https://miniflux.app/docs/api.html

### Implementation Details

| Service | Purpose | Volume |
|---|---|---|
| Miniflux | Web UI, API, feed scheduler and workers; healthcheck `/healthcheck` | — |
| Postgres | Feeds, entries and users (private network) | `/var/lib/postgresql/data` |

**First login:** open the public URL and sign in with `ADMIN_USERNAME` and `ADMIN_PASSWORD` from the Miniflux service's Variables tab. Change the password in Settings. The variables are only used when the account does not exist yet; a password shorter than 8 characters creates the account with a random one (see the deploy logs) that you can replace with `miniflux -reset-password` in the service shell.

**More users:** add them under Settings > Users. There is no open registration.

**Mobile apps:** enable the Fever or Google Reader API under Settings > Integrations and point your app at `https://{your-domain}`.

**Tuning:** `POLLING_FREQUENCY` (minutes), `BATCH_SIZE` and `WORKER_POOL_SIZE` control how often and how many feeds are refreshed. Miniflux uses little memory; raise them for thousands of feeds.

**Upgrades:** the image is pinned by tag and digest in the service's source. Replace both with a newer release; migrations run on start.

### Why Deploy Miniflux on Railway?

Miniflux needs an always-on server to refresh feeds, and Railway provides it with a managed Postgres, private networking and HTTPS in a few minutes. Idle usage is tiny, so a personal reader costs very little to run.
