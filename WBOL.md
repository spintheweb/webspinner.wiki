# WBOL (Webbase Ontology Language)

WBOL is the XML language that describes a Webbase's structure, navigation,
content, and data bindings. Webspinner loads it into an element tree.

## Elements

- `webbase` is the root of a portal; `webbaselet` defines a reusable module.
- `area` organizes pages and other areas.
- `page` groups contents.
- `content` defines a presentation, its section, and optionally a connector query.
  The `shortcut` content type refers to another element.

Elements have a `uuid` and a localized `name`; a name's `text` can specify `xml:lang`, and elements with path segments (`area`, `webbaselet`, `page`, and `content`) also specify a URL `slug` (`webbase` has no `slug`). Untagged text uses the webbase's default language. A `children` element contains nested elements.
Every element can also include localized `metadata`: one JSON object per
language, in a `text` element, describing the element for humans and agents,
for example its purpose, technical notes or ownership. Webspinner manages the
`created`, `author` and `modified` keys: creating an element through the WBOL
API stamps all three, and every later change updates `modified` in each
metadata language and in the portal's default language.
Invalid JSON, or JSON that is not an object, is rejected; saving empty metadata
removes that language's entry.
Generate identifiers with `newId()`: they use a lowercase type prefix (`w`
for a webbase, `a` for an area or webbaselet, `p` for a page, and `c` for
content) followed by 22 base62 digits. References must use the generated identifier.
Slugs may contain hyphens and periods; Studio preserves them when saving edits.
Visibility can be granted to roles through `visibility` and `role` elements.
Content options may also contain a `visibility` element after their localized
text and before nested options. An option inherits from its containing content,
or from its parent option for nested menus, when no session role is assigned
locally. Matching role grants are combined positively. An option cannot make
its content or referenced element visible; those retain their own visibility
checks. In Studio, LeadDevelopers and root can edit option visibility in the
Options tab.
The WBOL API returns transient option IDs; retain them when replacing options
so existing visibility assignments remain associated with the same options.
Contents specify a `type`, an optional `section`, localized `layout` text, and
optionally a `query` whose `connector` is a connector ID. Depending on the content
type, layouts contain [WBLL](./WBLL), text, or code.

## Linked webbaselets

A webbase, area or webbaselet can include a separate webbaselet in its
`children`:

```xml
<webbaselet uuid="a5SgchgDWf1i2qYfrfoON4h" src="https://example.org/bpms.wbol"/>
```

The UUID must match the referenced webbaselet. `src` is a local path relative
to the containing file or an HTTPS URL; relative links in HTTPS sources resolve
against that source URL. Webspinner loads links before accepting requests and
logs and skips unavailable, structurally invalid, duplicate or recursive links.
Loading performs structural checks, not full XSD validation. The
reference remains in the containing file. Only link trusted sources: webbaselets
can contain executable content.

For HTTPS links, a local `.wbol` file with the same root UUID beside the
containing file takes precedence over the remote source. Saving changes to an
HTTPS webbaselet creates a local `<uuid>.wbol` there if no local copy exists;
upload it to the remote source manually if desired. Remove or replace the
local copy to use the remote version again. Local linked files are saved in
place. Webbase save checks for external modifications before writing.

Linked webbaselets are read-only until a LeadDeveloper or root approves
development in Studio. Developers can inspect elements visible to their roles
before approval. Approval applies to all developers and is stored in
`<webbase-file>.forks.json` beside the webbase; keep this file with the webbase
when moving the installation. Nested linked webbaselets require separate
approval. Approval is tied to the linked UUID and resolved source. Inline
webbaselets and the project-managed Studio and Common webbaselets are not
subject to this approval.

Studio disallows moving ordinary elements across linked-file boundaries.
Moving or deleting a linked root changes only its reference; it does not
delete the source file. Moving an HTTPS link to a different source directory
copies an existing local override there so it remains effective after restart.
The webbase's `mainpage` must still reference a page defined in the webbase
document itself.

