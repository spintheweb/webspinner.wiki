# WBDL (Webbase Description Language)

WBDL (Webbase Description Language) is a JSON-based language designed to formally describe the structure, navigation, and contents of a website for the Spin the Web platform. It provides a standardized way to define the main building blocks of a site, areas, pages, and content elements, as well as supporting features like multilingual text, visibility, and hierarchical organization.

## Purpose

The main goal of WBDL is to enable a clear, machine-readable definition of a website’s architecture, making it easier to manage, extend, and automate site generation and maintenance.

## Base Element

All WBDL nodes inherit from a common base element, which defines the following properties:

- **_id**: Unique identifier (UUID) for each node (site, area, page, or content).
- **type**: The type of node, one of `"site"`, `"area"`, `"page"`, or `"content"`.
- **name**: Multilingual name of the node, using a translation object.
- **status**: Optional status code (single uppercase letter).
- **visibility**: Optional object mapping roles or conditions to booleans, controlling visibility.
- **children**: Array of child nodes, allowing for nested site structure.

## Derived Elements

### Area-specific Properties (`type: "area"`)

- **mainpage**: UUID of the main page for the area.
- **icon**: Icon for the area.
- **keywords**: Multilingual keywords.
- **description**: Multilingual description.
- **slug**: Multilingual slug.

### Site-specific Properties (`type: "site"`)

- **lang**: Language code (e.g., "en" or "en-US").
- **url**: Base URL of the site.
- **mainpage**: UUID of the main page.
- **slug**: URL slug for the site.
- **icon**: Icon for the site.
- **keywords**: Multilingual keywords.
- **description**: Multilingual description.

### Page-specific Properties (`type: "page"`)

- **keywords**: Multilingual keywords.
- **description**: Multilingual description.
- **slug**: Multilingual slug.
- **icon**: Icon for the page.
- **template**: Template name for rendering the page.

### Content-specific Properties (`type: "content"`)

- **slug**: Multilingual slug.
- **subtype**: Content subtype, either `"text"` or `"serversidecode"`.
- **section**: Section identifier.
- **sequence**: Ordering number within the section.
- **dsn**: Data source name (optional).
- **query**: Query string (optional).
- **parameters**: Parameters for the query (optional).
- **layout**: Multilingual layout definition.
- **cssCLass**: CSS class for styling.

### Multilingual Support

- **translation**: Used for properties like `name`, `keywords`, `description`, `slug`, and `layout`. It is an object with language codes as keys and strings as values, e.g.:
  ```json
  {
    "en": "Home",
    "it": "Home"
  }
  ```

## Example Structure

```json
{
  "_id": "uuid-for-site",
  "type": "site",
  "lang": "en",
  "url": "https://example.com",
  "mainpage": "uuid-for-homepage",
  "name": { "en": "Example Site" },
  "children": [
    {
      "_id": "uuid-for-area",
      "type": "area",
      "name": { "en": "Main Area" },
      "children": [
        {
          "_id": "uuid-for-page",
          "type": "page",
          "name": { "en": "Home" },
          "template": "default",
          "children": [
            {
              "_id": "uuid-for-content",
              "type": "content",
              "subtype": "text",
              "name": { "en": "Welcome" }
            }
          ]
        }
      ]
    }
  ]
}
```

## Summary

WBDL (in JSON form) provides a comprehensive, extensible framework for describing every aspect of a website’s structure and content, supporting modularity, multilingual capabilities, and flexible site organization. It is the foundation for building and managing sites within the Spin the Web ecosystem.

