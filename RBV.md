## 9.3 Role-Based Visibility (RBV)

### 9.3.1 Overview

Spin the Web implements a security model based on **Role-Based Visibility (RBV)**.

RBV determines whether an element is visible within the context of a session. Visibility controls whether an element may be delivered to the client and therefore whether it effectively exists from the perspective of the current session.

Throughout this section, the term *element* refers to any instance derived from `STWElement`, including:

- Portal
- Area
- Page
- Content

RBV follows a **default-invisible** model:

> Except for the Portal Home Page, no element is visible unless visibility can be positively resolved.

Visibility is evaluated independently for every element.

---

### 9.3.2 Sessions and Roles

Every session has an associaed set of roles.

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

### 9.3.3 Requestable Elements

All Spin the Web elements are independently requestable.

| Requested Resource | Resolved Resource |
|-------------------|------------------|
| Portal | Portal Home Page |
| Area | Area Main Page |
| Page | Requested Page |
| Content | Requested Content |

Regardless of how an element is reached, visibility is evaluated before the element is delivered to the client.

---

### 9.3.4 Visibility Resolution

Every element independently resolves its visibility.

Visibility resolution follows the sequence below:

1. Portal Home Page
2. Local RBV evaluation
3. Ancestor inheritance
4. Not visible

#### Portal Home Page

The Portal Home Page is always visible.

This guarantees that every portal provides a universally accessible entry point.

This exception applies only to the Portal Home Page itself. No assumptions are made about the visibility of any descendant elements.

#### Local RBV Evaluation

An element may define visibility assignments for one or more roles.

Example:

```text
Administrator = true
Employee      = false
```

When one or more roles associated with the current session match assignments defined on the element, those assignments participate in visibility resolution.

#### Ancestor Inheritance

If the element cannot determine visibility from its own RBV assignments, resolution is delegated to the parent element.

This process continues recursively until a visibility decision is obtained or the hierarchy is exhausted.

Inheritance allows visibility policies to be defined at higher levels and reused by descendant elements.

#### No Visibility Resolution

If visibility cannot be resolved locally and no ancestor provides a visibility decision, the element is not visible.

---

### 9.3.5 Positive Visibility Aggregation

A session may possess multiple roles.

When multiple matching visibility assignments are found, all of them participate in visibility resolution.

Visibility is granted whenever at least one matching role grants visibility.

Example:

```text
Administrator = true
Employee      = false
```

Session:

```text
Roles = [Employee]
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
Roles = [Employee, Administrator]
```

Result:

```text
Visible
```

because the Administrator role grants visibility.

RBV therefore follows a **positive visibility aggregation** model:

> An element is visible if at least one role associated with the session grants visibility.

A role assigned the value `false` does not override visibility granted by another role.

---

### 9.3.6 Independent Visibility of Elements

Visibility is evaluated independently for every element.

The visibility of a Page does not imply the visibility of its Content Elements.

Consider:

```text
Products Page            Visible to Guest

├── Product List         No RBV assignment
├── Product Editor       Visible to Editor
└── Search Panel         No RBV assignment
```

Guest session:

```text
Products Page            Visible
Product List             Visible (inherited)
Product Editor           Not Visible
Search Panel             Visible (inherited)
```

Editor session:

```text
Products Page            Visible
Product List             Visible
Product Editor           Visible
Search Panel             Visible
```

The visibility of one element must never be inferred from the visibility of another.

Each element performs its own visibility resolution before being delivered.

---

### 9.3.7 Programmatic Visibility

Content Elements provide an additional visibility setting that may be controlled programmatically.

Example:

```typescript
content.visible = true;
```

```typescript
content.visible = false;
```

Programmatic visibility takes precedence over RBV and may explicitly override the visibility determined through role evaluation.

Examples:

```text
RBV = Visible
visible = true

Result: Visible
```

```text
RBV = Visible
visible = false

Result: Not Visible
```

```text
RBV = Not Visible
visible = true

Result: Visible
```

Programmatic visibility is intended for situations where visibility depends on business rules, workflow state, application state, or user interaction.

RBV determines the default visibility of an element. Programmatic visibility allows application logic to override that result when necessary.

---

### 9.3.8 Page and Content Loading

Pages and Content Elements are evaluated independently.

When a Page is requested and found visible, Web Spinner returns the page definition to the client.

The page definition identifies the Content Elements that belong to the page. The client then requests those Content Elements asynchronously.

Each Content request performs its own visibility resolution.

```text
Request Page
    │
    ├── Evaluate Page Visibility
    │
    └── Return Page Definition
             │
             ├── Request Content A
             │         │
             │         └── Resolve Visibility
             │
             ├── Request Content B
             │         │
             │         └── Resolve Visibility
             │
             └── Request Content C
                       │
                       └── Resolve Visibility
```

Consequently, a visible Page may contain:

- visible Content Elements;
- non-visible Content Elements;
- inherited Content Elements;
- no visible Content Elements at all.

---

### 9.3.9 Empty Visible Pages

The visibility of a Page and the visibility of its Content Elements are independent concepts.

A Page may therefore be visible even when none of its Content Elements are visible.

Example:

```text
Portal Home Page

├── Welcome Banner        visible = false
├── News Feed             Editors only
└── Admin Panel           Administrators only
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

### 9.3.10 Summary

Role-Based Visibility (RBV) is the visibility model that underpins security in Spin the Web.

Its principal characteristics are:

- Default-invisible visibility model.
- The Portal Home Page is always visible.
- Every element resolves visibility independently.
- Portal, Area, Page, and Content are independently requestable resources.
- Visibility may be determined locally or inherited from ancestor elements.
- Multiple roles are evaluated using positive visibility aggregation.
- A visible Page does not imply visible Content Elements.
- Content Elements support programmatic visibility overrides.
- Programmatic visibility takes precedence over RBV.
- Every Content request performs its own visibility resolution.
- A visible Page may legitimately contain no visible Content Elements.

RBV therefore provides a simple, hierarchical, and predictable mechanism for controlling the visibility of