Security addresses _authentication_ and _authorization_; while authentication verifies that an entity is who it claims to be, authorization allows or denies an authenticated entity access to a given service.

Spin the Web can handle authentication natively, as a user/password pair, alternatively as a service; authorization is handled natively and is _role_ based. Spin the Web has a set of predefined roles, more on them later, any number may be added. Roles are assigned to authenticated entities.

## Role Based Authorization: the visibility paradigm
Authorization for Spin the Web means _visibility_, specifically, visibility of contents: a visible content is served to a requester, an invisible content, as far as the requester is concerned, does not exist, thus an empty response is served (200 OK).

A role assumes one of three states: true, false or undefined, in this last case the state is inherited. Roles are assigned to contents, pages, areas, and site, if roles are not assigned they are inherited from the parent elements recursively up to the root parent (site). The _guests_ role is automatically assigned to the portal home page and consequently its contents, all other elements, by definition, do not exist. 

### Roles
Spin the Web predefines a set of undeleatable roles
* guests
* users
* administrators
* developers
* webmasters
* translators

It is usefull to define roles starting from an organigram. 
