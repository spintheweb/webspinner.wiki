# Connectors

Contents connect to a configured connector and execute commands to retrieve or change data. Placeholders and expressions are expanded before execution, so commands can be dynamic and context-aware.

### Where connectors are defined

- The runtime loads connector definitions from `./.data/connectors.json` at startup.
- Root and LeadDeveloper can manage connector configurations; Node connectors are root-only. Developers can list available IDs and display names through `/wbol/connectors/names`.
- The special `json` connector provides inline JSON data without an entry in `connectors.json`.
- The built-in `wbol` connector accesses the WBOL API in-process using the current session.

Each connector entry in `connectors.json` follows this shape (fields vary by type):

```
{
	"id": "myApi",             // Unique, immutable ID used by contents
	"name": "myApi",           // Editable display name
	"type": "api",             // One of: api | mysql | postgres | mssql | mongodb | node | imap | smtp
	"host": "https://...",     // Base URL or hostname (by type)
	"port": 443,                // Optional
	"user": "...",             // For databases
	"password": "...",         // For databases
	"database": "...",         // For databases
	"contentType": "application/json" // For APIs
}
```

WBOL connector references use `id`, not `name`. When a connector is created without a display name, its name defaults to its ID. The built-in IDs `json`, `wbol`, and `assistant`, and API route IDs `names` and `reconnect`, are reserved.

SQL Server connectors can set `"windowsAuth": true` to use Windows trusted authentication. The connection uses the Windows account running Webspinner and does not require `user` or `password`. Optionally set `"odbcDriver"` to the installed ODBC driver name; it defaults to `ODBC Driver 18 for SQL Server`. The local Windows-auth path trusts the server certificate. The standard Docker image omits the native addon needed for integrated authentication; SQL Server username/password connections remain available.

### Placeholder expansion (WBPL)

Before a command or params are sent to the connector, placeholders are expanded with WBPL, using values from the session and current record(s). This lets you inject user/session variables, querystring, cookies, etc. Examples: `@@field`, `@param`, and computed expressions.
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
- headers: `Content-Type` uses the connector’s `contentType` or defaults to `application/json`
- usage: content queries use GET and can transform the response with JSONata; actions can send write requests.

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
- connector: ID from `connectors.json` with `type: "node"`
- host: with `DEPLOYED=true`, the absolute path to an administrator-provisioned launcher. With `DEPLOYED=false`, host is optional and ignored during execution. Only root can create, modify, or delete Node connector configurations through the API.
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

MQTT and POP3 are not currently implemented. The following sketches are ideas for future connectors; IMAP and SMTP are already supported as described above.

### MQTT

Use cases:
- Read retained/latest telemetry for rendering contents
- Publish control messages from forms/buttons
- Live updates via WebSocket to clients when new MQTT messages arrive

Connector configuration (`connectors.json`):
```
{
	"id": "iot",
	"name": "iot",
	"type": "mqtt",
	"host": "mqtt://broker.example.com:1883",
	"user": "${@@mqttuser}",
	"password": "${@@mqttpass}",
	"clientId": "stw-${@session}",
	"qos": 0,
	"retain": true
}
```

Command shapes (WBPL-expanded JSON):
- Publish:
```
{
	"action": "publish",
	"topic": "devices/${@@deviceid}/cmd",
	"payload": { "mode": "eco", "target": ${@@targettemp} },
	"qos": 1,
	"retain": false
}
```
- Fetch retained/latest messages (pull):
```
{
	"action": "fetch",
	"topic": "devices/+/telemetry",
	"limit": 100,
	"retained": true
}
```

Returned rows
- publish: `{ affectedRows: 1, rows: [{ status: "ok" }], fields: ["status"] }`
- fetch: one row per message: `{ topic, payload, qos, retain, ts }`

Notes
- For live UX, subscribe in the server and buffer last N messages per topic; push updates to the browser via the existing WebSocket channel. Contents can render from that buffer immediately and update on push.

### POP3 (or IMAP preferred)

Use cases:
- Read email messages for a dashboard (sender, subject, date, small body preview)

Connector configuration (`connectors.json`):
```
{
	"id": "inbox",
	"name": "inbox",
	"type": "pop3",
	"host": "pop.mail.example.com",
	"port": 995,
	"user": "user@example.com",
	"password": "${@@apppassword}",
	"tls": true
}
```

Command shapes (WBPL-expanded JSON):
- List newest N:
```
{ "action": "list", "limit": 20 }
```
- Get specific message by uid:
```
{ "action": "get", "uid": ${@@uid} }
```

Returned rows
- list: one row per message `{ uid, from, subject, date, size }`
- get: `{ uid, from, to, subject, date, text, html, attachments: [...] }`

Notes
- POP3 is simple but limited (no folders, no server-side search). If you need richer filters and flags, prefer an IMAP connector instead.

Implementation notes (server)
- Add new `type` handlers in `stwComponents/stwConnectors.js`:
	- mqtt: connect once per connector (with reconnect), keep a small in-memory ring buffer per subscribed topic; support publish/fetch.
	- pop3: create a short-lived connection per request or a small pool; implement list/get commands.
- Return `ISTWRecords` for uniform rendering.
- For MQTT live updates, reuse the existing WebSocket to forward new messages to the browser.

## Other high-impact connectors

These options come up frequently in dashboards, integration hubs, and admin tools. Each maps cleanly to the existing command/records contract and can be added incrementally.

- Redis
	- Why: blazing fast cache, counters, pub/sub; great for feature flags and metrics.
	- Actions: get/set/hgetall/incr; pub/sub fetch; scan.
	- Rows: key/value pairs or messages; fields derive from object shape.

- AMQP (RabbitMQ) / NATS
	- Why: robust messaging, work queues, streaming; complements MQTT.
	- Actions: publish, fetch (consume peek), stats.
	- Rows: message metadata and payload.

- Kafka
	- Why: event streaming at scale; auditing and analytics.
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
	- Why: business-friendly admin data; quick CRUD.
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

Priorities to consider
- Tier 1 (most impact vs. effort): Redis, Filesystem, GraphQL
- Tier 2: MQTT, IMAP, S3, Elastic/OpenSearch
- Tier 3: AMQP/NATS, Influx/Timescale, LDAP, Kafka, SNMP

These could map into ISTWRecords with WBPL-expanded commands. For real-time types (MQTT, WebSocket, AMQP/NATS), reuse the existing server WebSocket channel to push updates to the browser and keep a small in-memory buffer for initial render.
