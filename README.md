# FreeRADIUS Provisioning API

Flask API for MariaDB tables used by FreeRADIUS. Current `APP_VERSION`:
`0.1.1`. This reference describes the behavior implemented in [app.py](app.py),
including current limitations. Examples use illustrative database contents and
timings.

## Configuration and Startup

Install dependencies and configure a database connection:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
export DB_URL='mysql+pymysql://USER:PASSWORD@HOST/radius'
export JWT_SECRET_KEY='replace-with-a-long-random-secret'
.venv/bin/python -c 'from app import init_sqlite_db; init_sqlite_db()'
.venv/bin/python app.py
```

`init_sqlite_db()` must be called before registration/login; direct startup does
not call it. Credentials are stored in `user_credentials.db` beside `app.py`.
Logging uses `/dev/log`. Direct startup enables Flask debug mode and is intended
for development.

When `CLUSTER_CONFIG` is set, [cluster_config.py](cluster_config.py) loads the
nodes and `PROVISIONING_NODE` selects the provisioning connection; `DB_URL` is
ignored. See the deployment sections below for container configuration.

Set a base URL for the examples; use port 8000 for the supplied container entry point:

```bash
BASE_URL='http://127.0.0.1:5000'
```

## Response and Failure Conventions

JSON successes include `"success": true`. CSV export returns a file instead.
Use `curl -i` to see HTTP status and headers. Error bodies normally have:

```json
{"success": false, "error": "Table radche is not allowed", "error_type": "Validation Error"}
```

| Status | Error type | Meaning and returned data |
|---|---|---|
| 400 | Validation Error | Invalid table/input; `error` describes the reason. |
| 401 | Authentication Error | Login failed: `Bad username or password`. |
| 404 | Validation Error | A table existence check failed (see route details). |
| 404 / 405 | HTTP Error | Unknown URL / unsupported method; `error` contains the HTTP description. |
| 500 | Database Error | Unhandled SQLAlchemy failure: `Database error occurred`. |
| 500 | Unexpected Error | Other failure: `An unexpected error occurred`; details are logged. |

Any route using the database can fail with 500. There is no separate duplicate-row
409 response: SQLAlchemy constraint failures normally return the generic database
500. Reflection errors in delete operations are instead wrapped as 400 with
`Error reflecting table <name>: <exception>`.

## Allowed Tables and Shared Inputs

Table names are case-sensitive and restricted to `radcheck`, `radreply`,
`radusergroup`, `radgroupcheck`, `radgroupreply`, `prohibited`, and `whiteboned`.
Every documented table route rejects other names with 400 before querying MariaDB.

JSON requests should contain a nonempty object and use
`Content-Type: application/json`. Missing, malformed, empty, or null JSON is
reported as 400 `No JSON body provided`. Other JSON types and invalid field types
are not fully validated and can produce the generic unexpected-error 500.

CSV requests use multipart field `file` and UTF-8 data. Shared upload failures
are 400 `No file part`, `No selected file`, or `File must be a CSV`.
The filename must end in lowercase `.csv`. Form field `has_headers` defaults to
`true`; only a case-insensitive value of `true` enables headers. Without headers,
values map to database column order, including ID columns.

## Authentication and Information Routes

### POST /register

Creates a local API user (not a FreeRADIUS subscriber), hashing the password.

```bash
curl -i "$BASE_URL/register" -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"replace-with-a-strong-password"}'
```

HTTP 201:

```json
{"success": true, "message": "User created successfully"}
```

HTTP 400: `Missing username, password` or `Username already exists`, with
`error_type: "Validation Error"`. Missing SQLite tables, SQLite errors, and a
concurrent duplicate registration can return the generic unexpected-error 500.

### POST /login

```bash
curl -i "$BASE_URL/login" -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"replace-with-a-strong-password"}'
```

HTTP 200 (token abbreviated):

```json
{"success": true, "access_token": "eyJ..."}
```

HTTP 400: `Missing username, password`. HTTP 401:

```json
{"success": false, "error": "Bad username or password", "error_type": "Authentication Error"}
```

SQLite failures return the generic unexpected-error 500.

### GET /hello and GET /version

```bash
curl -i "$BASE_URL/hello"
curl -i "$BASE_URL/version"
```

HTTP 200 respectively:

```json
{"success": true, "message": "Hello,Dude!", "version": "0.1.1"}
```

```json
{"success": true, "version": "0.1.1"}
```

### GET / and GET /token/check

**Current default:** both return the generic unexpected-error 500 because they
call JWT helpers while their `@jwt_required()` decorators are commented out.
Sending a Bearer token alone does not activate JWT verification.

After enabling those decorators and supplying a valid token:

```bash
curl -i "$BASE_URL/" -H "Authorization: Bearer $TOKEN"
curl -i "$BASE_URL/token/check" -H "Authorization: Bearer $TOKEN"
```

HTTP 200 for `/`:

```json
{"success": true, "logged_in_as": "admin", "version": "0.1.1"}
```

HTTP 200 for `/token/check`:

```json
{"success": true, "expires_at": "2026-12-03T12:00:00+00:00", "seconds_remaining": 3599.8, "is_expired": false}
```

Expiration is an ISO timestamp; remaining time is numeric. With protection enabled,
expired tokens are rejected before this handler, rather than returning
`is_expired: true`.

### Enabling and Using JWT

JSON Web Token (JWT) protection is available but disabled by default. There is no
environment switch that enables it. Enabling it requires an approved code edit:

1. Set a strong `JWT_SECRET_KEY` before startup.
2. Uncomment `#@jwt_required()` on `/`, `/token/check`, and the
   table operations to protect them. Keep the decorator below `@app.route(...)`
   and above the retry decorator, where present.
