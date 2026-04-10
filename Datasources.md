## Datasources

Contents render data by connecting to a datasource (dsn) and executing a command. The command can query data and, depending on the datasource, can also perform edits such as insert, update, and delete. Placeholders and expressions are expanded before execution, so commands can be dynamic and context-aware.

### Where datasources are defined

- Runtime loads connections from `./.data/datasources.json` at startup.
- A default in-memory datasource `stw` is always available and points to the current site webbase.
- You can also use the special dsn `json` for inline JSON data inside a content, without adding anything to `datasources.json`.

Each entry in `datasources.json` follows this shape (fields vary by type):

```
{
	"name": "myApi",           // The dsn used by contents
	"type": "api",             // One of: stw | json | api | mysql | postgres | mongodb | shell
	"host": "https://...",     // Base URL or hostname (by type)
	"port": 443,                // Optional
	"user": "...",             // For databases
	"password": "...",         // For databases
	"database": "...",         // For databases
	"contentType": "application/json" // For APIs
}
```

### Placeholder expansion (WBPL)

Before a command or params are sent to the datasource, placeholders are expanded with WBPL, using values from the session and current record(s). This lets you inject user/session variables, querystring, cookies, etc. Examples: `@@field`, `@param`, and computed expressions.

### Return shape

Every datasource returns a uniform recordset:
- `fields`: array of `{ name: string, type?: string }`
- `rows`: array of plain objects
- `affectedRows`: number (for writes, or row count for reads when available)

### Supported datasource types

1) stw (Site/Webbase)
- dsn: `stw`
- command: JSONata expression evaluated against the site webbase; alternatively, a JSON array of field names to project from the current element JSON.
- params: unused
- notes: If `command` parses as a JSON array, the current element’s localized JSON is used (by default the current path, or `@_id` placeholder when provided) and projected to those fields. If `command` is a JSONata expression, it is evaluated against the full webbase (`STWSite.wbol`).
- usage: read-only

2) json (Inline JSON)
- dsn: `json`
- command: literal JSON (object or array). No external connection.
- params: unused
- usage: quick static/mock data without configuring a dsn

3) api (HTTP JSON API)
- dsn: name from `datasources.json` with `type: "api"`
- command: JSONata expression executed against the fetched JSON payload
- params: querystring built from `content.params` after WBPL expansion; appended to `host` as `?params`
- headers: `Content-Type` uses the datasource’s `contentType` or defaults to `application/json`
- usage: read-only GET in current implementation; transform with JSONata (filtering, mapping, grouping)

4) mysql (MySQL/MariaDB)
- dsn: name from `datasources.json` with `type: "mysql"`
- command: SQL text after WBPL expansion (SELECT/INSERT/UPDATE/DELETE, etc.)
- params: unused
- connection: the runtime maintains the connection and auto-reconnects if it drops
- usage: full read/write via SQL; `affectedRows` reflects DML result

5) shell (External process)
- dsn: name from `datasources.json` with `type: "shell"`
- executable: taken from `host` (preferred), or the `name` field
- command: a shell command string after WBPL expansion
- invocation: 
	- If executable matches `bash|sh|zsh`, runs as: `<exec> -c "<command>"`
	- If executable matches `powershell`, runs as: `powershell -NoProfile -Command "<command>"`
- output parsing: stdout is parsed as JSON when possible; otherwise split into lines as rows. Stderr is surfaced when stdout is empty.
- safety: `sudo` is explicitly blocked
- usage: read/write/side effects depending on your script; take care with security

6) postgres, mongodb (Planned)
- Placeholders exist in the codebase, but connections/queries are not wired up yet. Track future updates for support parity with MySQL.

### Command semantics by type

- stw/json/api use JSON/JSONata oriented commands and return structured rows for rendering.
- mysql uses SQL; anything your database accepts will run once WBPL has substituted placeholders.
- shell delegates to an external runtime; you control the effect. If the output is JSON, it’s mapped to rows and fields automatically.

### Caching

- Per-content caching is supported via the content’s `cache` property:
	- `cache` = seconds to keep the last result
	- `cache` = `-1` caches indefinitely until process restart
	- `cache` omitted or `0` disables caching
- The cache key is derived from the content id and expanded `params`, so different parameterizations cache separately.

### CRUD considerations

- Reads: all supported types can return rows suitable for layouts.
- Writes (insert/update/delete):
	- MySQL: supported via SQL DML; `affectedRows` indicates what changed.
	- Shell: possible, depends on your script’s behavior.
	- API: current implementation fetches via GET only; writing would require extending the handler with method/body options.
	- stw/json: read-only.

