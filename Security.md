# Security

Security in Spin the Web encompasses both **authentication** and **authorization**.

- **Authentication** verifies that an entity is who it claims to be.
- **Authorization** determines whether an authenticated entity can access a given service.

---

## Authentication

Spin the Web supports native authentication with user/password pairs. Authenticated users are assigned one or more roles.

Signed-in users can change their password at `/stwc/account/profile` by providing their
current password and confirming the new one.

New usernames must contain at least four ASCII letters, digits, underscores or
dots, or be an ASCII email address. Usernames are case-sensitive; `guest` and
`root` are reserved.

### Initial Role Assignment

When a portal is accessed, the requester is automatically treated as a **guest user**.

- The guest user is assigned the `guest` role by default.
- This role governs visibility for unauthenticated users.
- Content not visible to `guest` returns an empty `204 No Content` response.

## Authorization: role-based visibility

Authorization in Spin the Web is based on **visibility**. Content is either:

- **Visible** → served to the requester
- **Invisible content** → not delivered, returning `204 No Content`
- **Invisible page or area** → redirected to the portal home page

The [RBV rules](./RBV) describe inheritance and how multiple roles interact.

### Role States

Each role can be in one of three states:

- `true` → explicitly granted
- `false` → an explicit non-grant for that role
- `undefined` → inherited from parent elements

Matching role assignments are combined: a `true` grant for any session role
allows visibility even if another matching role is `false`. If no session role
matches, visibility is inherited from the parent.

### Role Assignment

Roles can be assigned to:

- Individual contents
- Pages
- Areas
- The portal

If no session role matches an assignment, visibility is inherited from the parent.

### Default Role: Guest

New sessions have the `guest` role. The portal home page is always visible;
its contents still resolve their own visibility and may inherit it. Other
elements are visible only when their local or inherited rules grant access.

---

## Predefined Roles

Studio Settings manages roles declared in the webbase's top-level visibility
registry, excluding predefined roles. Its list shows a user-tag icon and a clickable
role name; the name opens an editing dialog and the header's plus opens a creation
dialog. Roles found only in user assignments or descendant visibility do not
appear in this management list. Save the webbase to persist registry and
visibility changes; user assignment changes are written immediately. The
separate `ROLES` file is no longer used.

Studio Structure's Visibility list is a separate preview control. Selecting roles
updates the webbase tree's eye icons using their combined role-based visibility,
without changing access permissions, visibility assignments, or the tree's expanded
nodes. No selection uses the developer's current session roles. The selected roles
remain active while switching Studio activities and refreshing the tree.

Spin the Web defines the following non-deletable roles:

- `root`
- `administrator`
- `guest`
- `user`
- `developer`
- `leaddeveloper`
- `seo`
- `ai_agent`

Additional roles can be defined for a portal.

The `administrator` role manages users and may assign any role except `root`, `developer`, `leaddeveloper`, `seo`, and `ai_agent`. LeadDeveloper users may manage `developer`, `seo`, and `ai_agent` assignments; `root` may manage any role. LeadDeveloper and root can create, rename, and delete custom roles; predefined roles are excluded from the management list and cannot be renamed or deleted, but remain available in the role list for visibility assignment. Users with the `developer` role may edit elements whose effective `developer` visibility is true, including localized metadata, and view their explicit visibility rules. SEO users may read metadata and edit only names and slugs on elements whose effective `seo` visibility is true. The `ai_agent` role is exclusive (cannot be combined with other roles and does not imply `user`), is not gated by `ALLOW_DEV` or `ALLOW_AI`, and gives read-only WBOL API access (GET only) to the name, slug, and metadata of elements whose effective `ai_agent` visibility is true, as well as structured `stw.agent.v1` portal/element blueprints over HTTP Basic Auth; it has no Studio access. LeadDeveloper and root can change element RBV, but cannot assign visibility to `root` or `administrator`; replacing visibility preserves existing entries for those roles. Root and LeadDeveloper manage connector configurations, except Node connectors, which only root can create, modify, or remove. Developers can list connector names. At the portal level, only `root` is visible; other roles are denied unless an element below the portal explicitly grants visibility. LeadDeveloper and root can read and edit the portal through the WBOL API without changing its runtime visibility.

`DEPLOYED=true` (the default) hides Studio from the webbase tree and protects the project-managed Studio and Common webbaselets from edits; Common remains visible there. Set `DEPLOYED=false` for development to view and edit both; saving the webbase then also persists their changes to the configured webbaselet files. `ALLOW_DEV=false` prevents Studio from loading in either mode.

## Enterprise SSO (OpenID Connect)

Webspinner supports OpenID Connect (OIDC) Authorization Code Flow with PKCE (`S256`) for enterprise identity providers (such as Microsoft Entra ID, Okta, Google Workspace, and Keycloak) while keeping Spin the Web `users.json` and RBV roles as the sole source of authorization:

- **External Authentication, Local Authorization**: When `OIDC_ISSUER` and `OIDC_CLIENT_ID` are set, `GET /stw/auth/oidc/login` redirects to the IdP and `GET /stw/auth/oidc/callback` verifies the signed ID token (`iss`, `aud`, `exp`, `nbf`, `nonce`, and JWKS signature), rotates the session, and maps the verified identity to an enabled Spin the Web account in `USERS`.
- **Identity Linking (`externalId`)**: Accounts are matched by `externalId` (`${iss}|${sub}` or `sub`). When `OIDC_LINK_BY_EMAIL=true` (the default), a first verified login (`email_verified: true`) matching a single unlinked local account by `email` automatically binds its `externalId`. Unprovisioned and disabled accounts are denied (`403`).
- **Protected Accounts**: `root` and `ai_agent` accounts can never authenticate via SSO. Set `AUTH_LOCAL=false` to disable local password login for non-`root` accounts while keeping SSO enabled.

### CIE / SPID (Italian Public Administration)

For Italian PA deployments requiring **Entra con CIE** or **SPID**, place a CIE/SPID-compliant OIDC broker or accredited aggregator (e.g. Keycloak with the CIE/SPID OIDC provider, SATOSA / `spid-cie-oidc`, Lepida, InfoCert, Namirial, or Aruba) in front of Webspinner:

- The broker handles AgID OpenID Federation trust chains, signed JAR/`private_key_jwt` assertions, `SpidL2`/`SpidL3` assurance levels, and JWE decryption, exposing standard OIDC + PKCE to Webspinner.
- Configure `OIDC_LABEL="Entra con CIE"` (or `"Entra con CIE / SPID"`), `OIDC_SUBJECT_CLAIM` (for example `fiscal_number` or `https://attributes.eid.gov.it/fiscal_number` if the broker does not map Codice Fiscale directly into `sub`), and store each authorized user's Codice Fiscale (or `${OIDC_ISSUER}|<Codice Fiscale>`) in `externalId` on their `users.json` record. `stwOidc.js` automatically falls back to `userinfo_endpoint` when the configured subject claim is absent from the ID token.