3. Restart/redeploy the application, initialize SQLite, register a user, and log in.

Registration and login remain public, as do `/hello` and `/version`. Protecting
table routes allows any valid registered user to use them; no role checks exist.
Restrict public registration separately if arbitrary users must not gain access.

```bash
TOKEN=$(curl -sS "$BASE_URL/login" -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"replace-with-a-strong-password"}' \
  | .venv/bin/python -c 'import json,sys; print(json.load(sys.stdin)["access_token"])')
curl -i "$BASE_URL/select/radcheck?limit=5" -H "Authorization: Bearer $TOKEN"
```

Tokens last one hour; log in again to obtain another. There is no refresh or
logout endpoint. Append the same Authorization header to any protected request.

JWT extension failures use its own `msg` envelope, not `success/error/error_type`:

| Status | Example body |
|---|---|
| 401 | `{"msg": "Missing Authorization Header"}` |
| 401 | `{"msg": "Token has expired"}` |
| 422 | `{"msg": "Not enough segments"}` (malformed token) |

Other token verification failures have reason-specific messages.

## Table Operations

### GET /select/<table_name>

Supports optional `columns` (default `*`), `where`, `order_by`, and `limit`.
These are raw SQL fragments, not structured filters; use only with trusted callers.

```bash
curl -i -G "$BASE_URL/select/radreply" \
  --data-urlencode 'columns=id,username,attribute,op,value' \
  --data-urlencode "where=username='demo'" \
  --data-urlencode 'order_by=id' --data-urlencode 'limit=10'
```

HTTP 200:

```json
{"success": true, "data": [{"id": 1, "username": "demo", "attribute": "Reply-Message", "op": ":=", "value": "ok"}]}
```

No matches returns `{"success": true, "data": []}`. Non-JSON-native values are
stringified. Invalid SQL, nonexistent allowed tables, or unknown columns normally
return the generic database 500; this route does not check table existence first.

### POST /insert/<table_name>

JSON keys identify columns; values are bound SQL parameters.

```bash
curl -i "$BASE_URL/insert/radreply" -H 'Content-Type: application/json' \
  -d '{"username":"demo","attribute":"Reply-Message","op":":=","value":"ok"}'
```

HTTP 201:

