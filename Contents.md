# Contents

A content combines presentation with an optional connector query. Pages group
contents, and may also inherit contents from their ancestor areas.

API contents return their generated response directly over HTTP and can be
consumed by WBLL `O()`. Assigning a section also displays the response on the page
as literal, whitespace-preserving text: HTML and XML are escaped, not rendered.
Base64 responses are decoded before display. An API without a section remains
endpoint-only; a sectioned shortcut to an API can display the response too.

Studio's General tab shows the content properties used by the selected type.
Script, Clientside, and Style hide connector, parameters, and command, and label
the layout editor **Source**. API hides Layout. Shortcut and Error hide connector,
parameters, command, and layout. Common fields remain available, and changing
the type updates field visibility without clearing stored values.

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

Articles and menus default to their enclosing page section's background color.
A transparent section or a modal menu uses `Canvas`; a semitransparent section's
color is composited over its ancestor background colors. Explicit article
backgrounds, such as the error color, take precedence.

At viewport widths of 1024px or less, default responsive menus switch to hamburger dropdowns, both
side panels collapse, and breadcrumbs behave as `mode="none"`. The configured
layouts and panel visibility return above 1024px. Open the hamburger and nested groups by clicking or using
Enter/Space; Escape or a click outside closes the menu. Studio's own panels are
unaffected, while its portal preview adapts to the preview's width.

Set `mode="vertical"` in a Menus content's WBLL `\s(...)` settings to display
a vertical list at any viewport width. Set `mode="horizontal"` to keep it
horizontal at all widths; the default is horizontal above 1024px.

Modal and modeless content dialogs can be dragged by their heading. Captioned
modal dialogs also have an expand/restore button beside the close icon.
To open a modal Menu beside its trigger, capture `stwMenuPosition(event)` in
the click handler and pass the result to `stwOpenModalMenu(resource, position)`.
Keyboard activation uses the trigger's position. Menus are kept within the
viewport when possible and close with Escape or a click outside; other modal
content retains its usual placement.

See [Architecture](./Architecture) and [Security](./Security).
