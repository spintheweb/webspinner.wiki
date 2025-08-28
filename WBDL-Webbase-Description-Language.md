# WBDL: Webbase Description Language

**WBDL** is the declarative blueprint for an entire Spin the Web application. It is a JSON-based format that defines the application's complete structure, content, and behavior in a single, hierarchical model called the **Webbase**.

## Core Concepts

-   **Declarative Structure**: WBDL describes *what* the application is, not *how* to build it step-by-step.
-   **Hierarchical**: The application is defined as a tree of objects (often called "webbaselets"), typically starting with a root `Area` object that contains `Page` and `Content` children.
-   **Component Definition**: Each JSON object is a self-contained definition for a component, holding all its metadata, data-binding information, and a reference to its presentation logic.

## Key Properties

A typical WBDL object can contain the following properties:

-   `_id`: A unique identifier for the object.
-   `type`: The type of the object (e.g., `Area`, `Page`, `Content`).
-   `name`: A human-readable name, often internationalized.
-   `slug`: A URL-friendly identifier.
-   `children`: An array of child objects, defining the hierarchy.
-   `dsn`: The data source name for data retrieval.
-   `query`: A query (e.g., in JSONata) to transform the data from the DSN.
-   `layout`: An object containing the [WBLL](./WBLL) string that defines the component's HTML structure.
-   `section`: A hint for where the component should be rendered on a page (e.g., `stwShowModal`, `stwSidebar`).
-   `visibility`: Rules defining which users can see the content.

For a more detailed breakdown of the schema, see the main [WBDL](./WBDL) page.