# Role-Based Visibility (RBV)

## Overview

Spin the Web implements a security model based on **Role-Based Visibility (RBV)**.

RBV determines whether an element is visible within the context of a session. Visibility controls whether an element may be delivered to the client and therefore whether it effectively exists from the perspective of the current session.

The visibility principle is to omit unauthorized elements and actions rather
than alert users to their denial. Operational errors remain reportable.

Throughout this section, the term *element* refers to any instance derived from `STWElement`, including:

- Portal
- Area
- Page
- Content

RBV follows a **default-invisible** model:

> Except for the Portal Home Page, no element is visible unless visibility can be positively resolved.

Visibility is evaluated independently for every element.

---

## Sessions and Roles

Every session has an associated set of roles.

When a visitor first enters a portal, the set of roles is initialized to **Guest**.

Every user has also an associated set of roles, after authentication, the session roles become the authenticated user's roles.

Examples:

```text
Anonymous Visitor
    Roles = [Guest]
```

```text
Authenticated User
    Roles = [User, Customer]
```

```text
Administrator
    Roles = [User, Administrator]
```

RBV evaluates visibility using the roles associated with the session.

---

## Requestable Elements

All Spin the Web elements are independently requestable.

| Requested Resource | Resolved Resource |
|-------------------|------------------|
| Portal | Portal Home Page |
| Area | Area Main Page |
| Page | Requested Page |
| Content | Requested Content |

Regardless of how an element is reached, visibility is evaluated before the element is delivered to the client.
An invisible page or area redirects to the portal home page. Invisible content is not delivered.

---

## Visibility Resolution

Every element independently resolves its visibility.

Visibility resolution follows the sequence below:

1. Portal Home Page
2. Local RBV evaluation
3. Ancestor inheritance
4. Not visible

#### Portal Home Page

The Portal Home Page is always visible. Descendants still resolve their own
visibility, and may inherit a grant from the home page.

#### Local RBV Evaluation

An element may define visibility assignments for one or more roles.

Example:

```text
Administrator = true
Employees      = false
```

When one or more roles associated with the current session match assignments defined on the element, those assignments participate in visibility resolution.

#### Ancestor Inheritance

If the element cannot determine visibility from its own RBV assignments, resolution is delegated to the parent element. This process continues recursively until a visibility decision is obtained or the hierarchy is exhausted. Inheritance allows visibility policies to be defined at higher levels and reused by descendant elements.

#### No Visibility Resolution

If visibility cannot be resolved locally and no ancestor provides a visibility decision, the element is not visible.

---

## Positive Visibility Aggregation

A session may possess multiple roles. When multiple matching visibility assignments are found, all of them participate in visibility resolution. Visibility is granted whenever at least one matching role grants visibility.

Example:

```text
Administrator = true
Employees      = false
```

Session:

```text
Roles = [Employees]
```

Result:

```text
Not Visible
```

Session:

```text
Roles = [Administrator]
```

Result:

```text
Visible
```

Session:

```text
Roles = [Employees, Administrator]
```

Result:

```text
Visible
```

because the Administrator role grants visibility.

RBV therefore follows a **positive visibility aggregation** model:

> An element is visible if at least one role associated with the session grants visibility.

A role assigned the value `false` does not override visibility granted by another role.

### Inheritance Cutoff on Local Match

Ancestor inheritance is consulted **only** when *none* of the session's roles match a local assignment on the element (implemented in `STWElement.prototype.isVisible` in `stwElements/stwElement.js`). As soon as at least one session role matches a local assignment—even if that assignment is `false`—visibility resolution stops at that element and does **not** climb to parent elements for the session's other roles.

Example:

```text
Page
├── employee = true
└── manager  = true

Content (child of Page)
└── employee = false   (manager is undefined)
```

Session:

```text
Roles = [employee, manager]
```

Result:

```text
Not Visible
```

Because `employee` matches a local rule on the Content (`employee = false`), resolution stops there and `manager = true` on the parent Page is never evaluated.

