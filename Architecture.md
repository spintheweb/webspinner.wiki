# Webbase Structure

Spin the Web defines four basic elements: _content_, _page_, _area_ and _portal_.
They share element metadata such as an identifier, localized name, and visibility.

Think of a Portal as a book: Areas are chapters, nested Areas are subchapters,
Pages are pages, and Contents are the paragraphs or sections within them. The
analogy describes the hierarchy; a Content can also be a data-driven or
interactive component, not just text.

## Content
A Content is a self-contained, addressable component that provides one piece of
a page's information or functionality. It may display data, collect input,
provide navigation, or support an action; it is not necessarily a paragraph or
block of text.

For data-backed Content, WBOL defines the component type, connector, query or
command, parameters, and localized WBLL layout. Webspinner retrieves the data
and renders it using the appropriate component, such as a table, form, tree, or
calendar. The section, sequence, and optional CSS class determine where and how
it appears on the page. Other Content types, such as static text, client
scripts, or shortcuts, need not use a data query.

## Page
A page aggregates contents.

## Area
An area organizes pages and other areas.

## Portal
The portal is the root of the Webbase.

## Webbase Architecture and Runtime

A web server (or container) running Spin the Web is responsible for managing a single webbase. The webbase is stored initially in a WBOL (Webbase Ontology Language) file, which is loaded into memory at server startup and converted into a JavaScript object graph. Alongside this object graph, an index is built to enable fast lookup of individual elements by their `uuid` or `slug` properties.

WBLL (Webbase Layout Language) layouts are compiled into JavaScript functions when
loaded or updated, then executed when content renders. Text and client-script
contents use their layouts directly rather than compiling them as WBLL.

Studio's JavaScript and stylesheet are contents of its webbaselet. The shared
client loads them for authorized Studio users, waiting for the script before
processing Studio content; the stylesheet is loaded on Studio pages. Clientside
and style contents can also be requested as visibility-protected JavaScript and
CSS resources.

In deployed installations, project-managed Studio and Common webbaselets are
protected from editing because updates overwrite them. See the
[deployment documentation](https://github.com/spintheweb/webspinner/blob/main/deployment/README.md#developer-wbol-api).