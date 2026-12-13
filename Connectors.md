# Connectors

Contents can execute connector commands to retrieve or change data. Supported
commands and parameters can use WBPL placeholders.

### Where connectors are defined

- The runtime loads connector definitions from the file specified by
  `CONNECTORS`, or `./.data/connectors.json` by default, at startup.
- Root and LeadDeveloper can manage connector configurations; Node connectors are root-only. Developers can list available IDs and display names through `/wbol/connectors/names`.
- The special `json` connector provides inline JSON data without an entry in `connectors.json`.
- The predefined `node` connector executes JavaScript without an entry in `connectors.json`; deployed execution requires `NODE_LAUNCHER`.
- The built-in `wbol` connector accesses the WBOL API in-process using the current session.

Each connector entry in `connectors.json` follows this shape (fields vary by type):

```
{
	"id": "myApi",             // Unique, immutable ID used by contents
	"name": "myApi",           // Editable display name
	"type": "api",             // One of: api | mysql | postgres | mssql | mongodb | node | imap | smtp
	"language": "text",        // Command language used by Studio; defaults to text
	"host": "https://...",     // Base URL or hostname (by type)
	"port": 443,                // Optional
	"user": "...",             // For databases
	"password": "...",         // For databases
	"database": "...",         // For databases
	"contentType": "application/json", // For APIs
	"etagField": "_etag",             // Optional API write concurrency field
	"oauth": {                 // Optional for APIs
		"type": "client_credentials",
		"tokenUrl": "https://identity.example.com/oauth2/token",
		"clientId": "...",
		"clientAuthMethod": "client_secret_post",
		"clientSecretEnv": "ERP_CLIENT_SECRET",
		"scope": "api://service/.default",
		"csrfTokenUrl": "https://api.example.com/odata/service/"
	}
}
```

For OAuth client credentials, `clientSecretEnv` names an environment variable
containing the client secret; the secret itself must not be stored in
`connectors.json` or WBOL. Use either `scope` or `resource`, not both. Tokens are
cached in memory until shortly before expiry and cleared when connector
configuration is reloaded. `clientAuthMethod` may be `client_secret_post`
(default) or `client_secret_basic`. OAuth is server-to-server only; delegated
user authentication is not currently supported. For APIs requiring CSRF
protection on writes, set `csrfTokenUrl` to an HTTPS endpoint on the same origin;
Webspinner fetches a token and session cookies before each write.
For conditional updates, set API `etagField` to a submitted field containing the
record's ETag; Webspinner sends it as `If-Match` and omits that field from the
JSON request body.

`language` selects the Ace mode used for the content command in Studio. It does
not alter runtime connector dispatch. Supported values are `text`, `html`, `css`,
`javascript`, `json`, `wbll`, and `sql`.

WBOL connector references use `id`, not `name`. When a connector is created without a display name, its name defaults to its ID. The built-in IDs `json`, `node`, `wbol`, and `assistant`, and API route IDs `names` and `reconnect`, are reserved.

SQL Server connectors can set `"windowsAuth": true` to use Windows trusted authentication. The connection uses the Windows account running Webspinner and does not require `user` or `password`. Optionally set `"odbcDriver"` to the installed ODBC driver name; it defaults to `ODBC Driver 18 for SQL Server`. The local Windows-auth path trusts the server certificate. The standard Docker image omits the native addon needed for integrated authentication; SQL Server username/password connections remain available.

### Placeholder expansion (WBPL)

Supported command and parameter values are expanded with WBPL using the
available session and request values. For example, `@param` refers to a query
parameter or cookie. The `json` connector parses its query as literal JSON and
does not expand placeholders in it.
`@@stwlanguage` is the current session language.
`@@stwdefaultlanguage` is always the first configured portal language.

### Return shape

Content queries return a recordset with `fields` (field names), `rows`, and
`affectedRows` (the row count when available). Action results vary by operation.

### Supported connector types

### Built-in assistant connector

The reserved `assistant` connector is in-process, like `wbol`, and is never configured in
`connectors.json`. It requires the `developer` role. As with `wbol`, `parameters` is the
resource and the query body is a JSONata expression. Read resources: `/state`, `/history`
and `/proposal`. Actions: `b('.;stwsubmit;assistant;/chat')` (fields `uuid`, `message`,
`consent=yes`) and `b('.;stwsubmit;assistant;/apply')`.

