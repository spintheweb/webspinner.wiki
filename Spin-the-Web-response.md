Spin the Web response to a client request depends on the type of element the URL resolves to. If the requested element resolves to a page, the response will be a list of contents present in that page, upon receiving the list the client will request each content asynchronously; if the requested element resolves to a content, the response will be the rendered content. Each request is evaluated 

* `http://www.domain.com -> Send the client a list of contents present in the webo home page`
* `http://www.domain.com/.../chapter -> Show chapter main page, if not authorized show webo home page`
* `http://www.domain.com/.../page -> Send the list of contents Show the page, if not authorized show webo home page`
* `http://www.domain.com/.../content -> Show the content, if not authorized show nothing`

# Optimizations

A portal should be hosted by a server
The WBOL should be version controlled I would like to git the webbase
Should we include a method of importing a webbaselet?
The size of a webbase is such thait can be loaded and managed in memory
