# Webbase Structure

Spin the Web defines these four basic elements: _content_, _page_, _area_ and _site_. 

These elements inherit from a base element that defines...

## Content
A content defines what data it handles and how and where it is rendered, it 

## Page
A page aggregates contents

## Area
An area is like a folder, it organizes pages 

## Site
The site is the root level area

## Webbase Architecture and Runtime

A web server (or container) running Spin the Web is responsible for managing a single webbase. The webbase is stored initially in a WBDL (Webbase Description Language) file, which is loaded into memory at server startup and converted into a rich JavaScript object graph. Alongside this object graph, an index is built to enable fast lookup of individual elements by their `_id` or `slug` properties.

To optimize performance, during the loading process, WBLL (Webbase Layout Language) layouts are not interpreted at runtime. Instead, they are transformed into JavaScript functions when the server starts or when layouts are updated. This approach eliminates the need to repeatedly parse or interpret WBLL, resulting in faster rendering and lower runtime overhead.

This architecture ensures that even very large webbases can be efficiently managed, searched, and rendered, with minimal latency.

> **Note:**  
> A webbase is intended to change only during development, not in production. Once deployed, its structure and configuration should remain stable to ensure consistency and reliability.