### Built-in wbol connector

The `parameters` attribute is a resource relative to `/wbol`, beginning with `/`;
the query body is a JSONata expression applied to the response. The `$stwlogin`
JSONata variable contains the current session's login name.

The `/session` resource returns the current session's effective `roles`, including
implied roles. It is available to every session, including guests. For example:

```xml
<query connector="wbol" parameters="/session"><![CDATA[$]]></query>
```

To query an element:

```xml
<query connector="wbol" parameters="/@uuid"><![CDATA[$]]></query>
```

Use `parameters="/"` to query the accessible webbase tree. To select a localized
field, bind the language outside JSONata object or array expressions because WBPL
treats braces and brackets containing placeholders as conditional syntax:

```xml
<query connector="wbol" parameters="/"><![CDATA[
($lang := "@@stwlanguage"; {
  "uuid": uuid,
  "type": type,
  "name": $lookup(name, $lang),
  "slug": $lookup(slug, $lang),
  "children": [children.{
    "uuid": uuid,
    "type": type,
    "name": $lookup(name, $lang),
    "slug": $lookup(slug, $lang)
  }]
})
]]></query>
```

The tree is role-filtered. Developer responses contain locale maps, while SEO-only
responses contain localized strings. The example above targets developer responses.
Elements and Studio search results include an `icon` Font Awesome name derived
from their type or content subtype. It is read-only and omits the `fa-` prefix.
For action buttons and WBLL choice controls, the `wbol` command remains a
resource path; choice controls use the untransformed response.

1) json (Inline JSON)
- connector: `json`
- command: literal JSON (object or array). No external connection.
- params: unused
- usage: quick static/mock data without configuring a connector

2) api (HTTP JSON API)
- connector: ID from `connectors.json` with `type: "api"`
- command: JSONata expression executed against the fetched JSON payload
- params: querystring built from `content.params` after WBPL expansion; appended to `host` as `?params`
- headers: `Accept` is `application/json`; `Content-Type` uses the connector’s `contentType` or defaults to `application/json`. Configured OAuth adds a bearer token to content queries and actions.
- OData v4 `value` feeds and v2 `d.results` feeds follow their continuation links, limited to 100 pages and the configured API origin.
- usage: content queries use GET and can transform the response with JSONata; actions can send write requests. For OData feeds, a command such as `value` selects the returned rows.
- limitations: client-credentials OAuth only; delegated OAuth is not currently supported.

3) mysql, postgres, mssql
- connector: ID from `connectors.json` with the corresponding SQL type
- command: native SQL text after WBPL expansion
- params: unused
- usage: queries and CRUD actions; `affectedRows` reflects DML results

4) mongodb
- connector: ID from `connectors.json` with `type: "mongodb"`
- command: Extended JSON specifying a collection and optional query options, for example `{"collection":"customers","filter":{"status":"active"}}`.
- CRUD actions use the collection, optional filter, and submitted fields. The default key is `_id`.

5) node (External process)
- connector: predefined `node`, or a custom ID from `connectors.json` with `type: "node"`.
- launcher: predefined `node` uses the `NODE_LAUNCHER` environment setting; custom Node connectors use `host`. With `DEPLOYED=true`, this must be the absolute path to an administrator-provisioned launcher. With `DEPLOYED=false`, the launcher is ignored during execution. Only root can create, modify, or delete custom Node connector configurations through the API. The predefined connector cannot be configured through that API.
- command: JavaScript after WBPL expansion; output JSON on stdout for structured rows, or plain text for one row per line.
- WBPL treats braces and brackets containing placeholders as conditional syntax. Bind placeholder values outside JavaScript object and array literals, for example `const name = "@name"; console.log(JSON.stringify({ name }));`.
- launcher contract: takes no arguments, reads the JavaScript from standard input, and runs Node using that input under the restricted OS account. It must preserve the working directory, forward stdout and stderr, and return Node's exit status.
- deployed provisioning: configure OS permissions for the restricted account and launcher separately on each installation, including access to `./public` and any required network resources. Webspinner does not create the account or verify its permissions. A missing launcher is an error.
- security: with `DEPLOYED=true`, scripts run with the launcher's OS permissions and a minimal environment. A launcher must enforce OS isolation; merely running `node` does not. With `DEPLOYED=false`, Node runs directly with Webspinner's OS permissions and full environment, including credentials; use this mode only in a trusted development environment. WBPL values become executable source, so do not insert untrusted values into code.
- failures: a nonzero exit is reported as an error. In deployed mode, the connector also reports a missing launcher or a 30-second timeout; the launcher must manage its own child processes and termination. Development mode has no timeout.

