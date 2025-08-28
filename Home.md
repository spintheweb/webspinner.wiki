# Welcome to the Spin the Web Wiki!

**Spin the Web** is a framework for building data-driven, dynamic web applications. The core philosophy is centered around a powerful server-side engine, the **Webspinner**, which functions like a "server-side webbrowser." It dynamically "spins" pages and content for the client, much like a spider spins a web.

The entire application is defined declaratively in a central **Webbase**. This architecture is built on three fundamental concepts:

1.  **[WBDL (Webbase Description Language)](https://github.com/keyvisions/spintheweb/wiki/WBDL)**: The blueprint of the application. A JSON-based structure that defines all pages, content, APIs, their relationships, and their data sources.

2.  **[WBLL (Webbase Layout Language)](https://github.com/keyvisions/spintheweb/wiki/WBLL)**: The presentation language. A concise, domain-specific language (DSL) used within WBDL to define the HTML structure and interactive components.

3.  **[WBPL (Webbase Placeholder Language)](./WBPL-Webbase-Placeholder-Language)**: The data-binding mechanism. A simple substitution language used within WBLL to inject dynamic data into the final rendered output.

The **[Webspinner Engine](./The-Webspinner-Engine)** is the runtime that brings these concepts together, interpreting client requests and spinning the appropriate response from the Webbase.

## Contents, rendered data units

The Internet boils down to _accessing_ and _presenting_ data. Accessing is the act of querying data from a data source, while presenting is the act of comunicating data to a requester. Spin the Web is based on this basic concept, wrapped up in its central element, the _content_; Spin the Web addresses how contents are organized, protected, fed, rendered, and shared.

What exactly is a content for Spin the Web? A content is an element that consumes data, it is aware of:

* When to consume data 
* What data to consume
* How to render the data
* Where to do the rendering 

A practical example should clarify the question. Immagine data sources like a company ERP, a CRM, an Email system, a PDM, a PLC, a blog, a file system, a webcam, a web service.
