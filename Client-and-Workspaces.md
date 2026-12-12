# Client and workspaces

The production client is `app/`: React, TypeScript, Vite, Dockview, Zustand, TanStack Query, Radix UI and Tiptap. Its native shell uses Tauri 2 and a Rust transport. `prototype/` is the original behavioral and visual reference, not the production client.

## Workspace concepts

The frontend documentation describes dockable panels, tab groups, splits, resize, floating/popout panels, presets, saved layouts, per-community assignments, a module library and command palette. Themes include dark, light, OLED and high contrast; preferences include density, scale and reduced motion.

A workspace controls how features are arranged. The server decides which features and resources exist and which permissions the user has. A hidden or closed panel is not an access-control mechanism.

## Connect to an instance

Use the server's HTTPS origin in the client connection flow. The web build served by an instance uses its origin by default. The API capability document identifies the software, version, sign-in methods and mounted features. Register or sign in according to that instance's policy. Discovery is optional.

## Integration state

The current composition root switches to real HTTP services when `VITE_API_MODE=http`; otherwise it uses mock services. In Tauri HTTP mode, the Rust transport carries HTTP and realtime traffic, but binary operations are disabled. Media is still supplied by a mock adapter in this composition root. Do not rely on prototype voice indicators or stream demonstrations as evidence of working media connections.

## Run locally

```sh
cd app
npm ci
npm run typecheck
npm run test
npm run dev
```

For the browser HTTP adapter against a running instance:

```sh
VITE_API_MODE=http VITE_MUSTER_SERVER=http://127.0.0.1:8781 npm run dev
```

See [Developer Guide](Developer-Guide) for the native shell and verification commands.

## Source references

- [`app/package.json`](https://github.com/KRDucky/muster/blob/main/app/package.json)
- [`app/src/services/container.ts`](https://github.com/KRDucky/muster/blob/main/app/src/services/container.ts)
- [`app/docs/FEATURES.md`](https://github.com/KRDucky/muster/blob/main/app/docs/FEATURES.md)
- [`app/src-tauri/Cargo.toml`](https://github.com/KRDucky/muster/blob/main/app/src-tauri/Cargo.toml)
- [`docs/HANDOFF.md`](https://github.com/KRDucky/muster/blob/main/docs/HANDOFF.md)
