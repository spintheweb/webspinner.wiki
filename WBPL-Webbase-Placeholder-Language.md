# WBPL: Webbase Placeholder Language

**WBPL** is the simple and effective data-binding mechanism used within Spin the Web. Its purpose is to inject dynamic
data into [WBLL](./WBLL) strings during the rendering process.

## Syntax

WBPL uses special prefixes to denote placeholders:

- `@@placeholder`: Used for data that comes from a record set or the fields of a connector command. For example, in
  `hl('@@name')`, `@@name` would be replaced by the value of the `name` field from the current record.
- `@placeholder`: Used for global or session-level data. For example, `@session` could be replaced by the current user's
  session ID.

These placeholders can be used as the content of an element or as the value of an HTML attribute, as seen in
`\a('alt="logo @@altezza"')`.

Placeholder names are stored and matched in lowercase, regardless of the case
used in field names, request parameters, cookies, or WBPL references. Values
retain their original case. Names that differ only by case identify the same
placeholder.

The `@@stwrows` placeholder contains the number of records returned by the connector. It is available when evaluating content settings such as `header` and `nodata`, and in List layouts, including the `rows` setting.

-
  - Placeholders are sequences matching: (@{1,2}[a-zA-Z0-9_$.]*[a-zA-Z0-9_]), e.g., @$user, @@email.to, @@role,
    @_status. Single @ placeholders reference querystring parameters or cookies--to distinguish the two I use @_ for cookies.
    Double @@ placeholders reference recordset fields, session, global or server variables in that order.
-
  - Placeholders are replaced with their values from the `placeholders` map, or "" if not found.
-
  - Use \@ to escape the @ character.
-
  - Square brackets []: If all placeholders inside are empty, remove the brackets and either the first or last word
    sequence adjacent to them. Brackets are always removed.
-
  - Curly brackets {}: If all placeholders inside are empty, remove the brackets and their content. Brackets are always
    removed.
-
  - Square brackets inside curly brackets follow the above rules.
-
  - Only innermost square brackets are processed for removal.
-
  - Placeholders inside single or double quotes double the quote character in their value.
-
  - Placeholders with ... after quoted delimiters are split by comma and quoted individually.
