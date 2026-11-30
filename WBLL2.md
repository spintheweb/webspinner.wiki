# WBLL parser

`STWLayout` in `stwComponents/stwWBLL.js` parses a WBLL layout and compiles it
into an asynchronous JavaScript rendering function. The compiled function is
retained on the layout object and run with fields, placeholders, a session and
a rendering context.

## Parsing

A regular expression recognizes symbols, arguments, comments and field cursor
movements. Whitespace is ignored. The parser combines parameter and attribute
symbols with the preceding symbol where applicable. An unrecognized
non-whitespace character raises a `SyntaxError` with its location.

Arguments use the `('...')` form; some symbols require arguments and others
allow them to be omitted. `//` and `/* ... */` comments are ignored. `<` and
`>` move the field cursor. The `j` symbol has special handling for escaped
quotes in JavaScript arguments.

## Rendering

The compiled function invokes WBLL symbol implementations with the current
rendering context. Symbols can use WBPL values, produce HTML or scripts, set
content options and construct actions. Tables render the layout in header,
body and footer contexts.

For user-facing syntax and examples, see [WBLL](./WBLL) and
[WBPL](./WBPL-Webbase-Placeholder-Language).
