# WBLL (Webbase Layout Language)

The Webbase Ontology Language (WBOL) defines the high-level concept of *content*—a table, a form, or a calendar—used throughout a site. The Webbase Layout Language (WBLL), on the other hand, describes in detail the internal structure and behavior of these content elements. In summary, WBOL specifies what type of content is present (e.g., a table), while WBLL defines how that content is rendered and behaves.

Contents retrieve structured data from various connectors. The associated WBLL then defines how this data is laid out and displayed to users, specifying the presentation and interactive features of the content.

## Record sets and content structure

For data-backed content, the configured connector command and its parameters
produce a record set. The content type invokes the WBLL layout for each record
it renders, then assembles those fragments into its own structure. WBLL defines
the record's layout; it does not iterate the primary record set.

The structural symbols depend on the content type:

- In a non-table content's main body, the parent is a CSS flex container that
  starts with a single child. `\t` adds a child to the flow. `\n` starts a new
  line by adding a line-forcing child and then another child, as if `\n` were
  followed by `\t`. `\r` forces a line break inside a child by adding a
  full-basis element;
- For `type="table"`, the parent is a table. In the table body, `\t` adds a
  `<td>` and `\n` adds a new `<tr>` and `<td>`. `\r` inserts `<br>` inside the
  current cell. The `l()` symbol has section-specific behavior: in the
  `<thead>`, its argument labels a `<th>`; in the `<tfoot>`, its argument
  supplies the text for a `<td>`. In the `<tbody>`, it opens a `<td>` for
  chained cell content.

For example, given a content of type table, WBLL specifies:
- The names of the columns
- Column styles and formatting
- Interactive controls such as links, inputs and action buttons
- The maximum number of rows rendered
- Messages to display when the table has no rows
- The table caption, header, footer, if it is collapsible

The following sections describe syntax and examples.

## Example: A table content

Let's suppose our example content requests data from a relational DB by issuing a `SELECT fCode, fDescription, fPrice, fImageURL FROM tProducts { WHERE [fDescription like '%@txt%'] }`&mdash;`@txt` will be replaced with the querystring variable `txt`.

|fCode|fDescription|fPrice|fImageURL|
|---|---|---|---|
|A001|Rubber duck|8.5|/media/products/A001.png|
|A002|Teddy bear|13|/media/products/A002.png|
|A003|Barbie doll|23|/media/products/A003.png|

Let's apply the following WBLL: 

```
\s('caption="Products" header="This is a list of products" rows="20" nodata="The list is empty" ')
l('Code')a('/product')p('code;@@fcode')f
l('Description')f
l('Price')f('€ #,##0.00')
l('Image')i\a('height="2rem"')
```

## Products
This is a list of products
|Code|Description|Price||
|---|---|---|---|
|[A001](/product?code=A001)|Rubber duck|€ 8.50|<img src="/media/products/A001.png" height="2rem">|
|[A002](/product?code=A002)|Teddy bear|€ 13.00|<img src="/media/products/A002.png" height="2rem">|
|[A003](/product?code=A003)|Barbie doll|€ 23.00|<img src="/media/products/A003.png" height="2rem">|


### How this WBLL works

This WBLL snippet defines the layout and behavior of a table displaying product data. Here’s what each directive does:

- **\s('caption="Products" header="This is a list of products" rows="20" nodata="The list is empty" ')**  
  Sets table-level options:
  - `caption="Products"`: Adds a caption above the table.
  - `header="This is a list of products"`: Adds a header above the table.
  - `rows="20"`: Limits the table to 20 rendered rows.
  - `nodata="The list is empty"`: Displays this message if there are no rows.

- **l('Code')a('/product')p('code;@@fcode')f**
  - `l('Code')`: Defines a column labeled "Code".
  - `a('/product')`: Makes the cell a link to `/product`.
  - `p('code;@@fcode')`: Appends the query parameter `code` with the value of `fCode` from the data row.
  - `f`: Fills the cell with the value of `fCode`.

- **l('Description')f**  
  - `l('Description')`: Defines a column labeled "Description".
  - `f`: Fills the cell with the value of `fDescription`.

- **l('Price')f('€ #,##0.00')**
  - `l('Price')`: Defines a column labeled "Price".
  - `f('€ #,##0.00')`: Formats the value of `fPrice` as currency with two decimals and a euro sign.

- **l('Image')i\a('height="2rem"')**  
  - `l('Image')`: Defines a column labeled "Image".
  - `i`: Renders the value of `fImageURL` as an image.
  - `\a('height="2rem"')`: Sets the image height to 2 rem.

### Result

