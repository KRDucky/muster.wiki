# Community management

A community is a group within a Muster instance. Multiple communities can live on one instance, and each has its own membership, roles, channels and content.

## Organization

- Roles and membership control community-wide actions.
- Game groups organize activities by game or unit and can have scoped roles.
- Channel categories organize channels; channel and category overrides refine access.
- Recruitment may be closed, open or application-based, independent of the instance's account registration policy.
- Invites, applications, bans and audited moderation are part of the backend contract.

The backend includes messages, forums, documents, blogs, pages, calendar, forms, polls, tasks, availability, levels and media features. Use [Feature Status](Feature-Status) to distinguish backend support from client integration.

## Permission resolution

1. The community owner has community permissions and must transfer ownership before leaving.
2. The server starts with the union of community roles, including the default everyone role.
3. For a channel in a game group, group roles add scoped permissions.
4. Overrides apply in group, category, then channel order. Within each level the default role, other active roles, then individual member overrides are applied; denies win within a step, and a later step takes precedence.
5. Without `channels.view`, a channel is hidden to the member and returns 404.

Role hierarchy restricts which roles and members another member can manage. Users cannot grant permissions they do not hold. The server's permission catalog is authoritative; never depend on client controls for enforcement.

## Moderation

Review permissions using least privilege. Use explicit roles for moderators, recruiters and channel managers. Review audit logs after sensitive changes. Test a restricted channel using a non-administrator test account, and keep an ownership recovery procedure.

## Source references

- [`docs/backend/ARCHITECTURE.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/ARCHITECTURE.md)
- [`docs/backend/API.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/API.md)
- [`server/tests/http.rs`](https://github.com/KRDucky/muster/blob/main/server/tests/http.rs)
