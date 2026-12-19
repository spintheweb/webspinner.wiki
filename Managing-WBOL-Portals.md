# Managing WBOL Portals

Spin the Web portals are authored in **WBOL** (Webbase Ontology Language).
WBOL files can be edited as text or managed using Spin the Web Studio.

---

## WBOL Structure and Versioning

WBOL supports inline and linked webbaselets:

- A fragment may contain a single content item or an entire hierarchy of areas.
- Separate WBOL files can be maintained in version control.

---

## Spin the Web Studio as a Webbaselet

Studio is a project-managed webbaselet loaded when `ALLOW_DEV=true`. Common
is also project-managed and is loaded at startup. Updates replace the bundled
files; with `DEPLOYED=true`, Studio is hidden in the tree and both are
read-only. Use `DEPLOYED=false` to develop these project webbaselets: Studio's
**Save webbase** then also writes changed Common and Studio elements back to
their own `.wbol` source files, atomically alongside the webbase. A webbaselet
file edited on disk since startup blocks saving until Webspinner restarts.

- It is accessible to users with the `developer` or `seo` role when development
  access is enabled.
- Access is triggered by pressing `Alt+F12` while browsing the portal.
- Studio is unavailable on small screens (viewport width up to 1024px):
  `Alt+F12` does nothing and opening `/stws` returns to the portal. An open
  Studio is not closed when the window is later narrowed, so unsaved edits are
  kept.
- Every Studio save (webbase, files, options, visibility and element or
  settings updates) asks for confirmation first.
- Element and option names may contain HTML. Studio renders it in the tree,
  editor captions and option trees, keeping only `style` attributes and
  Font Awesome classes (for icons) and dropping scripts, embedded content and
  form controls.
- Opening Studio keeps the current portal URL in the preview; closing Studio
  returns to the page currently shown in the preview.
- Opening Studio resets the session language to the portal's default language.
  You can then change languages in the preview without a Studio refresh resetting it.
- This integration allows developers to inspect and edit the portal directly within its runtime environment.

---

## Studio Features

Studio provides the following portal management features.

Drag the vertical splitbars to resize the Studio side panels. The splitbars also
support the arrow keys (hold Shift for larger steps), Home, and End. Panels have
a 20rem minimum width; on narrow windows, Studio hides the right panel first
and restores it when space is available. Empty panels and their splitbars
collapse until content is added.

The breadcrumb sidebar controls hide or show the respective portal panels.
Inside the Studio preview, they affect only the preview, not Studio's panels.
Breadcrumbs include these controls by default; `\s('mode="none"')` omits them.
The current breadcrumb is text rather than a link; ancestor breadcrumbs remain links.
Changing language in the Studio portal preview refreshes Studio in the selected
language. Studio asks for confirmation if editors or files are open, because
refreshing closes them and discards any unsaved changes.

When AI is enabled, use the sparkles icon below Explorer to show or hide the
assistant in the right panel without changing the selected activity.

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
Content rendering errors are logged and shown in place to developers; other
contents continue loading.

The **Connector bindings** form submits the edited element's UUID with its
connector selection, so binding works independently of the Studio page URL.

General and Metadata forms use the same compact, faint-background header
as Options, with right-aligned save icons. Delete elements through the
Webbase tree's element actions menu.
Save icons remain visible but disabled in read-only element editors.
The icons support keyboard activation and retain the form's validation and
signed-action handling. The Metadata tab edits the element's JSON metadata for
the editing language in an Ace JSON editor that fills the available tab space
and still supports F2 expansion.

Element visibility changes are staged locally. Click the header's **Save
visibility** disk icon to apply the changed roles together; closing the editor
without saving discards them. Failed saves retain the pending changes for retry.
Root and administrator visibility remain protected.

The **Options** tab is available only for elements that support options. If it
was selected for a previous element, an element without options opens on
**General** instead.

The content editor's **Options** tab lists options with their referenced
element's icon in a tree. Click an option's name
to edit its reference, localized text, parameters, and permitted visibility
settings in a modal form. **Apply** updates the tree; **Cancel** discards the
form changes. **Delete** removes the option and, after confirmation, its children.
The content header has **Save options** (disk), then **Add option** (plus)
icons aligned right. Use **Add option** for a top-level option or the
**Add child option** (plus) icon at the far right of a menu option
to add a child. Drag onto the top or bottom of an option to place before or
after it, or onto the middle of a menu option to nest it. Drop on the
content header to move back to the top level. Long names are
truncated with an ellipsis. The Webbase tree's
Ctrl+Shift+M and Alt+Up/Down/Right move shortcuts also work here.
Drag a Webbase element onto the options header, or before or after an option,
to add a reference; dropping onto the middle of a menu option nests it.
The original element remains in place. These references are staged like
other option changes.
Choose **Save options** to persist additions, edits, deletions, and moves in
the running webbase; the Webbase save command writes them to disk.
Read-only editors allow inspection but not changes.

Multiline fields in Studio dialogs use Ace. Press **F2** while editing
to open the editor in a larger modal dialog; click **OK** or press **F2**
to keep changes in the form, or click **Cancel** / press **Escape** to
discard them. Closing the modal does not save the form.
For WBLL layouts, the editor highlights symbols, arguments, comments and
placeholders. Press **Ctrl+Space** to suggest WBLL symbols; formatting and
syntax validation are not provided by the editor. Studio displays WBLL layout
destinations (`a`, `A`, `b`, `o`, `O`) as readable localized slug paths
(`layoutRefs=slugs`) and normalizes them back to canonical UUIDs on save,
warning if a path is unresolved or ambiguous.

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
  In multilingual portals, the language badge identifies elements needing
  language review. After checking all portal languages, select **Confirm
  language review** from the node's actions. Read-only elements cannot be
  confirmed until they are editable. Save the webbase to persist confirmation.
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

### Search

- Search accessible element fields in the current language, with optional regular
  expressions, case matching, and whole-word matching. Select a result to open
  its editor.

### Authorization Management

- Visual role-based visibility mapping
- Identify which roles can access specific content

### Direct Page Interaction

- Edit content directly from the rendered web page

Connector and role management are subject to the permissions described in
[Connectors](./Connectors) and [Security](./Security).
