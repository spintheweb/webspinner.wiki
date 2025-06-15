# Spin the Web Wiki

This wiki documents the architecture, concepts, and usage of [keyvisions/spintheweb](https://github.com/keyvisions/spintheweb). It serves as a comprehensive guide for understanding, configuring, and extending the Spin the Web platform.

## Contents, rendered data units

The Internet boils down to _accessing_ and _presenting_ data. Accessing is the act of querying data from a data source, while presenting is the act of comunicating data to a requester. Spin the Web is based on this basic concept, wrapped up in its central element, the _content_; Spin the Web addresses how contents are organized, protected, fed, rendered, and shared.

What exactly is a content for Spin the Web? A content is an element that consumes data, it is aware of:

* When to consume data 
* What data to consume
* How to render the data
* Where to do the rendering 

A practical example should clarify the question. Immagine data sources like a company ERP, a CRM, an Email system, a PDM, a PLC, a blog, a file system, a webcam, a web service.
