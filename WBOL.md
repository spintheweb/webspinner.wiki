# WBOL (Webbase Ontology Language)

WBOL is the XML language that describes a Webbase's structure, navigation,
content, and data bindings. Webspinner loads it into an element tree.

## Elements

- `webbase` is the root of a portal; `webbaselet` defines a reusable module.
- `area` organizes pages and other areas.
- `page` groups contents.
- `content` defines a presentation, its section, and optionally a connector query.
- `shortcut` refers to another element.

Elements have a `uuid` and a localized `name`; each name's `text` specifies
`xml:lang` and a URL `slug`. A `children` element contains nested elements.
Slugs may contain hyphens and periods; Studio preserves them when saving edits.
Visibility can be granted to roles through `visibility` and `role` elements.
Contents specify a `type`, an optional `section`, localized `layout` text, and
optionally a `query` whose `connector` is a connector ID. Depending on the content
type, layouts contain [WBLL](./WBLL), text, or code.

## Example

```xml
<webbaselet xmlns="https://spintheweb.org/schemas/wbol.xsd"
    uuid="aExample" langs="en" version="1.0">
  <name><text xml:lang="en" slug="example">Example</text></name>
  <children>
    <page uuid="pHome" origin="aExample">
      <name><text xml:lang="en" slug="home">Home</text></name>
      <children>
        <content uuid="cWelcome" origin="aExample" type="text" section="main">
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
