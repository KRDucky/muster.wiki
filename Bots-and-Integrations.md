# Bots and integrations

Muster's backend advertises `bots`, `webhooks.incoming`, `webhooks.outgoing` and `automations`. Consult the API contract for exact management endpoints, event shapes and required permissions. API functionality may precede desktop controls.

## Bots

Bot accounts have their own management API and tokens. They can be added to communities, where server-side permissions control access. The router explicitly excludes bot tokens from people-only account and identity routes. Grant only the bot permissions needed for its job; revoke credentials when replacing or removing an integration.

## Webhooks and automations

Incoming webhooks permit external systems to submit messages through the supported mechanism. Outgoing webhooks use the transactional outbox and Standard Webhooks signatures. Receivers should verify signatures using the documented event envelope, handle duplicate deliveries safely and keep secrets out of logs. Automations execute on their creator's authority, not unrestricted server privileges.

The server's outbound HTTP client enforces public-address restrictions by default. Avoid enabling `MUSTER_OUTBOUND_ALLOW_LOCAL` outside isolated development.

## Discord import and Steam

Discord template import supports external template retrieval or pasted JSON; `MUSTER_DISCORD_TEMPLATES=off` disables fetching. It is a template import, not a claim that Discord message history or accounts migrate. Steam OpenID integration is an optional sign-in method, distinct from a global cross-instance Muster identity.

Test integrations against a development community before enabling them on a production instance.

## Source references

- [`docs/backend/API.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/API.md)
- [`docs/backend/ARCHITECTURE.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/ARCHITECTURE.md)
- [`server/src/lib.rs`](https://github.com/KRDucky/muster/blob/main/server/src/lib.rs)
- [`server/src/capabilities.rs`](https://github.com/KRDucky/muster/blob/main/server/src/capabilities.rs)
- [`docs/backend/DEPLOYMENT.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/DEPLOYMENT.md)
