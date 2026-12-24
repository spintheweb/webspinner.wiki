# WBOL (Webbase Ontology Language)

WBOL is the XML language that describes a Webbase's structure, navigation,
content, and data bindings. Webspinner loads it into an element tree.

## Elements

- `webbase` is the root of a portal; `webbaselet` defines a reusable module.
- `area` organizes pages and other areas.
- `page` groups contents.
- `content` defines a presentation, its section, and optionally a connector query.
  The `shortcut` content type refers to another element.

Elements have a `uuid` and a localized `name`; a name's `text` can specify `xml:lang`, and elements with path segments (`area`, `webbaselet`, `page`, and `content`) also specify a URL `slug` (`webbase` has no `slug`). Untagged text uses its root's default language. A `children` element contains nested elements.
Every element can also include localized `metadata`: one JSON object per
language, in a `text` element, describing the element for humans and agents,
for example its purpose, technical notes or ownership. Webspinner manages the
`created`, `author` and `modified` keys: creating an element through the WBOL
API stamps all three, and every later change updates `modified` in each
metadata language and in the containing webbase or webbaselet's default
language.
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
and content type. Reads resolve for the session language; edits default to the
element root's authoring language unless `?locale=` is supplied.
Errors are also logged on the server.

## Languages and cultural variants

The first entry in each root's optional `langs` attribute is its default
authoring language; if omitted or empty, it defaults to `en`. The webbase's
list supplies Studio and the `Languages` content with language choices. A
webbaselet has its own default, independent of the containing webbase. Text
can use BCP 47 `xml:lang` tags for other language or cultural variants.
Before changing a root's default, explicitly tag any untagged source text and
reload it; this prevents a default change from silently reinterpreting
existing content.

The session's `@@stwlanguage` holds the login's preferred language tag,
including any region. A new session takes the first valid preference from
`Accept-Language`, or the webbase default; a user's explicit BCP 47 language
choice is retained.
The WebSocket client can also supply its language preferences. A region
describes the requested cultural variant, not the visitor's physical location.

Elements are authored in the root's default language, with optional BCP 47
`xml:lang` variants. For example, with an English default and a request for
`ja-JP`, Webspinner first selects an authored `ja-JP` override, then the English cultural source
`en-JP`, then a language-only `ja` override, then `en`. If none exists, it uses
the first nonempty available source. A webbaselet's own default is used for
its elements rather than the containing webbase's default. A matching
authored language/locale needs no translation. Otherwise the selected source
is the input for translation to the login's preferred locale; the translation
hook currently returns it unchanged because no cultural translator is
configured. Missing non-default layouts inherit the default layout; an
explicitly empty default layout retains the content type's built-in default
behavior.

**Translation is not yet implemented.** The translation call currently returns
the selected source unchanged, so a `ja-US` visitor may see Italian text.
It does not contact a service or translate WBLL, HTML, scripts, metadata, or
data. A future translator must preserve WBLL syntax, code, identifiers and
placeholders, distinguish human-readable text from other values, and report
failures while showing the source. It must not be treated as operational until
those requirements are met.

Studio's configured `langs` supply its locale choices. WBOL API callers may
also target any valid BCP 47 locale with `?locale=`, and can request
`fallback=false` to inspect exact name, slug, metadata and layout values.
Studio displays unambiguous element UUIDs in WBLL destination symbols as
localized slug paths while editing and converts unambiguous local paths back
to UUIDs on save. Dynamic, external, unresolved, and ambiguous references
are not necessarily converted; unresolved and ambiguous paths produce
warnings. This does not preserve external bookmarks when a slug changes; no
redirect history is created. Missing page navigations redirect to the
homepage; missing static assets continue to return 404.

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

### Agreed direction for cultural translation

The goal is to author an element once in its root's default language and
provide explicit locale variants only when needed. A cultural translator
should consider the selected source's language and regional context, the
login's preferred locale, and the purpose of the text.

Automatic translations are planned as on-demand, in-memory runtime results,
not authored WBOL. They must not be saved or exported as authored variants,
change modification metadata, or trigger language review. A restart discards
them; they are generated again when needed. Cached results must reflect the
source and locale context and be invalidated when the source changes.

The translator must work on human-readable parts, not entire WBLL arguments:

- Translate element names, eligible text content, display labels and, subject
  to the slug rules below, slugs.
- For WBLL, identify text-valued `\s` settings such as `caption`, `header`,
  `footer`, and `nodata`; text in `t`, `l`, `L`, and `v`; and the
  human-readable label or unit portions of `x`, `y`, and `z`, according to
  their actual usage. Numeric values and formats are not prose.
- Include human-readable choice labels and group labels, user-facing
  attributes such as `title`, `aria-label`, `placeholder`, and `alt`, and
  built-in button labels. Preserve choice values and behavior. Cases where a
  value also serves as its label need explicit handling.
- Translate prose within text content while preserving any HTML structure.
  Script messages need an explicit message mechanism rather than translation
  of raw JavaScript. Protect WBLL syntax, code, identifiers, placeholders,
  URLs, and other non-display values. Connector data and structured resources
  such as JSON require a separate policy.

