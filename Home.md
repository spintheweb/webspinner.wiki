![status: work in progress](https://img.shields.io/badge/status-WIP-yellow)

# Welcome to the Spin the Web Wiki!

**Spin the Web** is a framework for building data-driven, dynamic web applications. The core philosophy is centered around a powerful server-side engine, the **Webspinner**, which functions like a "server-side webbrowser." It dynamically "spins" pages and content for the client, much like a spider spins a web.

The entire application is defined declaratively in a central **Webbase**. This architecture is built on three fundamental languages:

1.  **[WBDL (Webbase Description Language)](https://github.com/spintheweb/webspinner/wiki/WBDL)**: The blueprint of the application. A JSON-based structure that defines all pages, content, APIs, their relationships, and their data sources.

2.  **[WBLL (Webbase Layout Language)](https://github.com/spintheweb/webspinner/wiki/WBLL)**: The presentation language. A concise, domain-specific language (DSL) used within WBDL to define the HTML structure and interactive components.

3.  **[WBPL (Webbase Placeholder Language)](./WBPL-Webbase-Placeholder-Language)**: The data-binding mechanism. A simple substitution language used within WBLL to inject dynamic data into the final rendered output.

The **[Webspinner Engine](./The-Webspinner-Engine)** is the runtime that brings these concepts together, interpreting client requests and spinning the appropriate response from the Webbase.

## Contents: Data-Aware Building Blocks

The Internet fundamentally revolves around _accessing_ and _presenting_ data. Accessing involves querying data from sources, while presenting means communicating that data to requesters. Spin the Web builds on this concept through its central element: **content**. The framework addresses how contents are organized, protected, fed, rendered, and shared.

## What is a Content?

A **content** in Spin the Web is a fundamental data-aware component that encapsulates both data consumption and presentation logic. Each content defines:

* **What data to consume** - Specific data sources and queries required
* **How to render the data** - Presentation format and styling rules  
* **Where to perform rendering** - Target location within the web application
* **Data processing capabilities** - Can transform, manipulate, or process data before rendering, or delegate rendering to other contents

Contents serve as the core building blocks of your application, seamlessly bridging raw data and user-facing presentation.


A practical example should clarify the question. Immagine a data source like a company ERP, you wish to list the clients...
