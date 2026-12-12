# Docker deployment

The repository provides `deploy/compose.yml` for Linux hosts. It defines PostgreSQL 19, a Muster container using host networking, persistent volumes, and optional MediaMTX. Check [Releases](https://github.com/KRDucky/muster/releases) for a published tag; source code alone does not prove images are available.

## Prerequisites

Docker Engine and Compose v2, a Linux host, a domain pointing to the host, a TLS reverse proxy, persistent disk and a PostgreSQL port that is not already occupied. For voice/video, arrange public UDP connectivity. Consider running media on a test instance before production.

## Deploy

```sh
git clone https://github.com/KRDucky/muster.git
cd muster
cp deploy/.env.example deploy/.env
```

Edit `deploy/.env`. Replace the example database password with a unique secret suitable for embedding in a database URL, set `MUSTER_PUBLIC_URL=https://muster.example.org` to your own HTTPS origin, and set `MUSTER_VERSION` to an existing release tag. Set `MUSTER_MEDIA_ANNOUNCED_ADDRESS` to a reachable address or disable voice by setting `MUSTER_MEDIA_LISTEN_IP=`.

```sh
docker compose -f deploy/compose.yml up -d
docker compose -f deploy/compose.yml ps
read -r -p 'Administrator username: ' u
read -r -s -p 'Password: ' p; echo
printf '%s\n%s\n' "$u" "$p" | docker compose -f deploy/compose.yml exec -T muster muster-server create-admin
unset p
```

Muster's HTTP listener is normally `127.0.0.1:8781`. PostgreSQL is published on loopback port 5432. Do not expose these to the internet. Configure a reverse proxy as described in [Configuration](Configuration). Voice uses the configured UDP range (default 40000–40999).

## Verify

```sh
curl -fsS http://127.0.0.1:8781/health/live
curl -fsS http://127.0.0.1:8781/health/ready
curl -fsS https://muster.example.org/api/capabilities
```

## Build from source instead

From the checkout root:

```sh
docker buildx build --load --build-context app=app -t ghcr.io/krducky/muster-server:local server
```

Set `MUSTER_VERSION=local` and start Compose. This is a development build, not a signed release. See [Maintenance and Troubleshooting](Maintenance-and-Troubleshooting) before upgrades.

## Source references

- [`deploy/compose.yml`](https://github.com/KRDucky/muster/blob/main/deploy/compose.yml)
- [`deploy/.env.example`](https://github.com/KRDucky/muster/blob/main/deploy/.env.example)
- [`docs/backend/DEPLOYMENT.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/DEPLOYMENT.md)
- [`server/src/main.rs`](https://github.com/KRDucky/muster/blob/main/server/src/main.rs)
