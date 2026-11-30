# Notice

This repository is a Railway template package for Miniflux. It contains configuration only (MIT-licensed); it does not contain Miniflux source code.

| Component | License | Used as |
|---|---|---|
| Miniflux 2.3.6 | Apache-2.0 | Official image `miniflux/miniflux:2.3.6@sha256:80e9be05…`, unmodified; a one-line start command checks the admin password |
| PostgreSQL 18 | PostgreSQL License | `ghcr.io/railwayapp-templates/postgres-ssl:18.6` (Railway) |

## Upstream files checked (tag 2.3.6)

- `packaging/docker/alpine/Dockerfile`, `internal/cli/create_admin.go`, configuration docs (https://miniflux.app/docs/configuration.html)

Miniflux is a trademark of its owners. This community template is not affiliated with or endorsed by the Miniflux project.
