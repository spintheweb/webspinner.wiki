# WBOL: Webbase Ontology Language

**WBOL** is the XML-based declarative blueprint for a Spin the Web application. It defines the application's structure,
content, and behavior in a hierarchical model called the **Webbase**.

## Core Concepts

- **Declarative Structure**: WBOL describes _what_ the application is, not _how_ to build it step-by-step.
- **Hierarchical**: A `webbase` root contains areas, pages, and contents. A `webbaselet` describes a reusable module.
- **Component Definition**: XML elements hold component metadata, data bindings, and presentation logic.

## Key Properties

A typical WBOL element can contain the following properties:

- `uuid`: A unique identifier for the object.
- Element names such as `area`, `page`, and `content` identify the kind of element; content's `type` specifies its subtype.
- `name`: A human-readable name, often internationalized.
- `slug`: A URL-friendly identifier.
- `children`: Child elements defining the hierarchy.
- `query`: The command and connector ID for data retrieval.
- `layout`: Localized presentation, using [WBLL](./WBLL), text, or code depending on the content type.
- `section`: Where the content is rendered on a page (e.g., `main`, `modal`).
- `visibility`: Rules defining which users can see the content.

For a more detailed breakdown of the schema, see the main [WBOL](./WBOL) page.
