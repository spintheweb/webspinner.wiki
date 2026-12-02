# Contents

A content combines presentation with an optional connector query. Pages group
contents, and may also inherit contents from their ancestor areas.

Webspinner checks visibility before serving content; invisible content returns
`204 No Content`. For a page request, Webspinner serves the page template. The
client then uses a WebSocket to request and receive visible content updates.

Menu, tab and accordion options support role-based visibility. Options without
matching role assignments inherit from the containing content or parent menu
option; referenced elements must also be visible.

Accordion option names expand WBPL placeholders using session values and the
first record returned by the accordion's connector query.

Open accordion panels share the accordion's available height and scroll
independently; the first panel takes a larger share than the others.

In menus, an empty option and an option named `-` render as a separator line
in modal or vertical menus. At the top level of a horizontal menu they provide
a spacer.

At viewport widths of 1024px or less, menus switch to hamburger dropdowns, both
side panels collapse, and breadcrumbs behave as `mode="none"`. The configured
layouts and panel visibility return above 1024px. Open the hamburger and nested groups by clicking or using
Enter/Space; Escape or a click outside closes the menu. Studio's own panels are
unaffected, while its portal preview adapts to the preview's width.

Modal and modeless content dialogs can be dragged by their heading.
To open a modal Menu beside its trigger, capture `stwMenuPosition(event)` in
the click handler and pass the result to `stwOpenModalMenu(resource, position)`.
Keyboard activation uses the trigger's position. Menus are kept within the
viewport when possible and close with Escape or a click outside; other modal
content retains its usual placement.

See [Architecture](./Architecture) and [Security](./Security).
