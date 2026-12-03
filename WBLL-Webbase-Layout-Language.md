# WBLL: Webbase Layout Language

**WBLL** is a compact, domain-specific language (DSL) for defining the HTML structure and interactive elements of a component. WBLL strings are stored in the `layout` property of [WBOL](./WBOL) objects.

## Syntax

WBLL uses a mnemonic-based syntax where single characters represent HTML elements or complex components.

-   `l('Label Text')`: Renders an HTML `<label>`.
-   `e`: Renders an HTML `<input type="text">`.
-   `b('url;action[;environment;args...]')`: Renders a button that submits a server-side action and then directs the user to the destination URL. Use `.` for the current URL.
-   `\s(...)`: A special command to define settings for the current layout.

Arguments and attributes can be passed in parentheses. The language is processed by a lexer and renderer that translate this compact format into full HTML at runtime.

The action determines the request method and behavior: search/filter use GET; insert/update/delete use PUT/PATCH/DELETE; other actions such as submit and authentication use POST. State-changing actions redirect to the destination, which the browser then loads with GET. Arguments after the action are positional and action-specific. The connector argument names the configured database, Node, API, or other integration endpoint. Chain `p('name;value')` to add destination query parameters and `t('text')` to set the button label.

The `\t`, `\n`, `\r`, and `l()` symbols shape content differently in flex-based
main bodies and table content. See the [WBLL guide](./WBLL#record-sets-and-content-structure)
for their context-specific behavior.

## Data Integration

WBLL uses [WBPL](./WBPL-Webbase-Placeholder-Language) to substitute values
from requests, sessions and records.

For a guide and examples, see [WBLL](./WBLL).