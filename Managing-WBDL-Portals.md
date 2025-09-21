# Managing WBDL Portals

Spin the Web portals are authored in **WBDL** (Webbaselet Description Language), a modular format designed for clarity and version control. While WBDL files can be edited with any plain text editor, managing large portals can become complex. To address this, **Spin the Web Studio** provides a dedicated web interface for streamlined development.

---

## WBDL Structure and Versioning

WBDL supports **fragment linking**, allowing developers to compose portals from reusable units:

- A fragment may contain a single content item or an entire hierarchy of areas.
- This modularity lends itself naturally to **version control**, especially with Git.

---

## Spin the Web Studio as a Webbaselet

Spin the Web Studio is itself a **webbaselet**, and can be added to any portal.

- It becomes accessible to users assigned the `developers` role.
- Access is triggered by pressing `Alt+F12` while browsing the portal.
- This integration allows developers to manage and evolve the portal directly from within its runtime environment.

---

## Studio Features

Spin the Web Studio enhances WBDL portal management with the following capabilities:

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

- Search and batch-edit across WBDL fragments

### Authorization Management

- Visual role-based visibility mapping
- Identify which roles can access specific content

### Language Management

- Highlight missing translations
- Support for multilingual and multinational configurations

> Note: A site localized in English is not necessarily designed for the US market. Fiscal and legal requirements vary across English-speaking countries. Multinational sites address these distinctions.

### Direct Page Interaction

- Edit content directly from the rendered web page

### Version Control

- Native Git integration for tracking changes and collaboration

---

Spin the Web Studio bridges the gap between raw WBDL editing and scalable portal development. It empowers teams to manage complexity without sacrificing modularity.
