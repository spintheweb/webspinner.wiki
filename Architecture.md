# Webbase Structure

Spin the Web defines four basic elements: _content_, _page_, _area_ and _portal_.
They share element metadata such as an identifier, localized name, and visibility.

## Content
A content defines its data source and how and where it is rendered.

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

In deployed installations, project-managed Studio and Common webbaselets are
protected from editing because updates overwrite them. See the
[deployment documentation](https://github.com/spintheweb/webspinner/blob/main/deployment/README.md#developer-wbol-api).