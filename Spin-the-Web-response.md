# Responses to requests

Webspinner resolves a request to an element, an API route or a public file.
Element visibility is checked before delivery.

- A portal or area resolves to its main page. A visible page returns its HTML
  template; an invisible page or area redirects to the portal home page.
- After loading the template, the client establishes a WebSocket. A `HEAD`
  message identifies the page and causes the server to send rendered visible
  contents. Subsequent `PATCH` messages request content or page refreshes.
- An invisible content produces no content response. API and resource content
  types can serve HTTP responses directly.
- In Studio, modal and modeless contents are displayed in the top-level
  document. Responses received by both Studio and its preview reuse the same
  content dialog rather than opening duplicate dialogs.
- Form actions use HTTP, not WebSocket messages. The client handles an action
  response and normally navigates to the resulting URL.

See [Workflow](./Workflow) and [Role-based visibility](./RBV).
