# WBPL: Webbase Placeholder Language

WBPL substitutes values in connector commands, parameters and supported
layouts. Placeholder names are case-insensitive; values retain their case.

## Sources

- `@name` normally refers to a query-string parameter or cookie. Cookies are
  loaded after query parameters and overwrite a parameter of the same name.
- `@@name` can refer to a record field, request header or session/application
  value. For example, `@@stwlanguage` is the session language and
  `@@stwdefaultlanguage` is the portal's default language.
- Submitted action fields are available as both `@name` and `@@name`.

`@@query_string` contains the current request's query string without the leading
`?`. WebSocket page loads and content refreshes use an isolated placeholder map
built from the resource URL and the message's search parameters. Concurrent
requests from Studio or another tab do not change that map during rendering.

The current record supplies field values during rendering. `@@stwrows`
contains the number of records returned by a content query. The login
placeholders `@@stwlogin`, `@@stwloginname`, `@@stwloginid` and `@@stwroles`
(comma-separated effective role IDs) are always defined, including for guests. `@@stwnow` resolves in real time on lookup to the
server-local ISO 8601 timestamp (`YYYY-MM-DDTHH:mm:ss` without trailing `Z`),
lazily cached once per `WBPL` call; it is non-enumerable in the session map and
can be overridden explicitly with `.set("@@stwnow", ...)`.

## Substitution

- Names use one to three `@` characters followed by letters, digits,
  underscores, periods or dollar signs, ending in a letter, digit or
  underscore. A missing or empty value substitutes an empty string.
- Use `\@` for a literal `@`.
- A placeholder enclosed in single or double quotes has occurrences of that
  quote doubled in its value. A quoted placeholder followed by `...` is split
  on commas and each value is quoted separately; an unquoted `@list...`
  expands trimmed comma-separated items without adding quotes.
- A `[...]` group containing placeholders is evaluated before `{...}` groups
  and is retained without brackets if at least one placeholder has a value. If
  all are empty, the group and an adjacent word are removed. Groups without
  placeholders are left unchanged.
- A `{...}` group containing placeholders is retained without braces if at
  least one has a value; otherwise it is removed. Groups without placeholders
  are left unchanged.

For example, `WHERE [name = '@name']` removes `WHERE` when `@name` is empty.
WBPL performs textual substitution, not parameterized SQL: developers must
account for injection risks when constructing commands.
