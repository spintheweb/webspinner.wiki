# WBLL: Webbase Layout Language

**WBLL** is a compact, domain-specific language (DSL) for defining the HTML structure and interactive elements of a component. WBLL strings are stored in the `layout` property of [WBDL](./WBDL) objects.

## Syntax

WBLL uses a mnemonic-based syntax where single characters represent HTML elements or complex components.

-   `l('Label Text')`: Renders an HTML `<label>`.
-   `e`: Renders an HTML `<input type="text">`.
-   `b(';Button Text')`: Renders an HTML `<button>`.
-   `\s(...)`: A special command to define settings for the current layout.

Arguments and attributes can be passed in parentheses. The language is processed by a lexer and renderer that translate this compact format into full HTML at runtime.

## Data Integration

WBLL uses [WBPL](./WBPL-Webbase-Placeholder-Language) to seamlessly integrate dynamic data into the rendered HTML.

For a detailed guide on all available symbols and advanced examples, see the main [WBLL](./WBLL) page.