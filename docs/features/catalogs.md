# Catalogs

NeorunBase organizes all tables under named **catalogs**. The built-in catalog is the cluster's native distributed store; additional catalogs connect to external Apache Iceberg catalogs, so one SQL surface reaches both NeorunBase-native tables and lakehouse tables managed elsewhere.

## The Built-in `lakebase` Catalog

`lakebase` is NeorunBase's own distributed store. It is **always present** and **cannot be created or dropped**. Native tables are addressed with a two-part name:

```sql
SELECT * FROM analytics.orders;          -- schema.table
SELECT * FROM lakebase.analytics.orders; -- catalog.schema.table (equivalent)
```

When a table reference omits the catalog, NeorunBase resolves it against `lakebase`. The two forms above are equivalent.

## External Iceberg Catalogs

In addition to `lakebase` you can register any number of external Iceberg catalogs by name (for example `iceberg-east`, `iceberg-west`). A catalog is a connection to a REST/Polaris Iceberg catalog plus its own S3 backend. Tables in a registered catalog use a three-part name:

```sql
SELECT * FROM "iceberg-east".sales.events;  -- <catalog>.<namespace>.<table>
```

!!! note "Connectors today"
    Only the **Iceberg** connector exists today (`'type'='rest'`, talking to a REST/Polaris catalog). The catalog layer is built so more connector types can be added later without changing how catalogs are addressed in SQL.

## Managing Catalogs with SQL

Catalog DDL is **leader-forwarded**: it runs on the leader coordinator, is persisted in the cluster metadata store, and is replicated to every coordinator (leader + followers), so every node resolves the same set of catalogs.

### `CREATE CATALOG`

```sql
CREATE CATALOG IF NOT EXISTS "iceberg-east" WITH (
  'type'              = 'rest',
  'uri'               = 'http://polaris:8181/api/catalog',
  'warehouse'         = 'my_catalog',
  'security'          = 'OAUTH2',
  'client-id'         = '...',
  'client-secret'     = '...',
  'extra-properties'  = 'prefix=my_catalog,header.Polaris-Realm=POLARIS,scope=PRINCIPAL_ROLE:ALL',
  's3.endpoint'       = 'http://minio:9000',
  's3.access-key'     = '...',
  's3.secret-key'     = '...',
  's3.region'         = 'us-east-1',
  's3.path-style-access' = 'true',
  'default-namespace' = 'lakebase'
);
```

Option keys may be **bare or quoted** (Trino-style), and values may use single or double quotes. The parser is **comma-safe**, so values such as `extra-properties` can themselves contain commas.

