# Maintenance and troubleshooting

## Health and logs

```sh
docker compose -f deploy/compose.yml ps
docker compose -f deploy/compose.yml logs --tail=100 muster postgres
curl -fsS http://127.0.0.1:8781/health/live
curl -fsS http://127.0.0.1:8781/health/ready
curl -fsS http://127.0.0.1:8781/api/capabilities
```

For native installs use `systemctl status muster` and `journalctl -u muster`. Remove secrets and personal data before sharing logs.

| Symptom | Check |
| --- | --- |
| Server cannot start | Database connectivity/credentials, migrations, port conflict, storage path permissions, logs |
| Proxy returns 502 | Backend bind address, proxy network reachability, upstream port |
| Users share same client address | Trusted proxy list and `X-Forwarded-For` |
| Sign-in by key/Steam unavailable | `MUSTER_PUBLIC_URL`, HTTPS and enabled sign-in settings |
| Live events fail | WebSocket upgrade headers, idle timeout, session validity |
| Media unavailable | Capability flags, media listen/announced address, UDP firewall, client adapter status |
| Files fail in desktop HTTP mode | Native transport currently disables binary operations |
| Directory listing absent | Public listing opt-in, recruiting state, HTTPS/public reachability, indexer configuration |
| HLS fails | MediaMTX credentials, private RTSP endpoint, H.264, public HTTPS HLS URL |

## Backups

Back up both PostgreSQL and stored objects, plus deployment configuration. A database-only backup is not a complete instance backup. Example database export for the supplied Compose service:

```sh
umask 077
docker compose -f deploy/compose.yml exec -T postgres pg_dump -U muster -d muster -Fc > muster-db.dump
```

Encrypt the dump and back up the `muster-data` volume (or configured object store) separately. Coordinate database and file snapshots for consistency, preferably during an approved maintenance window. Test restoration on an isolated host; never run two live instances cloned from the same database identity.

## Upgrades

Read the release notes, pin the intended version, back up first, then pull and restart:

```sh
docker compose -f deploy/compose.yml pull
docker compose -f deploy/compose.yml up -d
```

Migrations run on startup. Verify readiness, authentication, selected community actions and media if enabled. Downgrading binaries after migrations is not guaranteed to be safe; plan rollback around a tested backup. Native installations follow the release installer's upgrade instructions.

## Source references

- [`docs/backend/DEPLOYMENT.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/DEPLOYMENT.md)
- [`deploy/compose.yml`](https://github.com/KRDucky/muster/blob/main/deploy/compose.yml)
- [`server/src/main.rs`](https://github.com/KRDucky/muster/blob/main/server/src/main.rs)
- [`app/src/services/container.ts`](https://github.com/KRDucky/muster/blob/main/app/src/services/container.ts)