Slugs are normalized to NFC and lowercase, retaining Unicode letters, numbers,
combining marks, `_`, `-`, and `.`. The path segments `.` and `..` are
invalid. Requests decode each URL segment once. Among siblings with the same
normalized slug, the first in tree order keeps it; later siblings receive the
first available `_N` suffix, starting at `_1`. All sibling base slugs are
reserved first, including authored suffixes. Route suffixes are calculated
per locale and are not saved as authored slugs.

Future translated slugs will likewise be human-facing and transient. External
bookmarks or indexed URLs can become unreachable after regeneration or a
structural edit, and no redirect history is promised. UUID-based internal
references avoid depending on a generated slug's stability.

Slugs are SEO-oriented labels, not resolution keys. Layouts reference elements
by UUID; Studio shows slugs only while a human edits and saves them back as
UUIDs. Resolution data travels in the query string. An unresolved page slug
routes to the portal homepage; an unresolved content slug behaves like an RBV
miss and may answer 200 or 3xx rather than 404. A translated slug that changes
between runs therefore only changes a label. A translated slug is the translated
name run through the normal slug normalization and `_N` collision pass, in
sibling tree order, after localization. No special slug-stability mechanism is
needed.

### Translator design (agreed)

**Scope.** The translator translates text authored in WBOL only: names, slugs,
metadata, layouts and option labels. It never receives text acquired through
connectors, nor database rows or any other live data. Queries return
language-neutral data (see the rules for commands); a portal that needs
localized data resolves it in the data source, for example per-language columns
selected with `@@stwlanguage`. Placeholders (`@@...`) are protected inside the
template and expand only after translation, so live values never reach the
translator.

**Not the Assistant.** The translator is a separate component from the
Assistant. The Assistant serves Studio at design time and returns
review-before-save proposals without access to live data. The translator acts
in the live portal at runtime on behalf of visitors' sessions, and its results
are transient. They use separate processes and credentials. The translator may
share provider code (Gemini, Ollama) but not the Assistant's endpoints or
prompts.

**Translation versus localization.** The translator converts meaning between
languages. Locale formats (dates, numbers, currency, addresses) are rendered by
`Intl` at render time, which is deterministic, and are not the translator's job.
The translator may still adapt wording to the selected cultural source.

**The translator decides which languages a session can have.** At login the
session requests a language (`Accept-Language` or explicit choice):

1. An authored variant for that locale needs no translator.
2. Otherwise the translator is asked whether it supports the locale. This check
   is deterministic, a configured list of supported locales, and is done once
   per session.
3. If the translator cannot comply, the session falls back to `en`, then to the
   existing source-selection chain, so authored content is never skipped.
4. The language is fixed at login. If the translator fails later, for example
   when it is unavailable, over budget or timed out, each element degrades to its
   source text and the failure is reported; the session does not switch language.
5. The session records both the requested and the effective language so Studio,
   logs and `<html lang>` can show what was served.

**Contract.** A translator exposes `supports(locale)` and a batch
`translate(units, source, target, guidance)` that returns the same number of
units in the same order. The caller, not the model, extracts the units: for WBLL
it parses the layout and sends only human-readable text nodes, so syntax,
placeholders and identifiers are never exposed to the translator. Results are
checked (unit count, placeholders preserved) and fall back to the source text
when the check fails. Results are cached in memory by source hash, target
locale, guidance hash and engine identifier, never persisted, and invalidated
when any of these change.

**Guidance from WBOL.** A context-enabled (LLM) translator can receive
authored guidance in a dedicated `translation` key of the element's metadata,
separate from other metadata such as `privacy`. Portal-level guidance cascades
to pages and contents and can be overridden per element. It can describe the
audience, tone and register, a glossary of fixed terms, brand names that must
not be translated, and per-text hints such as role and length limit.

**Privacy, cost and abuse.** Elements whose `metadata.privacy` exceeds the
configured threshold are not sent to a cloud engine and are served in the source
language. Because only authored text is translated, the set of units is finite
and known from the webbase, which allows pre-warming and bounds the cache. The
supported-locale list and a per-portal budget limit cost; when the budget is
exhausted, the source text is served.

**Engine.** The engine is configurable. An LLM (Gemini or local Ollama) uses
context and guidance; classic machine translation is faster and more
deterministic. The contract is the same for both.

**Status:** Source-language selection, explicit locale overrides, Unicode slug
normalization, sibling collision resolution, and Studio UUID/path conversion
are implemented. Automatic translation and its in-memory cache are not
implemented; the translation hook returns the source unchanged. The design
above is agreed; the choice of default engine and the metadata guidance schema
remain to be specified.

### Implementation stages

1. **Done:** Unicode slug normalization, sibling collision handling, routing,
   schema validation, and Studio's UUID/path round-trip.
2. Fix language negotiation: delegate the supported-locale decision to the
   translator, fall back to `en`, record requested and effective language,
   and make `negotiateLanguage` use its input.
3. Introduce the translator contract (`supports`, batch `translate`), an
   in-memory cache with source, guidance and engine in its key, an async
   prefetch path, timeouts and explicit failure reporting.
4. Integrate syntax-aware extraction of translatable units from WBLL and text
   contents, protect placeholders, and validate results.
5. Add the first engine adapter, then the `metadata.translation` guidance,
   privacy gating, budget and pre-warming.
6. Verify locale selection, fallback, multilingual URLs, collision handling,
   restarts, failures and editor round-trips.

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
