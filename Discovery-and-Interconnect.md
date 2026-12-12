# Discovery and Interconnect

Muster instances operate independently. Clients can connect directly by URL without using any directory. There is no implemented general federation of accounts, messages or content.

## Discovery indexer

`muster-indexer` is a separate binary and uses its own PostgreSQL database. A server that opts in publishes `/.well-known/muster`, and operators can configure `MUSTER_DISCOVERY_INDEXERS` to announce to selected directories. The directory verifies public HTTPS origins and lists selected instance metadata and recruiting communities. It does not proxy messages, authenticate users for another instance, or establish that a listed operator is trustworthy.

Directory endpoints include `POST /api/v1/directory/instances`, `GET /api/v1/directory/instances`, and `GET /api/v1/directory/communities`. Clients join or apply on the actual instance. Show the server URL with its name; listing metadata is operator-supplied and names are not unique.

## Interconnect status

The API documents the implemented Phase 1.1 instance identity foundation, advertised as `interconnect.identity`. It is disabled by default and requires a public URL when enabled. It supports Ed25519 instance keys, rotation and a public `/.well-known/muster-interconnect` document when enabled. It is separate from directory listing.

Peer approval and signed server-to-server requests are subsequent proposed phases in the API documentation. Do not assume cross-instance DMs, shared accounts, community membership or content synchronization exist. The Interconnect design document is a proposal, not an availability guarantee. Check actual code and capability flags for future additions.

Back up instance identity and keys securely. If an instance key is compromised, follow the documented rotation procedure rather than publishing or reusing the leaked key.

## Source references

- [`docs/backend/API.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/API.md)
- [`docs/backend/INTERCONNECT.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/INTERCONNECT.md)
- [`server/src/capabilities.rs`](https://github.com/KRDucky/muster/blob/main/server/src/capabilities.rs)