This WBLL produces a table with four columns:
1. **Code**: A clickable link to the product page, using the product code.
2. **Description**: The product description.
3. **Price**: The product price formatted as currency.
4. **Image**: A product image, displayed at a fixed height.

It also adds a caption and header, limits rendered rows, and sets a message for
empty output.

---

## WBLL Symbols Syntax

WBLL uses a compact, function-like syntax to define how a Spin the Web content element should be rendered in HTML. Each symbol typically starts with a letter followed by parameters in parentheses. Some directives are chainable.

`o('/path/to/content')p('name;value')` embeds local content through a
WebSocket-loaded article placeholder, using the current session. Absolute
external URLs are fetched and included as before. `O()` renders an HTML embed.

### Common Directives

- **j('code') or j**
  Emits JavaScript for the client to load after the content is inserted. Code
  supports WBPL placeholders and preserves line breaks; escape a literal `@`
  as `\@`. Escape a JavaScript quote immediately followed by `)` as `\')`
  so it is not mistaken for the end of the WBLL argument. With no code, `j`
  consumes the current field as JavaScript. In tables, scripts are emitted for
  data rows, not the header or footer.

- **m('format;name;value')**
  Renders a multiline field. An empty format uses a plain multiline field;
  `textarea` explicitly selects a native textarea. `text` uses Ace in plain-text
  mode, `wysiwyg` uses Quill, and `javascript`, `html`, `css`, `json`, `wbll`,
  and `sql` select their corresponding Ace modes (WBLL syntax highlighting is
  available in Studio). Ace follows the system light/dark preference. Other
  formats are rejected. The field name and value may be omitted to use the
  current field.

- **u('name[;saveas]')**
  Renders a file picker. The field name defaults to the active field. `saveas`
  is a WBPL-expanded path under `public`; if empty, the uploaded file keeps its
  original filename at the public root. The field receives the saved URL path.
  Add `\a('multiple')` to select several files. With multiple files and a
  `saveas` path, Webspinner appends `_1`, `_2`, etc. before the extension; with
  no `saveas`, it keeps each original filename. Multiple saved paths are
  submitted as a JSON array in selection order. Existing files are overwritten.
  The total selected file size is limited by `MAX_UPLOADSIZE` in MiB.

- **\s(options)**  
  Sets content-level options.  
  Example options:  
  - `caption`: Content caption, i.e., `<h1></h1>` 
  - `header`: Content header text , i.e., `<header></header>`
  - `footer`: Content footer, i.e., `<footer></footer>` 
  - `nodata`: Message to display when there are no rows
  - `style`: Inline CSS added as the `style` attribute of the content's `<article>`, e.g. `\s('style="max-width:40rem;margin:auto"')`. It is not applied to the `nodata` article, an empty value is ignored, and the value is HTML-escaped. It is not translatable text. Keep it for small tweaks and prefer STW CSS classes and theme variables.
  - `expandable`: Adds an expand/restore icon to the heading of a `modal` or `modeless` dialog (`\s('caption="Details" expandable')`). It defaults to `false`, even for modals, and needs a `caption`. Dialogs are always closable (the close icon is always rendered), so there is no setting for it. `closable` applies only to `Tabs` and `Accordion` children.
  - `key`: Key field in the query of the content
  - `rows`: Maximum number of rows rendered by a Table or List
  - `break`: Field name in a `Table` whose value change inserts a `<tr class="stwTableBreakRow">` grouping header row
  - `disabled` / `enabled`: When `disabled` is truthy (`disabled`, `disabled="true"`) or `enabled` is falsy (`enabled="false"`, `enabled="0"`), editable form and table contents render in read-only mode: `e` and `w` map to `f`, `m` maps to `f` with CR/LF rendered as `<br>`, `d`/`D`/`s`/`S` map to `n`, `c`/`C` and `r` render disabled controls, and `h`, `u`, and `b` are not rendered. In non-table contents, downgraded fields (as well as `f` and `n` inside `l`/`L`) render inside `<output>` elements (with `class="stwMultiline"` for `m` and `aria-live="off"`). Both `enabled` and `visible` support `stwismember;role1,role2` and `stwisnotmember;role1,role2` expressions (`root` bypasses `stwismember`).
  - `Text` resource options (`mime`, `disposition`, `filename`, `header`, `footer`) in a leading `\s(...)` control HTTP `Text` resource delivery.

- **l('Label[;sortField][;footer]') / L('Label')**  
  Defines a form label outside a table (`l` sets `for="..."`, while `L` wraps the following input without `for`). In a table, `l` labels `<th>` cells in `<thead>` (with an optional sort field in argument 2), opens a `<td>` cell in `<tbody>`, and supplies `<td>` summary text in `<tfoot>` from argument 3.

