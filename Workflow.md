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

## Dialogs (`modal` and `modeless`)

- **Studio vs. portal isolation**: Studio `modal` and `modeless` dialogs (`/stws/...`) mount directly on the top Studio document (`window.top.document`). All other (portal) `modal` and `modeless` dialogs mount on their own document (the page document, or the preview iframe's document when `stwIsEmbedded` is true).
- **In-dialog button behavior**: Inside a non-editor `modal` or `modeless` `<dialog>`, actions that target the dialog content itself (blank destination) or an existing content `<article>` (matched by `data-stw-pathname` or content UUID) refresh that content in place via WebSocket `PATCH` instead of reloading the host page:
  - Query actions (`stwfilter`, `stwsearch`, `stwreset`) update the target's query string and send a WebSocket `PATCH` directly without full-page navigation (`stwreset` restores the dialog's initial query string for blank targets).
  - Mutation actions (`stwinsert`, `stwupdate`, `stwdelete`, `stwsubmit`, `stwpwdreset`, `stw`) still execute over HTTP using the target content's own query string, then refresh the target content in place via WebSocket `PATCH` using the post-action query string without forcing the dialog closed (so server-side updates such as regenerated slugs appear immediately).
- **Page-level exceptions**: Authentication actions (`stwlogon`, `stwlogoff`), file downloads (`Content-Disposition: attachment`), external URLs, and explicit destinations that do not match an existing content `<article>` continue to use normal page-level navigation.