| Option | Description |
|--------|-------------|
| `type` | Connector type. Currently `rest` (REST/Polaris Iceberg catalog). |
| `uri` | Iceberg REST catalog base URI (the `/api/catalog` path). |
| `warehouse` | Iceberg warehouse / catalog name. |
| `security` | `OAUTH2` for the client-credentials flow. |
| `client-id` / `client-secret` | OAuth2 client credentials. |
| `extra-properties` | Free-form extra REST-catalog properties (comma-separated `key=value`), e.g. `prefix`, `header.Polaris-Realm`, `scope`. |
| `s3.endpoint` | S3 (or S3-compatible) endpoint for the catalog's data files. |
| `s3.access-key` / `s3.secret-key` | Fixed S3 credentials, used with `s3.credentials=static`. |
| `s3.credentials` | `static` or `vended`. Empty = the server default (`neorunbase.iceberg.s3.credentials`). See [below](#s3-credentials-static-or-vended). |
| `s3.region` | S3 region string. |
| `s3.path-style-access` | `true` for MinIO/ShannonStore and most S3-compatible gateways. |
| `default-namespace` | Namespace used when one is not given. |
| `index.patterns` | Comma-separated `namespace.tableGlob` patterns (`*`/`?` wildcards) selecting which tables get an automatic primary-key serving index. **Blank = opt-in OFF** (nothing auto-indexed) — safe for catalogs with thousands of tables. See [Iceberg Serving](iceberg-serving.md). |
| `wap.branch` | Default Write-Audit-Publish branch for this catalog's Iceberg writes. See [Iceberg WAP](iceberg-wap.md). |
| `oauth2.token-refresh-enabled` | Whether this catalog's session renews its OAuth2 token (default `true`). |
| `oauth2.token-exchange-enabled` | Whether renewal uses an RFC 8693 token exchange (default `true`) or falls back to `client_credentials`. |

### S3 credentials: static or vended

A catalog reaches its data files in one of two ways:

- **`static`** - the fixed `s3.access-key` / `s3.secret-key`. If they are empty, the statement fails with the reason.
- **`vended`** - short-lived credentials the REST catalog (Polaris) returns for each table. They are scoped to that table and renewed before they expire.

The catalog's `s3.credentials` option is its default; a session can choose for itself, and one statement always uses exactly one mode - NeorunBase never falls back from one to the other:

```sql
SET neorunbase.iceberg.s3.credentials = 'vended';   -- or 'static'
SHOW neorunbase.iceberg.s3.credentials;
RESET neorunbase.iceberg.s3.credentials;            -- back to the catalog's default
```

With `vended`, the catalog is asked **as the user who submitted the statement**: NeorunBase passes the Ontul token the user logged in with over pg-wire, so the catalog's own authorization decides what that user may read or write. A read-only user gets read-only credentials.

- A session that logged in with a password or an access key has no such token. Its `vended` statements fail and say so; they are not run as the catalog's principal or with the fixed keys.
- CDC sync, index builds and the admin console are not a user's statement. They ask as the service user in `neorunbase.iceberg.s3.vended.service.credential` (set as the coordinator environment variable `NEORUNBASE_ICEBERG_S3_VENDED_SERVICE_CREDENTIAL`). If it is not set they ask as the catalog's own principal, and the Catalogs and Iceberg pages of the admin console show *"Service credential not set - sync/index vended credentials are requested as the catalog's Polaris principal."*
- A write that the catalog or the object store refuses fails with their reason, for example `Forbidden: user 'bob' is not allowed to data:Select ...` or `Access Denied (Service: S3, Status Code: 403)`.

### `ALTER CATALOG`

```sql
ALTER CATALOG "iceberg-east" SET (
  's3.endpoint' = 'http://minio-new:9000'
);
```

`ALTER CATALOG … SET` **patches only the named options** and leaves the rest of the definition intact. You can change one field without re-supplying secrets such as `client-secret` or `s3.secret-key`.

### `DROP CATALOG`

```sql
DROP CATALOG IF EXISTS "iceberg-east";
```

A `DROP CATALOG` **removes only NeorunBase's registration** of the catalog. The remote catalog is not inspected or changed: its namespaces and tables stay, including other engines' tables in a shared catalog. Creating the catalog again restores access. The built-in `lakebase` catalog **cannot be dropped**.

### Inspecting Catalogs

```sql
SHOW CATALOGS;                              -- lakebase + every registered catalog
SHOW SCHEMAS FROM "iceberg-east";
SHOW TABLES  FROM "iceberg-east".sales;
SHOW CREATE TABLE "iceberg-east".sales.events;
```

## Startup Default Catalog

The startup properties `neorunbase.iceberg.*` **seed a DEFAULT catalog at boot**. The startup selector `neorunbase.iceberg.catalog.type` accepts only **`none`** (the default — Iceberg integration disabled) or **`polaris`** (bootstrap the Apache Polaris REST catalog using the `neorunbase.iceberg.polaris.*` + `neorunbase.iceberg.s3.*` fields). No other value — including a generic `rest` — is wired up at startup; the legacy `neorunbase.iceberg.catalog.rest.*` fields are ignored under the Polaris path. Additional catalogs are then created at runtime via `CREATE CATALOG` (whose `'type'='rest'` option registers the same Polaris-backed REST connection) or the Admin UI. See [Configuration](../configuration/configuration.md#iceberg-catalog-integration) for the property reference.

## Admin REST API

Catalog management is also available through the admin REST API. All endpoints are JWT-authenticated, require an administrator, and are **leader-forwarded** (non-leaders proxy the call to the leader). Secrets are **masked** in responses: `s3SecretKey` and `clientSecret` are returned as `********` when set (never partially), access key and client id are partially masked.

| Method & Path | Description |
|---------------|-------------|
| `GET /admin/api/catalogs` | List catalogs (`lakebase` + registered; secrets masked). |
| `GET /admin/api/catalogs/<name>` | Fetch one catalog (secrets masked). |
| `POST /admin/api/catalogs` | Create a catalog. |
| `PUT /admin/api/catalogs/<name>` | Alter (patch) a catalog's options. |
| `DELETE /admin/api/catalogs/<name>` | Drop a catalog: removes only the registration; the remote catalog is unchanged. |

Create a catalog:

```json
POST /admin/api/catalogs
{
  "name": "iceberg-east",
  "options": {
    "type": "rest",
    "uri": "http://polaris:8181/api/catalog",
    "warehouse": "my_catalog",
    "security": "OAUTH2",
    "client-id": "...",
    "client-secret": "...",
    "extra-properties": "prefix=my_catalog,header.Polaris-Realm=POLARIS,scope=PRINCIPAL_ROLE:ALL",
    "s3.endpoint": "http://minio:9000",
    "s3.access-key": "...",
    "s3.secret-key": "...",
    "s3.region": "us-east-1",
    "s3.path-style-access": "true",
    "default-namespace": "lakebase"
  }
}
```

Alter a catalog (patch — unspecified options, including secrets, keep their stored values; an option sent with an empty value, such as `"wap.branch": ""`, clears it):

```json
PUT /admin/api/catalogs/iceberg-east
{
  "options": {
    "s3.endpoint": "http://minio-new:9000"
  }
}
```

## Admin UI

The Admin UI includes a **Catalogs** page in the sidebar. It lists every catalog and lets you create, edit, and drop them through a form. Editing changes only the fields you change — secret fields stay blank with *(unchanged)* and keep the stored value, and clearing the WAP branch switches the catalog back to `main`. As with the SQL and REST paths, a drop removes only the registration (the remote catalog is unchanged), and `lakebase` cannot be removed. See [Admin UI → Catalogs](admin-ui.md#catalogs).

The Iceberg connection configured on the Admin UI's **Iceberg** page is registered automatically as a catalog named after its Polaris catalog name (the same seeding the leader performs at startup for `neorunbase.iceberg.*`), so it appears in `SHOW CATALOGS` as soon as it is saved.

## Authorization

Catalog DDL is gated by IAM. `CREATE CATALOG`, `DROP CATALOG`, and `ALTER CATALOG` are authorized as the actions `pg:CreateCatalog`, `pg:DropCatalog`, and `pg:AlterCatalog` on the resource `db:catalog:<name>`. See the [IAM Policy Reference](iam-policy.md#catalog-level-resources) for examples.
