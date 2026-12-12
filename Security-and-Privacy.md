# Security and privacy

Read the official [security policy](https://github.com/KRDucky/muster/blob/main/SECURITY.md). Report suspected vulnerabilities privately using [GitHub private vulnerability reporting](https://github.com/KRDucky/muster/security/advisories/new), not a public issue.

## Operator checklist

- Use HTTPS for all non-local API traffic, restrict trusted proxies and keep PostgreSQL private.
- Choose a restrictive registration policy when appropriate; enable supported account protections and review session access.
- Use least-privilege community and integration roles, unique secrets, and regular updates.
- Protect PostgreSQL dumps, object storage and configuration; test restores.
- Keep development-only outbound allowances off in production. Protect optional TURN and RTSP paths.
- Review public listing and member count settings before enabling discovery.

## Trust and privacy boundaries

Instance administrators do not gain community access through ordinary API authorization merely by being instance administrators. Host and database operators may still access data outside API enforcement. Do not describe standard messages, attachments or all voice paths as end-to-end encrypted; the inspected materials do not establish such a guarantee.

Session tokens are opaque and stored hashed. Raw sign-in addresses may be present in the database, although the admin API uses address tags. Database backups contain sensitive material including TOTP secrets and, where enabled, Interconnect signing keys. Protect backups with encryption and access controls.

An independent instance is responsible for its own security and retention choices. The public directory is opt-in and does not carry accounts or message content. HLS viewing URLs can be passed to others during a broadcast, as documented in the deployment guide.

## Incident handling

Restrict access, preserve relevant logs, revoke affected sessions and secrets, update to a fixed version, assess data exposure, and privately notify maintainers when a Muster vulnerability is involved. Follow the project's disclosure policy; avoid publishing credentials or private user data.

## Source references

- [`SECURITY.md`](https://github.com/KRDucky/muster/blob/main/SECURITY.md)
- [`docs/backend/API.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/API.md)
- [`docs/backend/ARCHITECTURE.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/ARCHITECTURE.md)
- [`docs/backend/DEPLOYMENT.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/DEPLOYMENT.md)
