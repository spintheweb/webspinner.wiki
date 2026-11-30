# The Webspinner Engine

Webspinner is the Node.js runtime that loads a [Webbase](./WBOL) into memory
and serves its resources.

## Request lifecycle

1. Webspinner resolves a request to an element, an API route or a public file.
   Elements can be addressed by UUID or a localized slug path.
2. A portal or area resolves to its main page. A visible page returns its
   configured HTML template.
3. The client opens a WebSocket. The server selects visible page and inherited
   contents and sends their rendered updates. Contents can also be requested
   individually.
4. A content may execute a connector command and render the returned records.
   Depending on its type, it uses WBLL, text or code; WBPL substitutes
   placeholders where supported.
5. Form actions are sent over HTTP. API and resource content types can also
   serve HTTP responses directly.

See [Workflow](./Workflow), [Connectors](./Connectors) and
[Role-based visibility](./RBV).