```json
{"success": true, "message": "Insert successful", "rows_affected": 1}
```

Invalid columns, constraints, or missing allowed tables normally return the generic
database 500. The response does not include an inserted ID.

### POST /delete/<table_name>

Deletes rows matching **all** JSON column/value filters.

```bash
curl -i "$BASE_URL/delete/radreply" -H 'Content-Type: application/json' \
  -d '{"username":"demo","attribute":"Reply-Message"}'
```

HTTP 200:

```json
{"success": true, "message": "Delete operation successful. Affected rows: 1"}
```

Zero matches still returns 200 with `Affected rows: 0`. The count is embedded in
the message, not returned as a numeric field. Unknown columns return 400
`Column <column> does not exist in table <table>`. Missing tables return 404
`Table <table> does not exist in the database`. Reflection failures return 400.

### POST /truncate/<table_name>

Deletes every row and resets auto-increment. This operation cannot be rolled back.
No request body is required. Run only against a disposable table or after backup:

```bash
curl -i -X POST "$BASE_URL/truncate/radreply"
```

HTTP 200:

```json
{"success": true, "message": "Table radreply truncated successfully"}
```

Missing allowed tables return 404 `Table <table> does not exist`.
SQL/permission failures return the generic database 500.

## CSV Operations

### POST /populate/<table_name>

Imports with `LOAD DATA LOCAL INFILE`; requires server/client support.
Headers select destination columns. CRLF becomes LF and remaining carriage
returns are removed. Example `radreply.csv`:

```csv
username,attribute,op,value
demo,Reply-Message,:=,ok
```

```bash
curl -i "$BASE_URL/populate/radreply" \
  -F 'file=@radreply.csv' -F 'has_headers=true'
```

HTTP 201 (all returned fields shown):

```json
{"success": true, "message": "Data imported successfully using LOAD DATA", "rows_inserted": 1, "elapsed_seconds": 0.02, "rows_per_second": 50.0}
```

The count comes from MariaDB `ROW_COUNT()`; timing/rate vary. Database warnings
are not included. Empty files with headers enabled, invalid UTF-8, and CSV/header
processing failures can return the generic unexpected-error 500 rather than 400.
SQL failures return the generic database 500.

When the exception text contains error 2068 or the recognized LOCAL INFILE rejection
message, HTTP 500 returns `error_type: "Database Error"` and
`error: "LOAD DATA LOCAL INFILE is disabled on the server or client"`.
It also contains `details.suggestion`, a legacy fallback hint; that operation
is outside this reference.

### POST /bulk_delete/<table_name>

Uses each CSV record as a set of equality filters joined with AND. Empty cells
are omitted; rows with no nonempty cells are skipped. Records are processed in
batches of 50, each committed separately. Example `delete.csv`:

```csv
username,attribute
demo,Reply-Message
```

```bash
curl -i "$BASE_URL/bulk_delete/radreply" \
  -F 'file=@delete.csv' -F 'has_headers=true'
```

HTTP 200:

```json
{"success": true, "message": "Bulk delete operation successful", "rows_deleted": 1, "records_processed": 1, "batches": 1}
```

`records_processed` counts usable criteria records; `rows_deleted` counts matching
database rows and may be zero or larger than the record count.
Missing allowed tables return 404 `Table <table> does not exist`. No usable
criteria returns 400 `No valid data found in the CSV file`. Caught CSV parser
errors return 400 `CSV parsing error: <reason>`; decoding errors return 500.

**Current limitation:** unknown columns are silently ignored. If a record contains
only unknown columns, its delete query has no filters and can delete the whole
table. Validate CSV headers against the schema before submitting.
If a later batch fails, earlier batches remain committed; the error response does
not include partial counts. Whole-request retries can also make reported counts
incomplete. Import retries reread an already-consumed upload stream, so recovery
from transient failures is not reliable.

### GET /export/<table_name>

Optional `where`, `order_by`, `limit` SQL fragments behave as in select.

