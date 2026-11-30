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

Element editors are modeless and keep a 35rem by 35rem size across tabs,
fitting smaller windows when necessary, so several can remain open at once. Lock and
unlock changes are reflected in the Webbase tree for connected users. Locks
belong to a session: other sessions, including those of the same user, see a
closed lock and cannot edit the element. Each session can open only one editor
per element, including read-only editors; selecting it again focuses the open
dialog. Focused dialogs have a highlighted outline. If the editor is in
another browser tab, the browser may require switching to that tab manually.
A lock is released when its editor closes or its session ends. Deletions
refresh connected Studio trees. Manually edited WBOL files are loaded when
Webspinner restarts; restarting discards unsaved in-memory changes.
Content rendering errors appear in a modal dialog.

### Webbase Explorer

- Tree-based navigation of the portal structure
- Displays root, areas, pages, and individual contents
- Click an element's name to edit it. Use its three-dot menu and choose
  **Open in Portal** to open its page in the Portal Frame (for content, this
  is the containing page or area's main page). Other contents are dimmed while
  the selected content is visible. Click a dimmed content to focus it instead,
  or press Escape to clear the focus; navigation also clears it.
  Names are italic while element changes are unsaved and return to normal after
  those changes are saved or reverted.
- Root and LeadDeveloper see the save disk icon in the Webbase heading.
  Saving also writes modified linked webbaselets: local sources are saved in
  place, and HTTPS sources are saved locally for manual upload. Saving is
  refused if a source changed on disk, the portal was downloaded with
  `PORTAL_URL`, or project-managed webbaselets have unsaved changes.
- Drag an element onto an area or page to move it inside, or onto the top or
  bottom of a sibling to place it before or after. A dashed outline on a
  content indicates an option reference: confirming it leaves the source in
  place. Moves are reflected in connected Studio trees. A move is rejected if
  another session locks the element, one of its descendants, or either parent.
- Keyboard: focus the source and press Ctrl+Shift+M. Focus a destination and
  press Alt+Up or Alt+Down to place before or after, or Alt+Right to move
  inside or add an option. Escape cancels.
- Open a node's actions with the three-dot icon beside its visibility icon.
  Use this menu to create areas, pages, and contents. LeadDeveloper and root
  can export, import, cut, copy, and paste elements.
  Linked webbaselets are read-only until LeadDeveloper or root selects
  **Approve development** on the linked root. Approval is persistent and
  applies to all developers; nested links require their own approval.
  Export downloads the current hierarchy and all languages as WBOL; Portal
  export produces a webbase, while other exports produce a webbaselet.
  References outside the exported subtree, including slug references, remain
  unchanged and may need adjustment in the destination.
- With a tree node or its actions menu focused, use Ctrl+X, Ctrl+C, Ctrl+V
  (or Cmd+X, Cmd+C, Cmd+V), and Delete for cut, copy, paste, and delete.
  The same role and destination restrictions apply as for the menu.
- Import accepts webbaselets and rejects duplicate UUIDs, including conflicts
  with the current webbase. A Page accepts only a webbaselet containing Content
  children. Cut preserves UUIDs; copy assigns new UUIDs and updates internal
  UUID references. Imports and copies retain duplicate slugs but warn about
  ambiguous sibling paths. The clipboard belongs to the current Studio tab.
  Imported and pasted changes are in memory until the webbase is saved.

### File Explorer

The Studio file explorer displays the public directory. Developers can edit and
save `.css`, `.js`, `.html`, `.htm`, and `.txt` files and preview supported
images. Hidden entries are omitted; other files are listed but cannot be opened
in the explorer. Open files have separate tabs with file-type icons. Text edits
are retained when switching tabs and saved with the save icon; save requests are
limited to 2 MiB. If a file has changed on disk since it was opened, reopen it
before saving.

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