If a content fails to load or render, other contents continue loading.
Non-developers do not see the failed content; developers see an error content
in its place. Its heading links the failed content's full path to its Studio
editor. The error message is visible, and the content's JSON is in a collapsed
definition section. The definition contains the content's subtype, name, slug,
metadata, CSS class, section, sequence, connector, query, parameters, layout,
and content type. Localized values follow the session language and fallback rules.
Errors are also logged on the server.

## Languages and cultural variants

The first entry in the webbase's `langs` attribute is its default authoring
language (`@@stwdefaultlanguage`); the list also supplies Studio and the
`Languages` content with language choices. Text can use BCP 47 `xml:lang` tags.
An untagged value uses the webbase default, including in an included
webbaselet; an explicitly tagged value retains its own language.
Before changing the webbase default, explicitly tag any untagged source text
and reload the webbase; this prevents a default change from silently
reinterpreting existing content.

The session's `@@stwlanguage` holds the requested language tag, including any
region. A new session takes the first valid preference from `Accept-Language`,
or the webbase default; a user's explicit language choice is retained.
The WebSocket client can also supply its language preferences. A region
describes the requested cultural variant, not the visitor's physical location.

For example, with an Italian-default webbase and a request for `ja-US`,
Webspinner first selects an authored `ja-US` override, then the Italian US
cultural source `it-US`, then a language-only `ja` override, then `it`. If
none exists, it uses the first nonempty available source, including one in a
webbaselet. An exact match does not require translation. Missing non-default
layouts inherit the default layout; an explicitly empty default layout retains
the content type's built-in default behavior.

**Translation is not yet implemented.** The translation call currently returns
the selected source unchanged, so a `ja-US` visitor may see Italian text.
It does not contact a service or translate WBLL, HTML, scripts, metadata, or
data. A future translator must preserve WBLL syntax, code, identifiers and
placeholders, distinguish human-readable text from other values, and report
failures while showing the source. It must not be treated as operational until
those requirements are met.

Studio supports authoring overrides in its configured `langs`. WBOL API callers
can request `fallback=false` to inspect exact name, slug, metadata and layout
values. Layout references are stored as UUIDs; Studio can display their
localized slug paths while editing and converts them back on save. This does
not preserve external bookmarks when a slug changes; no redirect history is
created. Missing page navigations redirect to the homepage; missing static
assets continue to return 404.

The element-level `verified` flag defaults to `true`; this does not imply
human review. When an authored translation override exists and its selected
source changes, the element is marked unverified. Changes to a source with no
authored translation override do not require language review. This flag is
still element-wide: Studio does not yet identify individual stale overrides.
It is advisory and does not affect rendering. Studio saves it with the webbase.

Developers can confirm an editable element through
`POST /wbol/:uuid/verify` with its current `modified` timestamp in the JSON
body. A changed or locked element cannot be confirmed until it is reviewed
again. Ordinary element PATCH requests cannot set `verified`.

## Example

```xml
<webbaselet xmlns="https://spintheweb.org/schemas/wbol.xsd"
    uuid="a2IhIdHdDH4OdMbMkILjdA8" langs="en" version="1.0">
  <name><text xml:lang="en" slug="example">Example</text></name>
  <children>
    <page uuid="p6niodscfsUA1quUVMZQdx1" origin="a2IhIdHdDH4OdMbMkILjdA8">
      <name><text xml:lang="en" slug="home">Home</text></name>
      <children>
        <content uuid="c6eqU3Mv8gxMIFmKuElFDBD" origin="a2IhIdHdDH4OdMbMkILjdA8" type="text" section="main">
          <name><text xml:lang="en" slug="welcome">Welcome</text></name>
          <layout><text xml:lang="en"><![CDATA[Welcome]]></text></layout>
        </content>
      </children>
    </page>
  </children>
</webbaselet>
```

See the [WBOL schema](https://github.com/spintheweb/schemas/blob/main/wbol.xsd)
for the complete structure and supported attributes.
