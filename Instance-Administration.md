# Instance administration

An instance operator manages accounts, instance settings and infrastructure. The server includes an embedded administration web interface (`/admin` paths are distinct from the public API). Create the first administrator with the `muster-server create-admin` command as described in the deployment guide.

## Registration and identity

Registration policies are `closed`, `open`, `invite` and `application`. Choose a policy appropriate for the server. Password sign-in, client-held Ed25519 keys and Steam OpenID sign-in are represented in the backend; key and Steam sign-in require a correctly configured public origin and Steam must be enabled. TOTP and account session management are available. Use the server capability and sign-in metadata rather than assuming every option is enabled.

## Instance and community boundaries

Instance administrators do not automatically receive community membership or read private channels through the normal API. They can perform audited instance-level community actions: list metadata, suspend/restore, delete, and transfer ownership. Community membership and roles govern ordinary channel access. A host operator with database or storage access remains a separate infrastructure trust boundary.

The backend provides account status changes, session revocation, address tags and address/network bans. Address tags are keyed hashes; raw sign-in addresses are still retained in the database while the relevant sessions are on record. Do not represent these controls as anonymity from the server operator.

## Public visibility

Configure name, description, language, tags and listing preferences. Public listing is off by default. Publishing the manifest exposes selected instance metadata and recruiting communities, not private messages or account lists. Member counts are opt-in.

Use [Security and Privacy](Security-and-Privacy) for hardening and [Discovery and Interconnect](Discovery-and-Interconnect) for public directory details.

## Source references

- [`docs/backend/API.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/API.md)
- [`docs/backend/ARCHITECTURE.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/ARCHITECTURE.md)
- [`server/src/capabilities.rs`](https://github.com/KRDucky/muster/blob/main/server/src/capabilities.rs)
