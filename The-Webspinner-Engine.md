# The Webspinner Engine

The **Webspinner** is the active, server-side runtime engine of a Spin the Web application. It acts as a "server-side
webbrowser," receiving client requests and dynamically generating responses by interpreting the application's
[Webbase](./WBOL).

## Request Lifecycle

When a client requests a URL, the Webspinner executes the following process:

1. **Receives Request**: The Webspinner receives the incoming HTTP request from the client.
2. **Consults the Webbase**: It navigates the hierarchical WBOL structure to find the resource (e.g., a `Page` or
   `Content` object) that matches the requested URL's slug.
3. **Fetches Data**: It uses the `connector` (connector name) and `command` properties of the matched WBOL object to fetch
   and shape the necessary data.
4. **Renders Layout**: It takes the `layout` string (written in [WBLL](./WBLL)) from the WBOL object and renders it.
   During this "spinning" process, it injects the fetched data using [WBPL](./WBPL-Webbase-Placeholder-Language).
5. **Sends Response**: It sends the final, fully rendered HTML or data (for APIs) back to the client.
