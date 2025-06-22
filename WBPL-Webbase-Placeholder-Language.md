# WBPL: Webbase Placeholder Language

**WBPL** is the simple and effective data-binding mechanism used within Spin the Web. Its purpose is to inject dynamic data into [WBLL](./WBLL) strings during the rendering process.

## Syntax

WBPL uses special prefixes to denote placeholders:

-   `@@placeholder`: Used for data that comes from a record set or the fields of a data source query. For example, in `hl('@@name')`, `@@name` would be replaced by the value of the `name` field from the current record.
-   `@placeholder`: Used for global or session-level data. For example, `@session` could be replaced by the current user's session ID.

These placeholders can be used as the content of an element or as the value of an HTML attribute, as seen in `\a('alt="logo @@altezza"')`.