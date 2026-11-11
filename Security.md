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

### Initial Role Assignment

When a portal is accessed, the requester is automatically treated as a **guest user**.

- The guest user is assigned the `guests` role by default.
- This role governs visibility for unauthenticated users.
- Content not explicitly visible to `guests` will return a `200 OK` with an empty response.

This ensures safe default behavior and prevents metadata leakage.

---

## Authorization: The Visibility Paradigm

Authorization in Spin the Web is based on **visibility**. Content is either:

- **Visible** → served to the requester
- **Invisible** → treated as non-existent, returning a `200 OK` with an empty response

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

### Default Role: Guests

The `guests` role is automatically assigned to the portal home page and its contents. All other elements are invisible to guests unless explicitly made visible.

---

## Predefined Roles

Spin the Web defines the following non-deletable roles:

- `roots`
- `guests`
- `users`
- `administrators`
- `developers`
- `webmasters`
- `translators`

You may define additional roles as needed. A good starting point is your organizational chart.
