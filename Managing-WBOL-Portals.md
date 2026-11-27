# Managing WBOL Portals

Spin the Web portals are authored in **WBOL** (Webbaselet Ontology Language), a modular format designed for clarity and version control. While WBOL files can be edited with any plain text editor, managing large portals can become complex. To address this, **Spin the Web Studio** provides a dedicated web interface for streamlined development.

---

## WBOL Structure and Versioning

WBOL supports **fragment linking**, allowing developers to compose portals from reusable units:

- A fragment may contain a single content item or an entire hierarchy of areas.
- This modularity lends itself naturally to **version control**, especially with Git.

---

## Spin the Web Studio as a Webbaselet

Spin the Web Studio is itself a **webbaselet**, and can be added to any portal.

- It becomes accessible to users assigned the `developer` role.
- Access is triggered by pressing `Alt+F12` while browsing the portal.
- This integration allows developers to manage and evolve the portal directly from within its runtime environment.

---

## Studio Features

Spin the Web Studio enhances WBOL portal management with the following capabilities:

Drag the vertical splitbars to resize the Studio side panels. The splitbars also
support the arrow keys (hold Shift for larger steps), Home, and End. Panels have
a 20rem minimum width; on narrow windows, Studio hides the right panel first
and restores it when space is available. Empty panels and their splitbars
collapse until content is added.

Element editors are modeless, so several can remain open at once. Lock and
unlock changes are reflected in the Webbase tree for connected users. Content
rendering errors appear in a modal dialog.

### Webbase Explorer

- Tree-based navigation of the portal structure
- Displays root, areas, pages, and individual contents

### Data Connection Management

- Connection string configuration
- Query language agnosticism
- Preprocessor support (note: injection prevention is developer responsibility)

### Roles and User Management

- Role definitions aligned with organizational charts
- Management levels for web operations

### Element Management

- Create, edit, and organize portal elements

### Template Editing

- Modify reusable templates across the portal

### Find and Replace

- Search editable element fields in the current language, with optional regular
  expressions, case matching, and whole-word matching. Select a result to open
  its editor.

### Authorization Management

- Visual role-based visibility mapping
- Identify which roles can access specific content

### Language Management

- Highlight missing translations
- Support for multilingual and multinational configurations

> Note: A site localized in English is not necessarily designed for the US market. Fiscal and legal requirements vary across English-speaking countries. Multinational sites address these distinctions.

### Direct Page Interaction

- Edit content directly from the rendered web page

---

Spin the Web Studio bridges the gap between raw WBOL editing and scalable portal development. It empowers teams to manage complexity without sacrificing modularity.