- **a('URL') / A('URL')**  
  Makes the cell content a hyperlink to the specified URL (`A` adds `target="_blank"`). Relative URLs stay on the current origin; absolute URLs retain their destination.

- **p('param;@@field') / q('query')**  
  Appends a query parameter (`p`) or merges a full query string (`q`; `q('.')` copies `@@query_string`) onto a preceding `a`, `A`, `b`, `o`, or `O` symbol.

- **f or f('format')**  
  Fills the cell with the value of the corresponding field.  
  If a format is provided, it formats the value (e.g., `f('€ #,##0.00')` for currency).

- **i('URL') / i('arity;options...') / i('connector;query')**  
  Renders an image from a direct URL, an inline choice list (arity 1 or 2), or a 1–2 column connector query.

- **n('arity;options...') / n('connector;query')**  
  Maps the current field value to plain text using an inline choice list (arity 1 or 2) or a 1–2 column connector query.

- **v('format;name;value')**  
  Formats a literal/placeholder value (numeric or date) and optionally assigns it to `@@<name>`.

- **x / y / z**  
  Declare chart axes (`format;label;unit`) in `Chart` contents; outside charts, `x('0..1')` renders a progress bar and `y`/`z` render text.

- **\a('attribute="value"')**  
  Adds an HTML attribute or style to the rendered element (e.g., `\a('style="text-align:right"')`), merging `class` and `style` attributes. It can also be used standalone (wrapping in `<span>`) or chained onto `\A(...)` / `\n(...)`.

Directives in WBLL are called **symbols** and come in two flavors:

1. **Single-letter symbols** (e.g., `l`, `a`, `p`, `f`, `i`):  
   These are the core building blocks that define the structure and behavior of content elements, such as labels, links, parameters, field values, and images.

2. **Backslash-prefixed symbols** (e.g., `\s`, `\a`, `\A`, `\n`, `\r`, `\t`):
   These symbols set options or shape the layout flow.
   - `\s`: Sets content-level or table-level options (caption, header, row limit, etc.).
   - `\a`: Adds HTML attributes or styles to the preceding symbol.
   - `\A`: Adds HTML attributes or styles to the start of the line symbol.
   - `\n`, `\r`, and `\t`: Shape the main-body flow, with table-specific behavior as described above.

The following sections detail the symbols and provide examples of their usage.

### Chaining Directives

Directives can be chained to build up the behavior and appearance of each column or field. For example:

```
l('Price')f('€ #,##0.00')
```
This defines a "Price" column and formats the value as currency.

### Content settings

- Include `collapsible` in `\s()` to make the caption toggle its content.
- Use `nodata` to specify a message when rendering produces no output.
- `caption`, `header`, `footer` and `nodata` may contain HTML, which is rendered as authored (not escaped). `style` is the exception: its value is escaped as an attribute.
- Use `style` to add inline CSS to the content `<article>` (e.g. `\s('style="max-width:40rem"')`).
- Use `expandable` to let a modal or modeless dialog be expanded and restored; off unless set. All dialogs are closable.

---

## Parser and rendering

`STWLayout` in `stwComponents/stwWBLL.js` parses a layout and compiles it into
an asynchronous JavaScript rendering function. The layout object retains the
function and runs it with fields, placeholders, a session and a rendering
context.

A regular expression recognizes symbols, arguments, comments and field cursor
movements. Whitespace outside arguments is ignored. The parser combines
parameter and attribute symbols with the preceding symbol where applicable.
An unrecognized non-whitespace character raises a `SyntaxError` with its
location.

Arguments use the `('...')` form; some symbols require arguments and others
allow them to be omitted. `//` and `/* ... */` comments are ignored. `<` and
`>` move the field cursor. The `j` symbol has special handling for escaped
quotes in JavaScript arguments.

The compiled function invokes WBLL symbol implementations with the current
rendering context. Symbols can use [WBPL](./WBPL-Webbase-Placeholder-Language)
values, produce HTML or scripts, set content options and construct actions.
Tables render the layout in header, body and footer contexts.

---

## Planned Syntax Improvements (Future Objective)

A proposed alternative would use JavaScript-like argument syntax instead of the
current single-quoted, semicolon-separated form:

- **Parentheses `()`** instead of `('...')`
- **Comma `,` as the argument separator** instead of `;`
- **Arguments quoted** using double `"`, single `'`, or backtick `` ` `` quotes, as in JavaScript

### Example Comparison

**Current Syntax:**
```
l('Code')a('/product')p('code;@@fcode')f
```

**Planned Syntax:**
```
l("Code")a("/product")p("code", "@@fcode")f
```

This syntax is not implemented; use the current form.

