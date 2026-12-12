# API and realtime

The HTTP API uses JSON and versioned routes under `/api/v1/`. Start at the unversioned capability endpoint.

```sh
BASE=https://muster.example.org
curl -fsS "$BASE/api/capabilities"
```

Clients choose a supported API version, treat absent feature flags as unsupported and ignore unknown fields. The API documentation is the canonical endpoint and schema reference.

## Conventions

| Topic | Contract |
| --- | --- |
| Authentication | Opaque bearer tokens (`Authorization: Bearer …`) |
| JSON | camelCase fields; UUIDv7 identifiers; UTC RFC 3339 timestamps |
| Missing values | JSON null where applicable |
| JSON request size | 8 KiB default; endpoint-specific exceptions |
| Creation | 201; deletion/no body may be 204 |
| Errors and pagination | Follow the API contract, including opaque cursor values |
| Realtime | `GET /api/v1/realtime` WebSocket with first-frame authentication |

Example authenticated read, after obtaining a token through the documented sign-in flow:

```sh
# Set MUSTER_TOKEN in a secure local shell without recording it in history.
curl -fsS -H "Authorization: Bearer $MUSTER_TOKEN" "$BASE/api/v1/auth/sessions"
```

Password sign-in uses `POST /api/v1/auth/login`; logout uses `POST /api/v1/auth/logout`. Authentication may also involve keys, Steam or TOTP. Tokens are opaque, stored hashed by the server, and ordinary sessions have a documented fixed seven-day lifetime. Do not log tokens.

The realtime hub uses bounded connection queues and closes sessions when revoked. Treat reconnect and authorization failures as state changes, refresh server state as necessary, and follow the event contract for subscriptions. The HTTP test file includes authentication, permission and API convention tests. A test's existence is not proof it passed in this review.

For full payloads, endpoint index, error codes and client alignment, use the source API document linked below rather than duplicating a changing specification.

## Source references

- [`docs/backend/API.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/API.md)
- [`server/src/lib.rs`](https://github.com/KRDucky/muster/blob/main/server/src/lib.rs)
- [`server/src/capabilities.rs`](https://github.com/KRDucky/muster/blob/main/server/src/capabilities.rs)
- [`server/tests/http.rs`](https://github.com/KRDucky/muster/blob/main/server/tests/http.rs)
