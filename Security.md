# Security

Security in Spin the Web encompasses both **authentication** and **authorization**.

- **Authentication** verifies that an entity is who it claims to be.
- **Authorization** determines whether an authenticated entity can access a given service.

---

## Authentication

Spin the Web supports native authentication via:

- **User/password pairs**
- **Service-based credentials** (e.g., API tokens or external identity providers)

Authenticated entities are assigned one or more roles.

New usernames must contain at least four ASCII letters, digits, underscores or
dots, or be an ASCII email address. Usernames are case-sensitive; `guest` and
`root` are reserved.

### Initial Role Assignment

When a portal is accessed, the requester is automatically treated as a **guest user**.

- The guest user is assigned the `guest` role by default.
- This role governs visibility for unauthenticated users.
- Content not visible to `guest` returns an empty `204 No Content` response.

This ensures safe default behavior and prevents metadata leakage.

---

## Authorization: The Visibility Paradigm

Authorization in Spin the Web is based on **visibility**. Content is either:

- **Visible** → served to the requester
- **Invisible content** → not delivered, returning `204 No Content`
- **Invisible page or area** → redirected to the portal home page

This paradigm simplifies access control and enforces privacy by design.

### Role States

Each role can be in one of three states:

- `true` → explicitly granted
- `false` → explicitly denied
- `undefined` → inherited from parent elements

Inheritance follows a recursive model from the content up to the site root.

### Role Assignment

Roles can be assigned to:

- Individual contents
- Pages
- Areas
- Entire site

If no role is explicitly assigned, it inherits from its parent.

### Default Role: Guest

The `guest` role is automatically assigned to the portal home page and its contents. All other elements are invisible to users without the guest role unless explicitly made visible.

---

## Predefined Roles

Spin the Web defines the following non-deletable roles:

- `root`
- `administrator`
- `guest`
- `user`
- `developer`
- `leaddeveloper`
- `seo`

You may define additional roles as needed. A good starting point is your organizational chart.

The `administrator` role manages users and may assign any role except `root`, `developer`, `leaddeveloper`, and `seo`. LeadDeveloper users may manage `developer` and `seo` assignments; `root` may manage any role. LeadDeveloper and root can create, rename, and delete custom roles; predefined roles are excluded from the management list and cannot be renamed or deleted, but remain available in the role list for visibility assignment. Users with the `developer` role may edit elements whose effective `developer` visibility is true, including localized metadata, and view their explicit visibility rules. SEO users may edit only names, slugs, keywords, and descriptions on elements whose effective `seo` visibility is true. LeadDeveloper and root can change element RBV, but cannot assign visibility to `root` or `administrator`; replacing visibility preserves existing entries for those roles. Root and LeadDeveloper manage connector configurations, except Node connectors, which only root can create, modify, or remove. Developers can list connector names. At the portal level, only `root` is visible; other roles are denied unless an element below the portal explicitly grants visibility. LeadDeveloper and root can read and edit the portal through the WBOL API without changing its runtime visibility.

`DEPLOYED=true` (the default) hides Studio from the webbase tree and protects the project-managed Studio and Common webbaselets from edits; Common remains visible there. Set `DEPLOYED=false` for development to view and edit both. `ALLOW_DEV=false` prevents Studio from loading in either mode.