6) imap and smtp
- IMAP content queries list messages or retrieve a message; SMTP actions send plain-text email.
- See [Mail connector setup](https://github.com/spintheweb/webspinner/blob/main/deployment/README.md#mail-connector-setup) for configuration and TLS requirements.

### CRUD considerations

- Reads: json, api, SQL, MongoDB, Node, and IMAP can return rows suitable for layouts.
- Writes (insert/update/delete):
	- SQL and MongoDB: supported through CRUD actions.
	- Node: possible, depends on your script's behavior and OS permissions.
	- API content queries use GET; WBLL action buttons can send write methods to a configured API endpoint.
	- SMTP sends mail with `stwsubmit`.
	- json: read-only.

### WBLL action buttons

The WBLL button syntax is `b('url;action[;connector;command-or-args...]')`. The connector argument is the connector ID. For SQL connectors, insert/update/delete use the command's SELECT source to identify the table and submit the matching form fields; `stwsubmit` executes its command. For an API connector, the command is an endpoint on the configured host and submitted fields are sent as a JSON body for write actions. Node action commands support WBPL placeholders and follow the deployment rules above. Search and filter use GET; write actions use PUT, PATCH, DELETE, or POST as appropriate and redirect to the destination with GET.

## Protocol connectors (proposed)

MQTT and POP3 are not implemented. Potential uses include reading and
publishing MQTT messages and retrieving email through POP3. IMAP and SMTP are
already supported as described above. Configuration, commands and live
updates for the proposed connectors have not been defined.

## Other proposed connectors

The following connector types and operations are proposals, not implemented
features. The command shapes and returned records have not been defined.

- Redis
	- Uses: caching, counters, pub/sub, feature flags and metrics.
	- Actions: get/set/hgetall/incr; pub/sub fetch; scan.
	- Rows: key/value pairs or messages; fields derive from object shape.

- AMQP (RabbitMQ) / NATS
	- Uses: messaging, work queues and streaming.
	- Actions: publish, fetch (consume peek), stats.
	- Rows: message metadata and payload.

- Kafka
	- Why: high-throughput event streaming, auditing, and analytics.
	- Actions: produce, fetch last N, topic offsets.
	- Rows: partition, offset, key, value, ts.

- Filesystem
	- Why: browse/export/import files, list logs, tail.
	- Actions: list, read, write (guarded), stat, tail.
	- Rows: path, size, mtime, type; read returns { path, content }.

- S3-compatible object storage (S3/MinIO/Wasabi)
	- Why: media and document storage; backups; exports.
	- Actions: listObjects, getObject (pre-signed), putObject (from upload), delete.
	- Rows: key, size, etag, lastModified, url.

- GraphQL
	- Why: common API layer; single endpoint/many shapes.
	- Actions: query, mutation (variables via WBPL).
	- Rows: JSON selection mapped to table-like rows via JSONata.

- LDAP / Active Directory
	- Why: enterprise identity, group lookups.
	- Actions: search by filter, read attrs, modify (guarded).
	- Rows: dn, attributes (flattened or nested).

- Elastic / OpenSearch
	- Why: search analytics, logs, observability.
	- Actions: search, aggregations, index stats.
	- Rows: hits mapped to fields; aggs expanded to rows.

- InfluxDB / TimescaleDB (time-series)
	- Why: metrics and IoT telemetry.
	- Actions: query range, downsample, write points.
	- Rows: time, measurement, fields/tags flattened.

- Google Sheets / Excel (via OneDrive/SharePoint)
	- Uses: administrative data and CRUD operations.
	- Actions: read range, append, update cell.
	- Rows: cells to typed columns; headers first row.

- IMAP enhancements
	- Expand the existing list/get support with search and flags.

- WebSocket/Server-Sent Events (SSE)
	- Why: real-time feeds from services that expose sockets.
	- Actions: subscribe, fetch buffer, publish (if applicable).
	- Rows: message data with ts/source.

- SNMP
	- Why: network device monitoring.
	- Actions: get/walk; set (guarded).
	- Rows: oid, value, type, ts.

These proposals could use the recordset interface. Live messaging would require
additional runtime support.
