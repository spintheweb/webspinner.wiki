# WBOL elements

The principal elements in a Webbase hierarchy are:

- `webbase`: the portal root.
- `webbaselet`: an inline or linked reusable module.
- `area`: groups pages, contents and other areas.
- `page`: groups contents and specifies a page template.
- `content`: defines a content type, presentation and optional query. The
  `shortcut` content type refers to another element.

Elements also contain metadata such as localized names and visibility rules.
See [WBOL](./WBOL) and the [schema](https://github.com/spintheweb/schemas/blob/main/wbol.xsd)
for the supported structure and attributes.
