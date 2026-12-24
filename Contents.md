# Contents

A content combines presentation with an optional connector query. Pages group
contents, and may also inherit contents from their ancestor areas.

API contents return their generated response directly over HTTP and can be
consumed by WBLL `O()`. Assigning a section also displays the response on the page
as literal, whitespace-preserving text: HTML and XML are escaped, not rendered.
Base64 responses are decoded before display. An API without a section remains
endpoint-only; a sectioned shortcut to an API can display the response too.

`Text` contents serve HTML fragments by default, or act as raw HTTP text
resources without changing WBOL:

- **Slug extension inference**: Known extensions (`.csv`, `.tsv`, `.txt`, `.xml`,
  `.json`, `.md`, `.ics`, `.yaml`, `.yml`, `.css`, `.js`, `.mjs`, `.svg`) set
  `Content-Type` automatically; unknown or versioned suffixes (such as
  `release-2.0`) remain `text/html`.
- **Leading `\s(...)` directive**: An optional leading `\s(...)` in `<layout>`
  supports `mime` (or `contentType`), `disposition` (`attachment` or `inline`),
  `filename`, `header`, and `footer` (WBPL-expanded and stripped before output).
  Setting `filename` implies `attachment`; `disposition="attachment"` defaults
  `filename` to the content's `slug`. Dynamic `mime` values containing `@`
  reject `text/html`, `application/xhtml+xml`, and `image/svg+xml`.
- **Empty-layout auto-serialization**: When `<layout>` has no body on a
  resource `Text` content, connector records serialize automatically as JSON,
  RFC 4180 CSV/TSV, or XML 1.0 (`<rows><row>...</row></rows>`, passing
  single-column `value` raw XML through verbatim).
- **Page display & downloads**: Non-HTML `Text` contents render escaped in
  `<pre>` when displayed on a page over WebSocket. Form actions (such as
  `stwfilter`) that receive `Content-Disposition: attachment` download the
  fetched Blob directly in `stwClient.js` without re-executing the query.

Studio's General tab shows the content properties used by the selected type.
Resource hides connector, parameters, and command, and labels the layout editor
**Source**. API hides Layout. Shortcut and Error hide connector, parameters,
command, and layout. Common fields remain available, and changing the type
updates field visibility without clearing stored values.

Webspinner checks visibility before serving content; invisible content returns
`204 No Content`. For a page request, Webspinner serves the page template. The
client then uses a WebSocket to request and receive visible content updates.

### Conventional resource bundles

Any Portal, Area (including webbaselets), or Page may define unsectioned direct
children with language-invariant slugs to attach styles, HTML templates,
localized UI messages, and client scripts without hardcoding resource URLs:

- `style.css` (`Resource`) — stylesheet loaded first
- `templates.html` (`Resource`) — `<template id="...">` fragments mounted into
  a hidden container (helper: `stwTemplate(id)`)
- `messages.json` (`Resource`) — per-language JSON key/string catalog merged
  outermost-to-innermost into `window.stwMessages` (helper: `stwMsg(key, params)`)
- `script.js` (`Resource`) — script executed last, after styles, templates, and
  messages are ready

On page load (`HEAD`), `STWPage.resources()` walks the page's ancestor chain
(respecting RBV and `inheritContents="false"`) and sends the visible bundle URLs
in deterministic outermost-to-innermost order (`Portal -> outer Areas -> inner
Areas -> Page`) in the `AUTH` message. `stwClient.js` loads the four phases in
order before dispatching subsequent WebSocket content updates. `stwStudio.wbol`
and `stwCommon.wbol` follow this convention directly.

Within each element and page section, sibling contents sharing the same integer
part of `sequence` (including `0` and unset sequences) form an exclusive group
ordered numerically by `sequence`. Only the first RBV-visible content in each
group is rendered; the remaining contents in that group are ignored.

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
dialogs always have a close icon. Add `expandable` to `\s()` (off by default)
to also show an expand/restore button on a modal or modeless dialog.
To open a modal Menu beside its trigger, capture `stwMenuPosition(event)` in
the click handler and pass the result to `stwOpenModalMenu(resource, position)`.
Keyboard activation uses the trigger's position. Menus are kept within the
viewport when possible and close with Escape or a click outside; other modal
content retains its usual placement.

See [Architecture](./Architecture) and [Security](./Security).