**Authoring rule:** Whenever a child element narrows visibility by setting a broader role to `false`, it must also explicitly grant `true` to every narrower or more-privileged role that should still see that element (for example, `employee = false` and `manager = true` on the Content).

---

## Independent Visibility of Elements

Visibility is evaluated independently for every element. The visibility of a Page does not imply the visibility of its Content Elements.

Content options may also define role assignments. An option inherits from its
content, or its parent option in a nested menu, when no session role matches a
local assignment. A hidden parent option hides its descendants. Option
visibility controls the choice, not access to its referenced element: the
referenced element must independently be visible.

Consider:

```text
Products Page            Visible to Guest and Editors

├── Product List         No RBV assignment
├── Product Editor       Visible to Editors
└── Search Panel         No RBV assignment
```

Guest session:

```text
Products Page            Visible
Product List             Visible (inherited)
Product Editor           Visible (inherited from the page)
Search Panel             Visible (inherited)
```

Editor session:

```text
Products Page            Visible
Product List             Visible
Product Editor           Visible
Search Panel             Visible
```

The Editor-only assignment above does not match the guest role, so inheritance
continues to the page. To restrict Product Editor, define a local rule for
guest as well. Each element resolves visibility before delivery.

---

## WBLL Content Visibility Setting

A Content Element's WBLL layout can use the `visible` setting in `\s()` to
suppress its output:

```text
\s('visible="false"')
```

WBPL placeholders in the setting can make the value depend on the content or
session data:

```text
\s('visible="@@showcontent"')
```

This setting does not override RBV. RBV is checked first, so `visible="true"`
does not grant access to a Content Element that the session's roles cannot see.
When RBV permits the request, `visible="false"` suppresses the Content response;
`visible="true"` leaves it eligible for normal rendering.

---

## Page and Content Loading

Pages and Content Elements are evaluated independently.

When a Page is requested and found visible, Webspinner returns the HTML page
template. The client then sends a WebSocket `HEAD` message; the server selects
and sends the rendered visible, sectioned contents of the page and its
applicable ancestors.

Each Content request performs its own visibility resolution.

```text
Request Page
    ├── Evaluate Page Visibility
    └── Return Page Template
             ├── Render Content A
             │         └── Resolve Visibility
             ├── Render Content B
             │         └── Resolve Visibility
             └── Render Content C
                       └── Resolve Visibility
```

Consequently, a visible Page may contain:

- visible Content Elements;
- non-visible Content Elements;
- inherited Content Elements;
- no visible Content Elements at all.

---

## Empty Visible Pages

The visibility of a Page and the visibility of its Content Elements are independent concepts.

A Page may therefore be visible even when none of its Content Elements are visible.

Example:

```text
Portal Home Page

├── Welcome Banner        Guest = false
├── News Feed             Guest = false
└── Admin Panel           Guest = false
```

Guest session:

```text
Portal Home Page          Visible
Welcome Banner            Not Visible
News Feed                 Not Visible
Admin Panel               Not Visible
```

Result:

```text
Visible Page
No Visible Content Elements
```

This behaviour is valid and expected.

---

## Summary

Role-Based Visibility (RBV) is the visibility model that underpins security in Spin the Web.

Its principal characteristics are:

- Default-invisible visibility model.
- The Portal Home Page is always visible.
- Every element resolves visibility independently.
- Portal, Area, Page, and Content are independently requestable resources.
- Visibility may be determined locally or inherited from ancestor elements.
- Multiple roles are evaluated using positive visibility aggregation.
- Any local role match—including `false`—stops ancestor inheritance for the element; narrowing a child element requires explicitly granting `true` to any roles that must still see it.
- A visible Page does not imply visible Content Elements.
- A Content Element's WBLL `\s()` setting may suppress its output.
- WBLL visibility settings do not override RBV.
- Every Content request performs its own visibility resolution.
- A visible Page may legitimately contain no visible Content Elements.

See [Security](./Security) for role management and [Role Design Guidelines](./Security#role-design-guidelines).