```bash
curl -sS -G "$BASE_URL/export/radreply" --data-urlencode 'limit=100' \
  -D export.headers -o radreply_export.csv
```

HTTP 200, `Content-Type: text/csv`, and
`Content-Disposition: attachment; filename=radreply_export.csv`:

```csv
username,attribute,op,value
demo,Reply-Message,:=,ok
```

Output includes headers, LF endings, quoted/escaped fields where needed, and
empty cells for NULL. Carriage returns are removed. Empty results still include
headers. Export omits columns whose lowercase name is `id` or ends in `id`.
For `prohibited`, it selects available `plmn`/`taclac` columns instead.

Missing tables return 404. HTTP 400 `Validation Error` reports
`No exportable columns found in table <table>` or
`Table 'prohibited' does not have 'plmn' and 'taclac' columns` (the latter occurs
when neither is present). Invalid SQL returns the generic database 500.
Failure bodies are JSON, even when saved to the requested CSV filename; check
the HTTP status/Content-Type in `export.headers`.

## Internal Functions and Checks

| Function / class | Responsibility |
|---|---|
| `get_sqlite_connection`, `init_sqlite_db` | Open/create the local API-user store. |
| `ApiError`, `handle_api_error` | Application errors with status, reason, type, optional details. |
| `handle_sqlalchemy_error` | Attempt rollback, log, return database 500. |
| `handle_http_error`, `handle_unexpected_error` | Format HTTP exceptions and unexpected failures. |
| `success_response` | Add the standard success flag. |
| `validate_table_name`, `get_json_body`, `get_uploaded_csv` | Shared input checks. |
| `create_table_class`, `execute_delete_query` | Reflect tables and perform filtered deletes. |
| `shutdown_session` | Remove the scoped session after each request. |

Select/export have up to three attempts; insert/delete/import/truncate/bulk-delete
use up to five. Only recognized database exceptions are retried; retries do not
make writes or batch processing atomic.

There is no update-in-place route. Use the documented insert/delete operations
as needed; they are separate transactions.

```bash
.venv/bin/python -m py_compile app.py
.venv/bin/python -m unittest discover -s tests -v
```

## Running with Docker

The default Debian-based Python image also runs on Red Hat-like Linux hosts;
package installation happens inside the image, independently of the host OS.
For an alternative base, the Dockerfile detects `apt-get`, `apk`, `dnf`,
`microdnf`, or `yum`. The base must provide Python 3.11+ as `python`, pip, and
repositories containing Nginx. A bare OS image is not sufficient.

```bash
docker compose build --build-arg BASE_IMAGE=python:3.11-alpine app
```

The default remains `python:3.11-slim`. Custom bases require their own build and
runtime validation. A shared Nginx main configuration avoids distribution-specific
default sites and include paths. See [deployment details](docs/nginx-deployment.md)
for host considerations.

Compose reads `BASE_IMAGE` from `.env` for every build. To use the RED OS 8
Python image, set `BASE_IMAGE=registry.red-soft.ru/ubi8/python-311:3.11` in
`.env`, then run `docker compose build app`. Build steps use host networking,
including the `network.host` BuildKit entitlement, so package installation uses
the host's network and DNS path. Compose does not pull the locally
built `freeradius-provisioning:local` service image from a registry; it must be
built locally before `docker compose up -d --no-build`.

The supplied Compose deployment runs four containers on one Linux host using
host networking. Each targets a different MariaDB server for provisioning:

| Compose service | Provisioning host / SQL port | Gunicorn (loopback) | External HTTP |
|---|---|---|---|
| `app` | `fr-1:3306` | 5000 | 8000 |
| `app-fr-2` | `fr-2:3306` | 5001 | 8001 |
| `app-fr-3` | `fr-3:3306` | 5002 | 8002 |
| `app-fr-4` | `fr-4:3306` | 5003 | 8003 |

