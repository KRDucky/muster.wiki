# Developer guide

Clone the source repository and work on a topic branch. Keep prototype changes separate from the production app unless intentionally updating the reference design. The API and architecture documentation in `docs/backend/` defines server/client integration conventions.

## Frontend

The package manifest requires Node.js 24 or newer. From the repository root:

```sh
cd app
npm ci
npm run typecheck
npm run lint
npm test
npm run build
npm run dev
```

Use `npm run format:check` for formatting. For the native shell install the platform's Tauri prerequisites and use `npm run tauri -- dev` from `app/`. The Tauri manifest specifies Rust 1.94 or newer. For real HTTP services set `VITE_API_MODE=http` (and `VITE_MUSTER_SERVER` when a browser development server must connect elsewhere).

## Backend

The backend is Rust edition 2024, Axum, Tokio and SQLx, with PostgreSQL and OpenDAL. The mediasoup worker build needs a C++ toolchain, Python and pip. Provision an isolated development database and storage configuration; never point tests at a production database.

```sh
cd server
cargo fmt --all -- --check
cargo check
cargo test
```

Integration tests require their documented PostgreSQL environment and may use dedicated test state. Inspect the harness in `server/tests/http.rs` before running. The server binary supports `create-admin`; startup applies database migrations. Use the deployment documentation for the exact configuration.

## Architectural rules

Keep domain logic outside generic API helpers. Enforce authorization in the server using shared authentication extractors and the community permission path. Add capability flags alongside routes. Prefer additive API changes within v1. Keep frontend features behind typed services; the composition root selects mocks, browser HTTP or native Rust transport. Add regression tests for permission and protocol changes.

## Documentation

Update API contracts and deployment examples with the same change that alters them. Mark new UI work separately from backend availability. The GitHub Wiki is a navigational guide; repository documents are the technical source of truth. Report security issues privately.

The root `LICENSE` is MIT; the frontend manifest still declares `UNLICENSED` and the README has outdated licensing text. Maintainers should reconcile this metadata rather than infer a different license from the package alone.

## Source references

- [`LICENSE`](https://github.com/KRDucky/muster/blob/main/LICENSE)
- [`README.md`](https://github.com/KRDucky/muster/blob/main/README.md)
- [`app/package.json`](https://github.com/KRDucky/muster/blob/main/app/package.json)
- [`app/src-tauri/Cargo.toml`](https://github.com/KRDucky/muster/blob/main/app/src-tauri/Cargo.toml)
- [`app/src/services/container.ts`](https://github.com/KRDucky/muster/blob/main/app/src/services/container.ts)
- [`server/Cargo.toml`](https://github.com/KRDucky/muster/blob/main/server/Cargo.toml)
- [`docs/backend/ARCHITECTURE.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/ARCHITECTURE.md)
- [`docs/backend/API.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/API.md)
