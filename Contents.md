# Contents

A content combines presentation with an optional connector query. Pages group
contents, and may also inherit contents from their ancestor areas.

Webspinner checks visibility before serving content; invisible content returns
`204 No Content`. For a page request, Webspinner serves the page template. The
client then uses a WebSocket to request and receive visible content updates.

Modal and modeless content dialogs can be dragged by their heading.

See [Architecture](./Architecture) and [Security](./Security).
