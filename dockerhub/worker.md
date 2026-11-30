# Z-CMS — Background worker

`zcms/worker` is the **background worker** of [Z-CMS](https://github.com/zscontributor/z-cms), a multi-tenant CMS with a theme engine and a signed plugin marketplace.

> **Part of a stack.** This image runs alongside the other Z-CMS services — not on its own. Use the ready-made Compose stack below.

## Run the full stack

```bash
git clone https://github.com/zscontributor/z-cms-docker-offical-image.git zcms
cd zcms && cp .env.example .env && ./scripts/generate-secrets.sh --write
docker compose up -d && ./scripts/first-run-seed.sh
```

Reverse-proxy examples (Traefik, Caddy, Nginx, Apache, Portainer) and the full operator guide live in the **[z-cms-docker-offical-image](https://github.com/zscontributor/z-cms-docker-offical-image)** repository.

## This image

The BullMQ consumer: image variants, mail delivery, sitemaps, deferred plugin hooks, the marketplace revocation feed and nightly housekeeping. It has **no inbound port** — it dials Redis and consumes the queue. First-party infrastructure, so it holds the database, Redis and S3 credentials.

## Tags

**Current release: [`0.1.18`](https://github.com/zscontributor/z-cms/releases/tag/v0.1.18)**. This is a security release, and upgrading is recommended: it includes Next.js 16.4.6, and the Compose stack now runs PostgreSQL 17.12, Traefik v3.8 and nginx 1.30. Pin it with `ZCMS_VERSION=0.1.18` in `.env`.

- `X.Y.Z` — an exact, immutable release (pin this in production)
- `X.Y` — the latest patch on that minor line
- `latest` — the newest release

All tags are multi-arch: **`linux/amd64` + `linux/arm64`**.

## Links

- 📦 Deploy: [z-cms-docker-offical-image](https://github.com/zscontributor/z-cms-docker-offical-image)
- 📖 Docs: [docs.z-cms.org](https://docs.z-cms.org)
- 💻 Source: [github.com/zscontributor/z-cms](https://github.com/zscontributor/z-cms)
- 🧩 Marketplace: [marketplace.z-cms.org](https://marketplace.z-cms.org)

Licensed under MIT · © Z-SOFT Co., Ltd.