Tip: The UI (WBLL) exposes actions such as `insert`, `update`, `delete`, `submit`, etc. Pair those with a suitable datasource (e.g., MySQL) and a command that performs the intended change. WBPL lets you bind form inputs and placeholders into your command safely.

## Protocol datasources (proposed)

Beyond HTTP APIs and SQL, the engine can be extended to support protocol-oriented datasources. Below are designs for MQTT, POP3, and SMTP that integrate cleanly with the existing command() shape and recordset output.

These are not enabled in the current build; they’re sketched to guide implementation and configuration. If you want, I can wire these up next.

### MQTT

Use cases:
- Read retained/latest telemetry for rendering contents
- Publish control messages from forms/buttons
- Live updates via WebSocket to clients when new MQTT messages arrive

Datasource config (datasources.json):
```
{
	"name": "iot",
	"type": "mqtt",
	"host": "mqtt://broker.example.com:1883",
	"user": "${@@mqttUser}",
	"password": "${@@mqttPass}",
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
	"topic": "devices/${@@deviceId}/cmd",
	"payload": { "mode": "eco", "target": ${@@targetTemp} },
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
- publish: `{ affectedRows: 1, rows: [{ status: "ok" }], fields: [{ name: "status" }] }`
- fetch: one row per message: `{ topic, payload, qos, retain, ts }`

Notes
- For live UX, subscribe in the server and buffer last N messages per topic; push updates to the browser via the existing WebSocket channel. Contents can render from that buffer immediately and update on push.

### POP3 (or IMAP preferred)

Use cases:
- Read email messages for a dashboard (sender, subject, date, small body preview)

Datasource config (datasources.json):
```
{
	"name": "inbox",
	"type": "pop3",
	"host": "pop.mail.example.com",
	"port": 995,
	"user": "user@example.com",
	"password": "${@@appPassword}",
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
- POP3 is simple but limited (no folders, no server-side search). If you need richer filters and flags, prefer an IMAP datasource instead.

### SMTP (send mail)

Use cases:
- Send emails from forms/workflows

Datasource config (datasources.json):
```
{
	"name": "mailer",
	"type": "smtp",
	"host": "smtp.mail.example.com",
	"port": 587,
	"user": "smtp-user",
	"password": "${@@smtpPass}",
	"tls": true
}
```

Command shape (WBPL-expanded JSON):
```
{
	"from": "noreply@example.com",
	"to": ["${@@email}"],
	"cc": [],
	"bcc": [],
	"subject": "Welcome, ${@@name}!",
	"text": "Plain text fallback",
	"html": "<h1>Hello ${@@name}</h1>",
	"attachments": [
		{ "filename": "report.pdf", "content": "${@@reportBase64}", "encoding": "base64" }
	]
}
```

Returned rows
- `{ affectedRows: 1, rows: [{ messageId, status: "sent" }], fields: [{ name: "messageId" }, { name: "status" }] }`

Security considerations
- Always prefer app passwords or token-based auth.
- Rate-limit send actions; validate and sanitize user-provided addresses.
- Avoid logging secrets; use WBPL placeholders to inject sensitive values from session or server-side config.

Implementation notes (server)
- Add new `type` handlers in `stwComponents/stwDatasources.ts`:
	- mqtt: connect once per dsn (with reconnect), keep a small in-memory ring buffer per subscribed topic; support publish/fetch.
	- pop3: create a short-lived connection per request or a small pool; implement list/get commands.
	- smtp: create a per-request client; implement send.
- Return `ISTWRecords` for uniform rendering, and honor per-content caching where safe (e.g., cache POP3 list for a few seconds).
- For MQTT live updates, reuse the existing WebSocket to forward new messages to the browser.

## Other high-impact datasources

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

- IMAP (email)
	- Why: richer than POP3; folders, flags, server-side search.
	- Actions: list, search, get, flag.
	- Rows: uid, folder, from, subject, date, flags.

- WebSocket/Server-Sent Events (SSE)
	- Why: real-time feeds from services that expose sockets.
	- Actions: subscribe, fetch buffer, publish (if applicable).
	- Rows: message data with ts/source.

- SNMP
	- Why: network device monitoring.
	- Actions: get/walk; set (guarded).
	- Rows: oid, value, type, ts.

Priorities to consider
- Tier 1 (most impact vs. effort): SMTP, Redis, Filesystem, GraphQL
- Tier 2: MQTT, IMAP, S3, Elastic/OpenSearch
- Tier 3: AMQP/NATS, Influx/Timescale, LDAP, Kafka, SNMP

All map into ISTWRecords with WBPL-expanded commands and respect per-content cache settings. For real-time types (MQTT, WebSocket, AMQP/NATS), reuse the existing server WebSocket channel to push updates to the browser and keep a small in-memory buffer for initial render.

