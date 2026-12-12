# Architecture

Muster uses a modular monolith: one Rust server process exposes the HTTP API, WebSocket realtime hub and embedded administration interface. It can also serve the web client. PostgreSQL is the system of record; OpenDAL abstracts filesystem or S3-compatible object storage. No external message broker is required by the core architecture.

```mermaid
flowchart TD
  D[Desktop client: Tauri and React] --> P[TLS reverse proxy]
  W[Browser client] --> P
  P --> S[Rust server: Axum and Tokio]
  S --> DB[(PostgreSQL)]
  S --> O[(Object storage)]
  S --> M[Optional mediasoup engine]
  M -. UDP media .-> D
  M -. UDP media .-> W
  S -. Optional public metadata .-> I[Discovery indexer]
  I --> IDB[(Indexer PostgreSQL)]
```

The diagram abstracts signalling and media flows; WebRTC traffic is separate from HTTPS API traffic. TURN and MediaMTX may be deployed for optional call relay and HLS respectively.

## Components

| Component | Responsibility |
| --- | --- |
| `server/src/main.rs` | Configuration, database initialization, background workers, startup |
| `server/src/lib.rs` | Application state and router composition |
| `api`, `auth`, `permissions` | Protocol rules, identity, server-side access checks |
| `communities`, `messages`, `realtime` | Community resources, messaging and live updates |
| `files`, `documents`, `pages`, `events` | Content and collaboration |
| `voice`, `media`, `calls`, `streams`, `hls` | Communication and media paths |
| `discovery`, `interconnect` | Optional directory and instance identity foundation |
| `app/` | React/TypeScript client; Tauri Rust shell |

The architecture targets small self-hosted deployments. The documented 1 GB RAM / one vCPU figure is a core-server design goal, not a verified minimum, and excludes substantial media workloads.

## Trust boundaries

Each instance controls its own identities, database and content. Community permissions are separate from instance administration. Discovery is not federation. The backend enforces access rather than relying on client UI visibility.

## Source references

- [`docs/backend/ARCHITECTURE.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/ARCHITECTURE.md)
- [`server/src/lib.rs`](https://github.com/KRDucky/muster/blob/main/server/src/lib.rs)
- [`server/src/main.rs`](https://github.com/KRDucky/muster/blob/main/server/src/main.rs)
- [`app/src/services/container.ts`](https://github.com/KRDucky/muster/blob/main/app/src/services/container.ts)
