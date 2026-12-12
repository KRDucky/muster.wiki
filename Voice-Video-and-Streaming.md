# Voice, video and streaming

The current backend uses mediasoup for server-routed WebRTC media. Earlier LiveKit and Jitsi references are historical design work. The client composition root still uses mock media; server implementation is not equivalent to a working desktop media adapter.

| Mode | Backend architecture | Requirements |
| --- | --- | --- |
| Community voice/video and screen sharing | In-process mediasoup | Configured media engine, UDP reachability |
| OBS streaming | WHIP ingest as screen share | `MUSTER_MEDIA_OBS_INGEST=true` |
| Private one-to-one calls | P2P WebRTC, server signalling | STUN/TURN as needed; relay-only default described in docs |
| External stream channels | Embedded allowlisted players | Supported provider/origin |
| HLS broadcast | mediasoup to MediaMTX over RTSP; HLS to viewers | MediaMTX, matching credentials, TLS public HLS URL, H.264 |

## Media setup

Set the media listen IP and announced address. Permit the configured UDP range (default `40000-40999`). Keep the HTTP listener private behind TLS. Increase worker count and UDP capacity based on measured usage; the documentation describes one or two UDP ports per member and a default peer distribution threshold of 200. Do not infer universal viewer capacity from lab benchmarks.

For private calls, configure STUN/TURN if required. Keep TURN off private networks and configure relay restrictions. Both the Muster deployment and the relay must use matching TURN secrets. For HLS, use the optional Compose profile and configure `deploy/mediamtx.yml` and both HLS environment variables. RTSP with credentials must stay on a trusted private network; viewing URLs are bearer-like links that can be shared until a broadcast ends.

Tactical voice design includes push-to-talk, whisper and broadcast concepts. See the media reference for routing and permissions. Treat 4K quality and hardware-dependent features as targets/UI options, not verified client performance guarantees.

Verify `media.webrtc`, `media.whip`, `calls.turn` and `streams.hls` in `/api/capabilities` before testing each mode.

## Source references

- [`docs/backend/MEDIA.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/MEDIA.md)
- [`docs/backend/DEPLOYMENT.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/DEPLOYMENT.md)
- [`server/src/capabilities.rs`](https://github.com/KRDucky/muster/blob/main/server/src/capabilities.rs)
- [`app/src/services/container.ts`](https://github.com/KRDucky/muster/blob/main/app/src/services/container.ts)