Edit `cluster.json` for actual SQL ports and database names. These hostnames must
resolve and be reachable from the Docker host; the configuration does not create
DNS records or open firewall rules. Replication uses MariaDB binary logs and is
configured independently of this API. Direct writes only to servers designated
as writable by your replication topology; an API listener does not make a replica
writable or guarantee that changes reach every other server.

Create a local credentials file before building:

```bash
cp .env.example .env
chmod 600 .env
```

Set `DB_USER`, `DB_PASSWORD`, and `JWT_SECRET_KEY` in `.env` (ignored by Git).
Passwords are plain values, not URL-encoded. Single-quote values containing `$`
to avoid Compose interpolation. The account must be usable on each target host
for the provisioning operations used.
For different credentials per node, add `user_env` and `password_env` keys to
that node, naming variables supplied in `.env`.

Build the shared image once and start all four services:

```bash
touch user_credentials.db
docker compose build app
docker compose up -d --no-build --force-recreate
curl http://localhost:8000/version
curl 'http://localhost:8001/select/radgroupcheck?limit=1'
```

`PROVISIONING_NODE` selects the node per service. With `CLUSTER_CONFIG` enabled,
the selected node determines the provisioning connection; `DB_URL` is ignored.
Use `docker compose up -d --no-build app app-fr-2` to run only two entry points;
configure their provisioning targets in `cluster.json`. Remove unused node entries
and Compose services when deploying fewer database servers.

Mounted files:

| Host path | Container path | Purpose |
|---|---|---|
| `./cluster.json` | `/app/cluster.json` | All nodes, SQL ports, and listener ports |
| `./nginx/app.conf` | `/etc/nginx/templates/app.conf.template` | Nginx template rendered on startup |
| `./user_credentials.db` | `/app/user_credentials.db` | Local SQLite auth DB |
| `/dev/log` | `/dev/log` | Host syslog socket |

After pulling Python or startup code changes, repeat the build and recreate
commands above. A restart alone does not update code copied into the image.
After editing `cluster.json` or the Nginx template, run `docker compose restart`
to reload application configuration and render the listener ports. After changing
`.env`, recreate the containers with `docker compose up -d --no-build --force-recreate`.
The Nginx template is not a directly loadable Nginx config; do not mount it over
`/etc/nginx/conf.d/app.conf`. See [deployment details](docs/nginx-deployment.md).

View logs:

```bash
docker compose logs -f
```

Stop the container:

```bash
docker compose down
```

## Export for an Offline Host

The built image contains the application code and dependencies. Compose also
needs the deployment files mounted from the host: `cluster.json`, `nginx/app.conf`,
`.env`, and `user_credentials.db`. Export the image and those files together.
Run these commands in the deployment directory on the source host:

```bash
docker compose stop
umask 077
docker image save -o freeradius-provisioning.tar freeradius-provisioning:local
tar -czf freeradius-deployment.tar.gz \
  freeradius-provisioning.tar \
  docker-compose.yml cluster.json nginx/app.conf \
  .env user_credentials.db
docker compose start
```

Stopping the services keeps the SQLite database consistent during the archive.
The source services can be started again after the archive is complete. Transfer
`freeradius-deployment.tar.gz` to the offline host using an approved secure method;
it contains database credentials and authentication data.

On the destination host, extract the archive into a new deployment directory:

```bash
mkdir -p ~/freeradius-provisioning
cd ~/freeradius-provisioning
tar -xzf /path/to/freeradius-deployment.tar.gz
docker image load -i freeradius-provisioning.tar
docker compose up -d --no-build --pull never
docker compose ps
curl -i http://localhost:8000/hello
```

The destination needs Docker Compose, a compatible CPU architecture, working
resolution and network access to the configured MariaDB hosts, and available
HTTP ports. The Compose file mounts the destination host's `/dev/log`; ensure it
exists and is accessible. `--no-build --pull never` uses the imported local image
without contacting a registry. If the destination should run fewer services,
adjust `docker-compose.yml` and `cluster.json` before starting it. This process
does not transfer running processes or any changes made only inside a container's
writable layer; this application keeps its persistent user database in the
included bind-mounted file.
