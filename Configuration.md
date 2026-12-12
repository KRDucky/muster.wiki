# Server configuration

The server reads environment variables. The table describes the inspected configuration and deployment docs, not a complete schema. Compose only forwards variables explicitly listed in its service environment; for additional options, extend the Compose configuration deliberately or use a native environment file.

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string; secret |
| `MUSTER_BIND` | HTTP bind address; default `127.0.0.1:8781` |
| `MUSTER_PUBLIC_URL` | Public origin, without path; HTTPS outside loopback |
| `MUSTER_TRUSTED_PROXIES` | Comma-separated trusted proxy addresses or CIDRs |
| `MUSTER_STORAGE_BACKEND` / `MUSTER_STORAGE_ROOT` | Storage selection and filesystem root |
| `MUSTER_WEB_ROOT` | Built web client directory; empty disables bundled web serving |
| `MUSTER_DISCOVERY_INDEXERS` | Operator-selected directory services |
| `MUSTER_DISCORD_TEMPLATES` | External template source; `off` disables fetching |
| `MUSTER_OUTBOUND_ALLOW_LOCAL` | Development-only override; leave disabled in production |
| `MUSTER_MEDIA_LISTEN_IP` | RTC bind address; empty disables voice |
| `MUSTER_MEDIA_ANNOUNCED_ADDRESS` | Public address/name reached by media clients |
| `MUSTER_MEDIA_RTC_PORTS` | UDP media range; default `40000-40999` |
| `MUSTER_MEDIA_WORKERS` | Worker count; default 1 |
| `MUSTER_MEDIA_ROUTER_PEERS` | Peer distribution threshold; default 200 |
| `MUSTER_MEDIA_OBS_INGEST` | Enable WHIP ingest; default false |
| `MUSTER_STUN_URLS`, `MUSTER_TURN_URLS`, `MUSTER_TURN_SECRET` | Private call ICE configuration |
| `MUSTER_EMBED_ORIGINS` | Additional trusted external player origins |
| `MUSTER_HLS_RTSP_URL`, `MUSTER_HLS_PUBLIC_URL` | Optional MediaMTX publishing and viewing URLs |

## Reverse proxy

Caddy example for a same-host deployment:

```caddyfile
muster.example.org {
    header Strict-Transport-Security "max-age=31536000; includeSubDomains"
    reverse_proxy 127.0.0.1:8781
}
```

Set `MUSTER_TRUSTED_PROXIES=127.0.0.1,::1`. If the proxy runs in a container, use its actual source address/range as seen by Muster and arrange network reachability. Never trust every address. For nginx, use the WebSocket upgrade and forwarded-header example in the deployment reference. HSTS including subdomains is appropriate only when those subdomains can support HTTPS.

The realtime route is `/api/v1/realtime`; allow WebSocket upgrades and an idle timeout of at least one minute. HTTPS handles API and signalling; voice UDP needs its own network path. Verify public origin, trusted forwarding and media addressing after changes.

## Source references

- [`server/src/config.rs`](https://github.com/KRDucky/muster/blob/main/server/src/config.rs)
- [`deploy/compose.yml`](https://github.com/KRDucky/muster/blob/main/deploy/compose.yml)
- [`docs/backend/DEPLOYMENT.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/DEPLOYMENT.md)
