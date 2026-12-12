# Feature status

The following is a source inspection, not runtime certification. **Backend available** means routes/capabilities are present in the inspected source. It does not establish complete UI support or production readiness. Query `/api/capabilities` on your server for the actual features exposed by its build.

| Area | Backend status | Client notes |
| --- | --- | --- |
| Password, Ed25519 keys, Steam, TOTP, sessions, registration | Available; some methods require configuration | HTTP service adapter exists; check individual flows |
| Communities, roles, groups, channels, invites, recruitment, applications | Available | Typed services and management UI exist |
| Messages, DMs, reactions, search, typing, unread and notifications | Available | HTTP mode exists; verify individual workflows |
| Forums, documents, blogs, pages | Available | Frontend feature docs describe UI; integration coverage varies |
| Files and emotes | Available | Native desktop HTTP transport currently disables binary transfers |
| Calendar, availability, polls, tasks, forms, levels | Available | Typed services and UI exist; verify end-to-end |
| Incoming/outgoing webhooks, bots, automations | Available | API availability does not guarantee UI parity |
| Discovery directory | Separate indexer implemented | Direct connection does not need an indexer |
| Interconnect | Instance identity/key foundation only | No cross-instance messaging or account federation established |
| Voice/media, private calls, external streams | Routes present; WebRTC/WHIP/TURN/HLS configuration-dependent | Client composition root still uses a mock media service |
| Modular dockable workspace | Client UI feature | Reference and production implementations differ |

## Capability flags

The server includes authentication, administrative address controls, communications, collaboration, community management, bots, streams and `interconnect.identity` in its base feature list. Optional flags include `media.webrtc`, `media.whip`, `calls.turn` and `streams.hls`. An absent flag must be treated as unsupported.

## Documentation drift

The README and older handoff/feature documents describe the original prototype and an earlier mocked frontend. The current server router and frontend service composition root supersede those statements about whether backend code and HTTP adapters exist. Older references to LiveKit/Jitsi or federated discovery should not be read as current implementation choices.

## Source references

- [`server/src/capabilities.rs`](https://github.com/KRDucky/muster/blob/main/server/src/capabilities.rs)
- [`server/src/lib.rs`](https://github.com/KRDucky/muster/blob/main/server/src/lib.rs)
- [`app/src/services/container.ts`](https://github.com/KRDucky/muster/blob/main/app/src/services/container.ts)
- [`docs/backend/API.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/API.md)
- [`app/docs/FEATURES.md`](https://github.com/KRDucky/muster/blob/main/app/docs/FEATURES.md)
- [`docs/HANDOFF.md`](https://github.com/KRDucky/muster/blob/main/docs/HANDOFF.md)
