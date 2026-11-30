# Request workflow

| Step | Client | Webspinner |
| --- | --- | --- |
| Page request | Requests a portal, area or page over HTTP. | Checks visibility and serves the resolved page template, or redirects to the home page. |
| Initial contents | Opens a WebSocket and sends a `HEAD` message identifying the page. | Sends authorization information and rendered visible, sectioned contents from the page and its applicable ancestors. |
| Content update | Sends a WebSocket `PATCH` message for a content or page. | Renders and sends the requested visible content updates. |
| Dialog or embedded content | Requests the content over the WebSocket. | Returns the rendered content for insertion in the requested location. |
| Form action | Sends an HTTP request with a signed action token and submitted fields. | Verifies the action and executes it; the client handles the result and normally navigates to the destination. |

Search and filter actions use HTTP GET; insert, update and delete use PUT,
PATCH and DELETE respectively; submit and authentication actions use POST.
WebSocket `HEAD` and `PATCH` are message methods, not HTTP form methods.
See [Responses](./Spin-the-Web-response) and [Connectors](./Connectors).
