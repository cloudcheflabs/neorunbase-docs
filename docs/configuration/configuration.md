# Configuration

NeorunBase is configured through `conf/neorunbase.properties` in the release archive. Every property has a sensible default; you typically only override cluster identity, ZooKeeper connection, advertised hostnames, ports, and whichever feature toggles (Iceberg, Kafka, encryption, scrubber) your deployment uses.

## Configuration Sources & Precedence

NeorunBase resolves each configuration key from three sources, **in order**:

1. **JVM system property** — e.g. `-Dneorunbase.coordinator.pg.port=5433` on the command line.
2. **Environment variable** — e.g. `NEORUNBASE_COORDINATOR_PG_PORT=5433`. The mapping is **uppercase with dots replaced by underscores**.
3. **Properties file** — `conf/neorunbase.properties`, the on-disk default.

A higher source always wins. This lets the start scripts in `bin/` override individual settings on the command line (the example launcher uses this to start two Data Nodes on different ports from a single config file), and lets containerized or systemd-managed deployments inject ports, hostnames, and key material via environment variables without rewriting the file.

Property values can reference other properties with `${...}` substitution. For example:

```properties
neorunbase.base.data.dir=./data
neorunbase.datanode.data.dir=${neorunbase.base.data.dir}/shards
neorunbase.wal.directory=${neorunbase.base.data.dir}/wal
```

!!! note "Container persistence"
    `neorunbase.base.data.dir` is the root of all on-disk state (shards, WAL, KMS, IAM, metadata, logs, metrics). In containers it **must** be a persistent mount, otherwise all cluster state is lost on restart.

## Master Key

Every NeorunBase server process reads a master key from the environment variable named by `neorunbase.kms.master.key.env` (default `NEORUNBASE_MASTER_KEY`). The master key:

- Must be **at least 32 characters** long.
- Must be **identical across all Coordinators and Data Nodes** in the cluster.
- Is the root of the envelope-encryption hierarchy. PBKDF2 with `neorunbase.kms.pbkdf2.iterations` iterations (default `200000`) derives the master encryption key, which wraps the per-key DEKs used for KMS, internal protocol, metadata, WAL, heap segments, and at-rest shard data.
- Is also the secret used to derive the JWT signing key for the admin HTTP server (SHA-256 of the master key); rotating the master key invalidates outstanding admin tokens.

Losing the master key makes all encrypted on-disk state and KMS-wrapped DEKs unrecoverable. Keep it in a secret manager and rotate per your security policy.

## Common Cluster

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.cluster.id` | `neorunbase-cluster` | Logical name of this cluster. All nodes that form one cluster share the same id; it tags the cluster's ZooKeeper namespace so two clusters can share a ZK ensemble. |
| `neorunbase.zookeeper.server.list` | `localhost:2181` | ZooKeeper ensemble used for leader election, node discovery, and coordination. Comma-separated `host:port` list reachable from every node. |
| `neorunbase.zookeeper.root.path` | `/neorunbase` | Chroot/root znode under which all NeorunBase znodes are created. Must start with `/`. |
| `neorunbase.zookeeper.session.timeout.ms` | `30000` | ZooKeeper session timeout. Too low triggers spurious failovers on GC pauses; too high slows failure detection. |
| `neorunbase.zookeeper.connection.timeout.ms` | `10000` | Maximum time to wait when first establishing a TCP connection to a ZooKeeper server before trying another endpoint. |
| `neorunbase.admin.zookeeper.probe.timeout.ms` | `2000` | Admin UI Topology view: connect + read timeout when a Coordinator asks each ZooKeeper server for its status (`srvr`) and server id (`conf` — not on ZooKeeper's default 4lw whitelist; add it and restart that ZooKeeper server, or the id shows as unknown). Servers are probed in parallel; one that does not answer in time is shown as DOWN. |
| `neorunbase.base.data.dir` | `./data` | Root directory for all on-disk state. Most other path properties derive from this. Must be a persistent mount in containers. |

## Coordinator Node

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.coordinator.host` | `0.0.0.0` | Bind address for the PG-wire server and the coordinator internal NIO server. `0.0.0.0` binds all interfaces. |
| `neorunbase.coordinator.pg.port` | `5432` | TCP port for PostgreSQL wire protocol clients (psql, JDBC). The primary SQL endpoint. |
| `neorunbase.coordinator.advertised.host` | `localhost` | Hostname/IP this coordinator publishes to ZooKeeper. Must be resolvable/reachable by peers and clients even when the bind host is `0.0.0.0`. |
| `neorunbase.coordinator.worker.threads` | `235` | NIO worker pool backing the coordinator internal server and the query scatter pool. Code default is `8` if unset. |
| `neorunbase.coordinator.internal.port` | `7100` | TCP port for coordinator-to-coordinator RPC (metadata/IAM/KMS broadcast, bootstrap fetch). Distinct from the data-node port (7000) and PG-wire port (5432). |

## Data Node

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.datanode.host` | `0.0.0.0` | Bind address for the data node's internal NIO server. `0.0.0.0` binds all interfaces. |
| `neorunbase.datanode.internal.port` | `7000` | TCP port for the internal binary protocol (shard reads/writes, scatter, DDL fan-out). Not client-facing. |
| `neorunbase.datanode.advertised.host` | `localhost` | Hostname/IP this data node publishes to ZooKeeper. Must be reachable by coordinators. |
| `neorunbase.datanode.data.dir` | `${neorunbase.base.data.dir}/shards` | Directory (or comma-separated directories) holding this node's RocksDB shard data. Multiple entries spread shards across physical disks. |
| `neorunbase.datanode.worker.threads` | `256` | NIO worker pool servicing inbound shard read/write/scatter work. Code default is `8` if unset. |

## Default Settings

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.default.num.shards` | `16` | Number of shards a new table is split into when `CREATE TABLE` does not specify one. More shards = more parallelism but more metadata and fan-out. |
| `neorunbase.default.replication.factor` | `2` | Physical copies kept of each shard. `2` = one primary plus one replica; the cluster needs at least this many data nodes to place a shard. |

## Authentication

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.admin.user` | `admin` | Bootstrap superuser, seeded on first start. Used for PG-wire auth and the admin HTTP UI login. |
| `neorunbase.admin.password` | `admin` | Bootstrap superuser password. **Change before any non-local deployment** — it grants full cluster control. |

## Logging & Monitoring

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.log.mode` | `ASYNC_FILE` | `ASYNC_FILE` (async append to rolling files under `log.path`; recommended for production), `RING_BUFFER` (in-memory ring buffer only, surfaced in the admin UI; suits ephemeral containers), or `NOP` (console only). |
| `neorunbase.log.path` | `${neorunbase.base.data.dir}/logs` | Directory where rolling log files are written when `log.mode=ASYNC_FILE`. |
| `neorunbase.log.level` | `INFO` | Root log level for NeorunBase loggers. `TRACE < DEBUG < INFO < WARN < ERROR`. |
| `neorunbase.log.ring.buffer.capacity` | `1000` | Number of most-recent log lines retained in the in-memory ring buffer (used by `RING_BUFFER` and the admin UI log tail). |

## KMS (Key Management Service)

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.kms.enabled` | `true` | Master switch for the built-in KMS, the root of trust for all envelope encryption. Disabling it turns off all encryption features. |
| `neorunbase.kms.rocksdb.path` | `${neorunbase.base.data.dir}/kms` | RocksDB store persisting the KMS key hierarchy (wrapped DEKs) on the leader coordinator. Must be durable and backed up. |
| `neorunbase.kms.master.key.env` | `NEORUNBASE_MASTER_KEY` | Name of the OS environment variable from which the master-key passphrase is read at startup. The same secret must be present on every node. |
| `neorunbase.kms.pbkdf2.iterations` | `200000` | PBKDF2 iteration count for deriving the master key from the passphrase. Must stay consistent so the same passphrase derives the same key. |
| `neorunbase.kms.encrypt.internal.protocol` | `true` | Encrypt the coordinator-to-data-node internal NIO payloads with a KMS key. Only effective when `kms.enabled=true`. |
| `neorunbase.kms.internal.protocol.key.id` | `internal-protocol` | Logical KMS key id used to encrypt internal-protocol messages. |
| `neorunbase.kms.internal.protocol.require.encrypted` | `true` | Refuse internal requests that were not encrypted with the cluster's internal-protocol key. The internal ports have no other authentication. Only effective when `kms.enabled=true` and `kms.encrypt.internal.protocol=true`. Set `false` only while nodes older than 1.1.0 are still in the cluster. See [Encryption](../features/encryption.md#internal-ports-accept-cluster-nodes-only). |

## Admin HTTP Server

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.admin.http.port` | `8080` | TCP port for the admin HTTP server (management REST API + static admin UI). Non-leaders proxy leader-only calls to the leader over this port. |
| `neorunbase.admin.ui.static.path` | `./admin-ui` | Filesystem path to the built React admin-ui assets served as static files. |
| `neorunbase.admin.list.page.default.limit` | `50` | Admin API list endpoints (tables, shard distribution by table, IAM users / groups / policies, STS sessions, KMS keys, Iceberg tables, backup history, backup snapshots): page size when a request asks for a page (`offset` or `q`) without `limit`. A request with none of `offset`, `limit`, `q` still gets the whole list in the pre-1.1.0 shape. |
| `neorunbase.admin.list.page.max.limit` | `500` | Largest page size those endpoints serve; a larger `limit` is brought down to this value. The response's `limit` field carries the value actually used. |
| `neorunbase.admin.worker.threads` | `256` | Thread pool executing admin HTTP requests. Code default is `4` if unset. |
| `neorunbase.admin.jwt.expiry.ms` | `86400000` | Lifetime of an issued admin UI JWT (24h). Tokens are signed with SHA-256 of the master key, so rotating it invalidates outstanding tokens. |
| `neorunbase.admin.http.max.content.length` | `10485760` | Maximum accepted admin HTTP request body size (10 MiB). |
| `neorunbase.admin.shutdown.timeout.seconds` | `5` | Grace period the admin HTTP server waits for in-flight requests on shutdown before forcing termination. |
| `neorunbase.admin.http.proxy.connect.timeout.ms` | `5000` | Connect timeout for HTTP proxy calls between admin servers (e.g. leader-only endpoints forwarded from non-leaders). |
| `neorunbase.admin.http.proxy.read.timeout.ms` | `30000` | Read timeout for the same proxy calls. Increase for large log-tail responses or slow links. |
| `neorunbase.admin.http.proxy.long.read.timeout.ms` | `900000` | Read timeout when a follower forwards a long-running leader operation that answers only when done — **Backup now** and staging a restore. |

## Metrics Collection

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.metrics.collector.interval.ms` | `15000` | Period between metrics-collection sweeps. The leader polls every node this often. |
| `neorunbase.metrics.collector.initial.delay.ms` | `10000` | Delay after startup before the first metrics sweep, giving nodes time to register. |
| `neorunbase.metrics.retention.days` | `7` | Days of historical metric samples to keep before the retention-cleanup task deletes them. |
| `neorunbase.metrics.rocksdb.path` | `${neorunbase.base.data.dir}/metrics` | RocksDB store holding the metrics time series. |
| `neorunbase.metrics.collector.connect.timeout.ms` | `3000` | TCP connect timeout when the collector opens an HTTP connection to scrape a node. |
| `neorunbase.metrics.collector.read.timeout.ms` | `5000` | Read/response timeout for each metrics-scrape HTTP call. |
| `neorunbase.metrics.retention.cleanup.initial.delay.minutes` | `60` | Delay after startup before the first metrics-retention cleanup run. |
| `neorunbase.metrics.retention.cleanup.interval.minutes` | `360` | Period between metrics-retention cleanup runs (every 6h). |

## Metadata Store (Coordinator)

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.metadata.rocksdb.path` | `${neorunbase.base.data.dir}/metadata` | Leader coordinator's encrypted metadata store. Holds the authoritative catalog (schemas + shard placement). Must be durable. |
| `neorunbase.metadata.kms.key.id` | `metadata-encryption` | Logical KMS key id used to envelope-encrypt the metadata store at rest. |

## Data At-Rest Encryption

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.data.encryption.enabled` | `true` | Encrypt RocksDB shard data at rest. Each shard gets its own DEK wrapped by the KMS key below. Requires `kms.enabled=true`. |
| `neorunbase.data.encryption.kms.key.id` | `data-encryption` | Logical KMS key id that wraps the per-shard DEKs for data-at-rest encryption. |

## Protocol Compression

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.protocol.compression.enabled` | `true` | Snappy-compress internal-protocol payloads before sending over the NIO wire. Usually a win for large scatter/result payloads. |
| `neorunbase.protocol.compression.min.bytes` | `256` | Payloads smaller than this are sent uncompressed even when compression is enabled. Only applies when compression is enabled. |

## Iceberg Catalog Integration

NeorunBase can synchronize tables to an Apache Polaris Iceberg REST catalog. See [Iceberg Integration](../features/iceberg-integration.md) for the full feature description.

For the low-latency **serving** path — the automatic primary-key point/range index, its
persistence, the `neorunbase.iceberg.index.patterns` auto-index scope, and the
`neorunbase.iceberg.pk.index.*` / `read.cache.*` / `data.cache.*` / `plan.cache.*` tuning
knobs — see [Iceberg Serving (LakeBase)](../features/iceberg-serving.md).

!!! note "Catalog backend support"
    `neorunbase.iceberg.catalog.type` accepts only **`none`** (disabled) or **`polaris`**. The `neorunbase.iceberg.polaris.*` fields below configure the startup **default catalog**; additional catalogs are created with `CREATE CATALOG` / the admin UI **Catalogs** page (persisted in the metadata store and snapshot-replicated). See [Catalogs](../features/catalogs.md). The generic `neorunbase.iceberg.catalog.rest.*` security/OAuth keys are **legacy and ignored** under the polaris path; the admin UI hides them. Other Iceberg-REST flavors are intentionally not supported.

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.iceberg.catalog.type` | `none` | Catalog backend selector. `none` disables all Iceberg integration; `polaris` enables the Apache Polaris REST-catalog bootstrap. |
| `neorunbase.iceberg.polaris.uri` | (empty) | Polaris REST catalog base URI (the `/api/catalog` path), e.g. `http://shannon-polaris:8181/api/catalog`. Seeds the startup default catalog. |
| `neorunbase.iceberg.polaris.oauth.token.endpoint` | (empty) | Polaris OAuth2 token endpoint for the client-credentials grant (often the catalog URI plus `/v1/oauth/tokens`). Blank lets the client derive it. |
| `neorunbase.iceberg.polaris.catalog.name` | (empty) | Polaris catalog name. Sent as the Iceberg `prefix` / warehouse query param so Polaris resolves the target catalog by name (not a storage path). |
| `neorunbase.iceberg.polaris.client.id` | (empty) | OAuth2 `client_credentials` principal id (the Polaris client id). Credential. |
| `neorunbase.iceberg.polaris.client.secret` | (empty) | OAuth2 `client_credentials` secret for the principal above. Credential. |
| `neorunbase.iceberg.polaris.realm` | `POLARIS` | Value of the `Polaris-Realm` HTTP header sent on every catalog request (selects the Polaris realm/tenant). |
| `neorunbase.iceberg.polaris.scope` | `PRINCIPAL_ROLE:ALL` | OAuth2 scope requested on the token call. For full catalog access Polaris uses the principal-role wildcard. |
| `neorunbase.iceberg.catalog.oauth2.token.refresh.enabled` | `true` | Whether the catalog session renews its OAuth2 token before it expires. Off means the session dies with its first token. |
| `neorunbase.iceberg.catalog.oauth2.token.exchange.enabled` | `true` | Whether renewal uses an RFC 8693 **token exchange**; `false` falls back to `client_credentials`. Polaris accepts either — turn it off only for an identity provider that does not implement exchange. |
| `neorunbase.iceberg.catalog.rest.uri` | (empty) | *(legacy, ignored under polaris)* Generic REST catalog base URI. |
| `neorunbase.iceberg.catalog.rest.security` | `NONE` | *(legacy, ignored under polaris)* REST catalog auth mode: `NONE` or `OAUTH2`. |
| `neorunbase.iceberg.catalog.rest.token-endpoint` | (empty) | *(legacy, ignored under polaris)* OAuth2 token endpoint for client-credentials flow. |
| `neorunbase.iceberg.catalog.rest.client-id` | (empty) | *(legacy, ignored under polaris)* OAuth2 client id. |
| `neorunbase.iceberg.catalog.rest.client-secret` | (empty) | *(legacy, ignored under polaris)* OAuth2 client secret. |
| `neorunbase.iceberg.catalog.rest.token` | (empty) | *(legacy, ignored under polaris)* Static bearer token alternative to OAuth2. |
| `neorunbase.iceberg.catalog.rest.extra.properties` | (empty) | *(legacy, ignored under polaris)* Free-form extra REST-catalog properties (comma-separated `key=val`). |
| `neorunbase.iceberg.catalog.rest.warehouse` | `s3://warehouse` | Iceberg warehouse identifier. For a Polaris catalog this is the catalog name (e.g. `quickstart_catalog`); for an S3-path warehouse it is an `s3://` URI. |
| `neorunbase.iceberg.s3.endpoint` | `http://localhost:9000` | S3 (or S3-compatible) endpoint used by Iceberg FileIO for Parquet/manifests. |
| `neorunbase.iceberg.s3.access.key` | (empty) | Fixed S3 access key id for Iceberg object storage. Empty by default since 1.1.0. With `s3.credentials=static` and an empty key, Iceberg reads and writes fail with the reason; vended credentials are not requested in their place. |
| `neorunbase.iceberg.s3.secret.key` | (empty) | Fixed S3 secret access key. Empty by default since 1.1.0. |
| `neorunbase.iceberg.s3.credentials` | `static` | Which S3 credentials Iceberg access uses: `static` (the fixed keys above) or `vended` (short-lived credentials the REST catalog returns per table). A catalog overrides it with its `s3.credentials` option and a session with `SET neorunbase.iceberg.s3.credentials = 'static' \| 'vended'`. Priority: session > catalog > this key. One statement uses one mode; there is no fallback from one to the other. See [Catalogs](../features/catalogs.md#s3-credentials-static-or-vended). |
| `neorunbase.iceberg.s3.vended.service.credential` | (empty) | Who CDC sync, index builds and the admin console ask the catalog as, with `vended`: an Ontul token or `<access key>:<secret key>` of a service user. Pass it as the coordinator environment variable `NEORUNBASE_ICEBERG_S3_VENDED_SERVICE_CREDENTIAL`, not in the properties file. When empty those requests go out as the catalog's own principal; the startup log and the admin console say so. |
| `neorunbase.iceberg.s3.vended.user.service.max` | `32` | Catalog connections kept for submitting users (one per user token, holding that user's table cache and credentials). The least recently used one is closed beyond this. |
| `neorunbase.iceberg.s3.vended.user.service.idle.seconds` | `900` | A submitting user's catalog connection is closed after this long without a statement. |
| `neorunbase.iceberg.s3.vended.renew.before.expiry.seconds` | `300` | `vended`: renew a table's credentials when less than this many seconds are left. |
| `neorunbase.iceberg.s3.vended.assumed.lifetime.seconds` | `900` | `vended`: lifetime assumed for credentials the catalog returned without an expiry. |
| `neorunbase.iceberg.s3.vended.renew.retry.seconds` | `10` | `vended`: wait this long after a failed or fruitless renewal before asking again. |
| `neorunbase.iceberg.s3.region` | `us-east-1` | AWS region string sent with S3 requests. Any value the gateway accepts works for S3-compatible stores. |
| `neorunbase.iceberg.s3.path.style.access` | `true` | Use path-style S3 addressing. Required for MinIO/ShannonStore and most S3-compatible gateways. |
| `neorunbase.iceberg.s3.sse.type` | `none` | Server-side encryption for Parquet files written by the Iceberg sink: `none`, `s3` (SSE-S3, AES-256), or `kms` (SSE-KMS). |
| `neorunbase.iceberg.s3.sse.key` | (empty) | KMS key id/ARN when `sse.type=kms`. |
| `neorunbase.iceberg.sync.interval.ms` | `60000` | Period between CDC-sync passes that push changed rows into Iceberg tables. `0` disables the periodic loop (manual sync still works). |
| `neorunbase.iceberg.sync.thread.pool.size` | `4` | Threads used to sync multiple tables in parallel during one sync pass. |
| `neorunbase.iceberg.sync.auto.start` | `false` | Whether the periodic CDC-sync loop starts automatically at boot. When `false`, sync must be started explicitly (e.g. from the admin UI). |
| `neorunbase.iceberg.sync.table.filters` | (empty) | Comma-separated table filters (`*` wildcard supported). Empty = sync all dirty tables. |
| `neorunbase.iceberg.sync.changelog.batch.size` | `500` | Batch size for reading changed PKs from the changelog during incremental sync. |
| `neorunbase.iceberg.sync.task.timeout.ms` | `300000` | Per-table sync task timeout. |
| `neorunbase.iceberg.sync.scheduler.shutdown.timeout.ms` | `5000` | How long shutdown waits for the sync scheduler to stop. The scheduler only has to notice it was shut down, so this is short. |
| `neorunbase.iceberg.sync.worker.shutdown.timeout.ms` | `10000` | How long shutdown waits for the sync worker pool to drain. A worker may still be finishing a table's Iceberg commit, so it gets the longer grace period. Raise both where commits are slow enough that a restart regularly abandons one mid-flight. |
| `neorunbase.iceberg.default.namespace` | `lakebase` | Default Iceberg namespace, auto-created on catalog init. |
| `neorunbase.iceberg.parquet.compression.codec` | `snappy` | Parquet codec used by NeorunBase's own Iceberg writers (data + delete files): `snappy`, `gzip`, `zstd`, `lz4`, `none`. |
| `neorunbase.iceberg.cdc.partition.buckets` | `8` | Number of hidden partitions on CDC-synced tables, which are partitioned by `bucket(<primary key>, N)`. More buckets scope each equality delete to a smaller slice of the table; fewer keep one sync commit from fanning out into many small files. `1` is a single partition. |
| `neorunbase.iceberg.parquet.read.prefetch.threshold.bytes` | `67108864` | Iceberg-data Parquet read pre-fetch threshold (64 MiB). Files at or below this size are pulled in a single GET to avoid per-chunk seeks. |
| `neorunbase.iceberg.load.batch.size` | `1000` | Bulk-load batch size used when caching an external Iceberg table into LakeBase. Larger batches amortize per-INSERT overhead at the cost of memory. |

### Iceberg Write-Audit-Publish (WAP)

WAP stages every Iceberg write (CTAS, MERGE INTO, CDC sync) on a non-`main` branch so it can be audited in isolation and then published to `main`. See [Iceberg Integration](../features/iceberg-integration.md).

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.iceberg.wap.branch` | (empty) | Cluster-wide default WAP target branch for all Iceberg writes. Empty or `main` writes straight to `main` (WAP off, the default). A non-`main` value lands every write on that branch. Precedence (most specific first): `-Dneorunbase.iceberg.wap.branch.<namespace>.<table>` → `-Dneorunbase.iceberg.wap.branch.<table>` → `CREATE CATALOG ... WITH ('wap.branch'='<branch>')` → this value. Publish a staged branch via `POST /admin/api/iceberg/wap/publish` or `POST /admin/api/iceberg/wap/cherrypick`. |

### Iceberg Serving (LakeBase) Read Path & PK Index Tuning

NeorunBase serves Iceberg tables as a low-latency LakeBase: a `WHERE` on the table's primary key (`=` / `IN` / `BETWEEN` / `<,<=,>,>=`) is answered by an in-memory, per-snapshot pk → (file, row) index instead of a multi-file scan. These knobs tune that path; all have safe defaults. Override only to trade memory/freshness for QPS. See [Iceberg Serving (LakeBase)](../features/iceberg-serving.md).

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.iceberg.index.patterns` | (empty) | Auto-index table scope for the DEFAULT catalog: CSV of `<namespace>.<tableGlob>` patterns (`*` = any run, `?` = one char), e.g. `sales.*, users.tuser*`. **Blank = opt-in OFF** (nothing auto-indexed). Named catalogs set their own via `CREATE/ALTER CATALOG WITH ('index.patterns'=...)` or the Admin UI. Manually declared `CREATE INDEX` secondary indexes are honored regardless of this setting. |
| `neorunbase.iceberg.pk.index.enabled` | `true` | Enable the PK point/range index (the serving fast path). |
| `neorunbase.iceberg.pk.index.persist` | `true` | Persist the PK index to a local RocksDB under `<base.data.dir>/iceberg-pk-index` so a coordinator restart restores it from disk instead of re-reading every data file from S3. |
| `neorunbase.iceberg.index.rebuild.background` | `true` | How lookups behave while an index (PK or declared secondary) catches up with a **compaction** — a range of only "replace" snapshots, where the rows are unchanged and merely moved to other files. `true`: lookups keep being answered from the previous index (its files stay on storage until the old snapshot is expired) and the new index is swapped in when ready. `false`: lookups wait for the new index. Appends, overwrites and deletes always wait, so a write is never answered from an older index. |
| `neorunbase.iceberg.index.build.threads` | `2` | Threads that run those background index builds, shared by all tables of a coordinator. Each build additionally reads its files in parallel on the scan pool. |
| `neorunbase.iceberg.index.build.warm.cache` | `true` | What an index build reads from each data file. `true`: when the files to read fit in the data cache (`neorunbase.iceberg.data.cache.rows`), read their full rows and leave them there, so the first lookup into a new file is a memory hit; when they do not fit, read only the indexed column. `false`: always read only the indexed column, and let a file's rows be read by the first lookup that lands in it. |
| `neorunbase.iceberg.read.cache.ttl.ms` | `30000` | Serving metadata cache TTL: how long a loaded table snapshot is reused before an async, single-flight refresh. A local write commit evicts it eagerly, so this only bounds freshness for changes made by other engines. Higher = fewer REST/Polaris round trips. |
| `neorunbase.iceberg.scan.threads` | `16` | Parallel scan pool size for delete-bearing (serving/upsert) table reads. Per-file work is S3-latency bound, so this over-subscribes cores. |
| `neorunbase.iceberg.data.cache.rows` | `2000000` | Max total rows cached across all Iceberg data files (the in-memory data-block cache; LRU by total rows). `0` disables. |
| `neorunbase.iceberg.eqdelete.cache.files` | `1024` | Max number of equality-delete files whose keys are cached (LRU). |
| `neorunbase.iceberg.plan.cache.enabled` | `true` | Cache the per-snapshot file plan and do in-memory min/max pruning (no manifest S3 read per query). |
| `neorunbase.plan.cache.size` | `2000` | Coordinator SQL plan cache size (entries) — caches parsed non-aggregation `SELECT` plans (the serving hot path). `0` disables. |

## S3 Backup

Scheduled cluster backup to S3-compatible storage. See [Backup & Restore](../features/backup-restore.md) for the full feature description.

!!! note "Runtime values live in the admin UI"
    Most operators set the runtime backup values (enabled, endpoint, bucket, keys, retention) from the admin UI; those are persisted (encrypted) in the metadata store and override anything in this file. The properties below only control the *internals* of the backup loop.

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.backup.tick.interval.seconds` | `60` | How often the backup ticker wakes up to evaluate interval, leadership, and enabled state. |
| `neorunbase.backup.history.cap` | `200` | Cap on the in-memory recent-history list returned by the admin UI. The S3-side history index is independent and trimmed only by retention days. |
| `neorunbase.backup.rpc.timeout.ms` | `1800000` | Per-node fan-out timeout for `BACKUP_RUN_REQ` / `BACKUP_RESTORE_REQ` (30 min). |

## Kafka Consumer

NeorunBase can ingest JSON messages directly from Kafka into target tables. See [Kafka Integration](../features/kafka-integration.md).

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.kafka.consumer.enabled` | `false` | Master switch for the built-in Kafka ingestion consumers. |
| `neorunbase.kafka.consumer.groups` | (empty) | Comma-separated list of consumer-group names to start. Each expands to a per-group block (below). Empty = no consumers even if enabled. |
| `neorunbase.kafka.consumer.leader.rpc.timeout.ms` | `30000` | RPC timeout for the data-node consumer when it forwards a batch INSERT/DDL to the leader coordinator. Sits above the default selector latency budget because one batch can scatter to many shards. |

For each group `<name>` listed in `neorunbase.kafka.consumer.groups`, configure a per-group block. The defaults shown are what the loader falls back to if a key is omitted:

```properties
neorunbase.kafka.consumer.group.<name>.brokers=localhost:9092
neorunbase.kafka.consumer.group.<name>.topics=topic1,topic2
neorunbase.kafka.consumer.group.<name>.group-id=neorunbase-<name>
neorunbase.kafka.consumer.group.<name>.target-table=my_table
neorunbase.kafka.consumer.group.<name>.id-columns=
neorunbase.kafka.consumer.group.<name>.num-shards=2
neorunbase.kafka.consumer.group.<name>.format=json
neorunbase.kafka.consumer.group.<name>.batch-size=100
neorunbase.kafka.consumer.group.<name>.poll-timeout-ms=1000
neorunbase.kafka.consumer.group.<name>.auto-offset-reset=latest
neorunbase.kafka.consumer.group.<name>.extra.properties=max.poll.records=500
neorunbase.kafka.consumer.group.<name>.max-consumers=3
```

| Per-group key | Default | Description |
| --- | --- | --- |
| `.brokers` | `localhost:9092` | Kafka bootstrap servers. |
| `.topics` | (empty) | Comma-separated topics to consume. |
| `.group-id` | `neorunbase-<name>` | Kafka consumer `group.id`. |
| `.target-table` | (empty) | NeorunBase table to ingest into. |
| `.id-columns` | (empty) | Primary-key / upsert columns. |
| `.num-shards` | `2` | Shards if the target table is auto-created. |
| `.format` | `json` | Record format. |
| `.batch-size` | `100` | Records buffered per INSERT batch. |
| `.poll-timeout-ms` | `1000` | `KafkaConsumer.poll` timeout. |
| `.auto-offset-reset` | `latest` | `earliest` or `latest`. |
| `.extra.properties` | (empty) | Raw `KafkaConsumer` props as `k=v,k=v`. |
| `.max-consumers` | `3` | Max parallel consumer threads. |

The leader Coordinator distributes consumer groups round-robin across the Data Nodes; each Data Node hosts the consumer worker for the groups assigned to it.

## IAM (Identity & Access Management)

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.iam.rocksdb.path` | `${neorunbase.base.data.dir}/iam` | RocksDB store for IAM state (users, roles, grants, policies, STS temp credentials). Owned by the leader, replicated to peers. Must be durable. |
| `neorunbase.iam.kms.key.id` | `iam-encryption` | Logical KMS key id used to envelope-encrypt the IAM RocksDB store at rest (users, password hashes, access keys, policies, STS credentials). A plaintext IAM DB from an older build is auto-migrated on first save. Changing it after data exists makes the existing IAM store unreadable — set it once at provisioning time. |
| `neorunbase.iam.sts.cleanup.interval.hours` | `1` | How often to sweep expired STS temporary credentials from the AuthManager keystore. |

### IAM Authority Mode & Federation with ontul

By default NeorunBase IAM is self-authoritative. It can instead **federate** with an external **ontul** IAM authority: NeorunBase pulls the IAM graph (users, groups, policies) from ontul's admin REST API, and the local IAM becomes read-only. Use federated mode when external apps connect directly to NeorunBase (pg-wire / JDBC) but access policies are governed centrally in ontul. The mode is also toggleable at runtime from the Admin UI (IAM page).

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.iam.session.clock.skew.ms` | `2000` | A console token or pg-wire session is refused when its account's password was changed after it signed in; one that is at most this much older than the change is still accepted (clock difference between coordinators, whole-second token timestamps). See [IAM](../features/iam.md#sessions-end-with-their-account-and-credential). |
| `neorunbase.iam.mode` | `standalone` | `standalone` — NeorunBase IAM is self-authoritative (users/groups/policies created and edited here). `federated` — ontul IAM is the authority; NeorunBase pulls the IAM graph from ontul and the local IAM becomes read-only (admin writes are rejected; the federation sync is the only writer). |
| `neorunbase.iam.federation.ontul.url` | (empty) | ontul admin base URL the federation sync pulls from, e.g. `http://ontul-master:8080`. |
| `neorunbase.iam.federation.ontul.token` | (empty) | ontul credential used for the pull — a long-lived ontul user token (`Authorization: Token`) or an ontul JWT (`Authorization: Bearer`, auto-detected). The principal should be an ontul "IAM reader" service role. Credential. |
| `neorunbase.iam.federation.sync.interval.ms` | `60000` | How often to pull the IAM graph from ontul in federated mode. |
| `neorunbase.iam.federation.ontul.jwt.key` | (empty) | Shared HMAC key for validating ontul-issued JWTs locally (federated SSO): an external app may present an ontul JWT in the pg-wire password field, and NeorunBase verifies it with this key (= ontul's master key, `ONTUL_MASTER_KEY`) without a per-connection round trip to ontul. Blank disables ontul-token SSO. |
| `neorunbase.iam.federation.catalog.alias` | (empty) | Catalog identity map for federation: CSV of `ontulCatalog=neorunbaseCatalog` (e.g. `sales_cat=ice`). Needed only when ontul and NeorunBase register the same physical catalog under different logical names — it rewrites the catalog segment of synced policy resources. Blank = names already match (the usual case). |

### Admin Recovery Socket

The out-of-band channel that lets an operator reset the `admin` password on a running coordinator when nobody can log in. It is a **Unix domain socket only** — no HTTP endpoint, no network surface. The socket file's OS permission (mode `600`) is the entire authentication: any process that can open it already shares the coordinator process's filesystem identity. See [Admin Password Recovery](../features/admin-password-recovery.md).

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.admin.socket.enabled` | `true` | Expose the recovery socket. Set `false` to remove that recovery path entirely — after which a forgotten admin password can only be fixed by a restart with a re-seeded account. |
| `neorunbase.admin.socket.path` | `${neorunbase.base.data.dir}/admin.sock` | Filesystem path of the socket. Must sit on a local filesystem that supports Unix domain sockets (not NFS or another networked mount). Recreated on every coordinator start. |
| `neorunbase.admin.socket.marker.file` | `coordinator.socket` | File under `<neorunbase.home>/bin/` into which the coordinator writes the socket path it *actually* bound to. `neorunbase-cli.sh` prefers this over re-deriving the path from the properties file, because `neorunbase.base.data.dir` can be overridden with `-D` at launch or edited after startup. Removed on shutdown. |
| `neorunbase.iam.audit.dir` | `${neorunbase.base.data.dir}/iam-audit` | Directory holding the append-only audit log of admin-socket operations (who reset which password, and when). |

## Authentication — Password Storage

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.auth.password.hash.iterations` | `600000` | PBKDF2-HMAC-SHA256 iterations used when a password is written. The count travels with each stored hash, so raising this does **not** invalidate existing passwords — they are rewritten at the new cost on their owner's next successful login. Values written under the previous unsalted SHA-256 still verify and are upgraded the same way, so nobody is locked out. |

## Single Sign-On (OIDC / SAML / LDAP)

Every setting below can also be managed from the **admin console under Single
Sign-On**, which stores it on the cluster and replicates it to every coordinator
— no file edits and no restart. The properties file is read for anything left
unset. See [Single Sign-On](../features/sso.md) for how the two surfaces differ.

### Identity mapping (all three providers)

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.sso.group.mappings` | (empty) | `idpGroup:localGroup` pairs, comma-separated. Empty means provider group names are used as they are. **Once set the mapping is exhaustive** — a group not named here is dropped, so creating a group at the provider cannot grant access on this cluster by itself. |
| `neorunbase.sso.allow.unmapped.groups` | `false` | Whether an identity whose groups all map to nothing may still sign in. Off deliberately: such a session has no policies and is denied every action, so admitting it produces a user who is connected and can do nothing. |
| `neorunbase.sso.federated.session.seconds` | `3600` | Lifetime of a federated session. This bounds how long access outlives a revocation at the identity provider, which the cluster is not told about; shorter is safer. |

### OpenID Connect

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.sso.oidc.enabled` | `false` | Enable the OIDC provider. |
| `neorunbase.sso.oidc.issuer` | (empty) | Issuer URL. Endpoints and the signing key set are read from its discovery document, so they are not configured individually. |
| `neorunbase.sso.oidc.client.id` | (empty) | Client id registered at the provider. |
| `neorunbase.sso.oidc.client.secret` | (empty) | Client secret. Credential. |
| `neorunbase.sso.oidc.redirect.uri` | `http://localhost:8080/admin/auth/sso/oidc/callback` | Must match the redirect URI registered at the provider exactly, and must be the address browsers reach — the load balancer's, not a node's. |
| `neorunbase.sso.oidc.scopes` | `openid profile email` | Scopes requested. Deliberately excludes `groups`: it is not a standard scope, and a provider that does not define it rejects the whole authorization request with `invalid_scope`. |
| `neorunbase.sso.oidc.username.claim` | `preferred_username` | Claim holding the login name. |
| `neorunbase.sso.oidc.groups.claim` | `groups` | Claim holding group membership. The provider must be configured to include it. |
| `neorunbase.sso.oidc.audience` | (empty) | Expected audience. Empty falls back to the client id. A token issued for another application is refused even though it is genuine and correctly signed. |

### SAML 2.0

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.sso.saml.enabled` | `false` | Enable the SAML provider. |
| `neorunbase.sso.saml.idp.entity.id` | (empty) | Identity provider entity ID. Read automatically when IdP metadata is imported from the console. |
| `neorunbase.sso.saml.idp.sso.url` | (empty) | IdP single sign-on URL. |
| `neorunbase.sso.saml.idp.certificate` | (empty) | Base64 IdP signing certificate. Assertion signatures are verified against it. |
| `neorunbase.sso.saml.sp.entity.id` | `neorunbase` | This cluster's entity ID, as it appears in the SP metadata the IdP imports. |
| `neorunbase.sso.saml.sp.acs.url` | `http://localhost:8080/admin/auth/sso/saml/acs` | Assertion consumer URL. As with the OIDC redirect, this must be the address browsers reach. |
| `neorunbase.sso.saml.nameid.format` | (empty) | Requested NameID format. Empty omits the request entirely and lets the provider issue what it is configured for — naming one breaks more integrations than it fixes. |
| `neorunbase.sso.saml.sign.requests` | `false` | Sign authentication requests. Requires an SP keypair, generated from the console; re-import the SP metadata at the provider afterwards so it picks up the certificate. |
| `neorunbase.sso.saml.username.attribute` | `uid` | Assertion attribute holding the login name. |
| `neorunbase.sso.saml.groups.attribute` | `groups` | Assertion attribute holding group membership. |

### LDAP / Active Directory

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.sso.ldap.enabled` | `false` | Enable the directory provider. |
| `neorunbase.sso.ldap.url` | `ldap://ldap.example.com:389` | Directory URL. Use `ldaps://` or enable StartTLS — otherwise the bind password crosses the network in the clear. |
| `neorunbase.sso.ldap.bind.dn` | (empty) | Service account that searches for user entries. |
| `neorunbase.sso.ldap.bind.password` | (empty) | Service account password. Credential. |
| `neorunbase.sso.ldap.user.base.dn` | (empty) | Subtree searched for user entries. |
| `neorunbase.sso.ldap.user.filter` | `(uid={0})` | Filter locating the user; `{0}` is the login name, escaped per RFC 4515 before substitution. Active Directory usually wants `(sAMAccountName={0})`. |
| `neorunbase.sso.ldap.group.base.dn` | (empty) | Subtree searched for groups. |
| `neorunbase.sso.ldap.group.filter` | `(member={0})` | Filter locating groups containing the user; `{0}` is the user's DN. Membership is read both from this search **and** from the user's `memberOf`, because directories disagree about which side records it. |
| `neorunbase.sso.ldap.group.name.attribute` | `cn` | Attribute holding the group name. |
| `neorunbase.sso.ldap.starttls` | `false` | Upgrade a plain `ldap://` connection with StartTLS. |

## Write-Ahead Log (WAL) & Encryption

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.wal.encryption.enabled` | `true` | Envelope-encrypt WAL segments (per-segment DEK wrapped by the KMS key below). Requires `kms.enabled=true`. |
| `neorunbase.wal.encryption.kms.key.id` | `wal-encryption` | Logical KMS key id that wraps the per-segment WAL DEKs. |
| `neorunbase.wal.directory` | `${neorunbase.base.data.dir}/wal` | Base WAL directory; per-shard subdirectories are created automatically. Must be durable. |
| `neorunbase.wal.segment.size` | `67108864` | Maximum size a WAL segment grows to before rotation (64 MiB). |
| `neorunbase.wal.sync.interval.ms` | `1000` | How often buffered WAL writes are fsync'd to disk. Smaller = stronger durability, more IO. |

## Row-Data Storage Mode

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.storage.row.data.mode` | `heap` | `heap` (default — values appended to `{shardDir}/heap/seg-*.nrheap`, RocksDB holds only a 16-byte pointer per row) or `rocksdb` (legacy rollback escape hatch; values live inside RocksDB). Indexes, changelog, and system column families always stay in RocksDB. |
| `neorunbase.heap.segment.size` | `67108864` | Maximum size a heap row-data segment grows to before rotation (64 MiB). Only relevant when `storage.row.data.mode=heap`. |
| `neorunbase.heap.encryption.kms.key.id` | `heap-encryption` | Logical KMS key id that wraps the per-segment DEKs for heap row-data files. |

## Bitrot Scrubber

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.scrubber.enabled` | `false` | Enable the periodic background scrubber that walks closed heap segments and verifies every record's AES-GCM auth tag. When disabled, bitrot is still detected on read but no proactive scan runs. |
| `neorunbase.scrubber.interval.minutes` | `360` | Minutes between automatic scrub passes (6h). |
| `neorunbase.scrubber.throttle.bytes.per.sec` | `52428800` | Maximum disk throughput the scrubber may consume (50 MB/s). The scan paces itself to stay under this rate. |

## Internal Protocol Tuning

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.nio.read.buffer.size` | `65536` | Per-connection read buffer allocated by the internal NIO servers (64 KiB). Larger buffers reduce read syscalls at the cost of memory per channel. |
| `neorunbase.nio.selector.timeout.ms` | `1000` | `Selector.select()` poll timeout in the internal NIO event loops. Lower = snappier wakeups, slightly more CPU spin. |
| `neorunbase.internal.rpc.timeout.ms` | `120000` | Internal RPC request timeout (2 min). Iceberg scan / DDL-forwarding paths floor this at `300000` (5 min) regardless of this value. |
| `neorunbase.protocol.internal.default.rpc.timeout.ms` | `30000` | Request timeout for internal RPC callers that give no timeout of their own. |
| `neorunbase.internal.max.frame.bytes` | `268435456` | Largest internal-protocol frame a node accepts or sends (256 MiB). A connection that announces a larger frame - for example an HTTP client that reached the internal port - is closed and logged; the server keeps running. |
| `neorunbase.protocol.internal.connect.timeout.seconds` | `10` | Connect timeout of the node-to-node client. Before 1.1.0 this was honoured only as a `-D` system property; a value in `neorunbase.properties` now applies. |
| `neorunbase.protocol.internal.write.timeout.seconds` | `10` | Per-write timeout of the node-to-node client. Same note as the connect timeout. |
| `neorunbase.query.shard.copy.rpc.timeout.ms` | `60000` | Timeout of the `SHARD_COPY` request sent to the source data node when a statement moves a shard. |
| `neorunbase.query.create.index.rpc.timeout.ms` | `60000` | Timeout of `CREATE INDEX` on each data node. The node builds the index over its existing rows before it answers, so a large table needs a larger value. |
| `neorunbase.admin.datanode.status.rpc.timeout.ms` | `5000` | Timeout of the status probes the admin API sends to every data node (ANN index status, Kafka consumer status and control, shard info). |
| `neorunbase.admin.datanode.control.rpc.timeout.ms` | `10000` | Timeout of the ANN index control operations the admin API sends to each data node. |
| `neorunbase.changelog.read.rpc.timeout.ms` | `60000` | Timeout for reading a shard change log from a data node (Iceberg incremental sync). |
| `neorunbase.changelog.clear.rpc.timeout.ms` | `30000` | Timeout for clearing a shard change log after a sync committed. |
| `neorunbase.datanode.leader.rpc.timeout.ms` | `10000` | Timeout of the requests a data node sends to the leader coordinator (forwarded DDL, shipped WAL records). |
| `neorunbase.datanode.wal.ship.no.leader.backoff.ms` | `1000` | How long the data node WAL shipper waits before looking again when no leader coordinator is visible. |
| `neorunbase.datanode.wal.ship.retry.backoff.ms` | `500` | How long the data node WAL shipper waits before retrying a record the leader did not take. |
| `neorunbase.iam.federation.connect.timeout.ms` | `10000` | Connect timeout of the IAM federation sync calls to Ontul. Read at startup. |
| `neorunbase.iam.federation.request.timeout.ms` | `20000` | Request timeout of each IAM federation sync call to Ontul. |
| `neorunbase.admin.password.change.token.ttl.ms` | `300000` | Lifetime of the token issued to an account that must change its password first (the default `admin` login). The token can only change the password. |
| `neorunbase.iam.policy.pattern.cache.size` | `10000` | Compiled IAM policy wildcard patterns kept in memory before the cache is reset. |
| `neorunbase.csr.hub.vertex.warn.threshold` | `1000000` | A graph vertex with more outgoing edges than this is logged as a hub vertex during CSR compaction. Logging only. |
| `neorunbase.index.flush.scheduler.shutdown.timeout.seconds` | `5` | How long the full-text and vector index flush schedulers wait for a running flush at shutdown. |
| `neorunbase.datanode.discovery.poll.interval.ms` | `2000` | During coordinator startup, how often to re-poll ZooKeeper for registered data nodes while waiting for at least one. |
| `neorunbase.datanode.discovery.max.retries` | `30` | Maximum data-node discovery poll attempts at startup before proceeding without them. Total wait ≈ retries × poll interval. |
| `neorunbase.leader.init.poll.interval.ms` | `1000` | On a non-leader coordinator, how often to poll for the leader to finish initialization before completing its own startup. |
| `neorunbase.leader.init.max.retries` | `15` | Maximum non-leader initialization poll attempts before giving up the wait for the leader. |

## Data Node Periodic Tasks

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.datanode.disk.info.refresh.interval.seconds` | `60` | How often the data node refreshes its disk capacity/availability info in ZooKeeper so coordinators see current free-space numbers. |
| `neorunbase.datanode.temp.table.cleanup.interval.seconds` | `60` | How often the data node sweeps for expired temporary tables (intermediate query results). |
| `neorunbase.datanode.temp.table.ttl.ms` | `600000` | Time-to-live for temporary tables before they are eligible for cleanup (10 min). |

## PG Wire Protocol Server Tuning

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.pgwire.read.buffer.initial.bytes` | `8192` | Initial per-connection read buffer, grown on demand up to the cap below. |
| `neorunbase.pgwire.read.buffer.max.bytes` | `67108864` | Absolute upper bound on a single inbound pg-wire message (64 MiB). A client advertising a larger frame receives ErrorResponse + connection close. |
| `neorunbase.pgwire.worker.pool.size` | `0` | pg-wire worker pool that executes queries off the selector. `0` = auto: `max(2, 2 × CPU cores)`. |
| `neorunbase.pgwire.worker.shutdown.timeout.seconds` | `5` | Grace period for the worker pool to drain on shutdown before forced termination. |

## Vector ANN & FTS Index Maintenance

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.ann.flush.interval.seconds` | `30` | Interval between background flushes of dirty in-memory ANN indexes to their encrypted sidecar files. `0` disables periodic flush (sidecars written only on shard close). |
| `neorunbase.fts.flush.interval.seconds` | `30` | Same flush trade-off for the BM25 inverted-index sidecars. `0` disables periodic flush (written only on shard close + backup pre-flush hook). |
| `neorunbase.fts.storage.default` | `encrypted_disk` | FTS storage backend for new `CREATE INDEX … USING fts`: `encrypted_disk` (KMS-enveloped Lucene segments on disk, PB-class scale) or `memory` (entire index in heap, flushed to one encrypted byte[] sidecar; bounded by RAM). |
| `neorunbase.fts.plaintext.cache.bytes` | `268435456` | Per-FTS-index plaintext (decrypted segment) LRU cache cap when `storage=encrypted_disk` (256 MiB). Cold segments are re-decrypted on demand. |
| `neorunbase.fts.chunk.size.bytes` | `1048576` | AES-GCM chunk size inside each encrypted FTS segment file (1 MiB). Larger chunks reduce GCM tag overhead but increase the per-decrypt memory window. |
| `neorunbase.fts.default.analyzer` | `cjk` | Analyzer used by a full-text index that declares no `WITH (lang = …)`. Accepts any name [FTS](../features/full-text-search.md#lang-values) registers (`standard`, `english`, `korean`, `japanese`, `chinese`, `cjk`, and the major European / Middle-Eastern / South-Asian languages). `cjk` is the default because it tokenises Latin text like a standard analyzer *and* bigrams CJK runs: under a standard analyzer Korean is cut on whitespace only, so `방수자재` is one token and a search for `방수` misses it — and misses it **only once an index exists**, since the unindexed path matches substrings. An unknown name here is refused at startup rather than silently ignored. Declaring the language per index still beats any global default, because it gets real morphology. |

### Resident ANN (HNSW) Memory Budget

An HNSW index is deserialized **whole** into the data node's heap — unlike FTS, whose segments stay on encrypted disk behind the bounded plaintext cache above. Without a budget, a node hosting many shards × many vector indexes can only fail by `OutOfMemoryError`. When the estimated working set crosses the budget, the least recently used indexes are flushed to their sidecars and dropped; the next query reloads them. Eviction never loses writes: a dirty index is flushed first, and a write that races an eviction re-resolves its cache entry instead of writing into a dropped one.

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.ann.cache.max.bytes` | `0` | Absolute cap on resident HNSW indexes for this data node. `0` means "derive it from the heap fraction below". |
| `neorunbase.ann.cache.max.heap.fraction` | `0.4` | Fraction of the JVM max heap used as the budget when the absolute cap is `0`. Set to `0` to disable eviction entirely (indexes stay resident forever — the pre-budget behaviour). |
| `neorunbase.ann.cache.graph.overhead.bytes.per.vector` | `128` | Per-vector allowance used when estimating an index's resident size. The raw payload is `dimensions × 4` bytes; this covers the neighbour lists across levels, the label/id maps and object headers. Raise it for indexes built with a large `M`. |
| `neorunbase.ann.cache.mutate.max.attempts` | `16` | How many times a vector-index write re-resolves its cache entry when an eviction races it. Exhausting this means the budget cannot hold the working set at all, and the write fails loudly rather than being applied to an index that already left the cache. Raise the budget, not this number. |

Four gauges expose the outcome on the data node's metrics endpoint: `neorunbase.ann.cache.bytes` (estimated resident size), `neorunbase.ann.cache.entries`, `neorunbase.ann.cache.budget.bytes` and `neorunbase.ann.cache.evictions`.

### Index Prewarm

HNSW and Lucene indexes are opened lazily from their encrypted sidecars, so on a freshly started node the **first** search of each `(shard, index)` pays the decrypt + deserialize inside its own latency — a cold-start cliff that lands exactly during a rolling restart. Prewarm moves that cost off the query path: the leading coordinator walks the catalog once and asks every node hosting a shard to open the indexes it will be asked about. Warming targets **every replica**, not just the primary, because read failover and round-robin read placement can route a search to any of them.

Best effort throughout — a node that is down, an index never built on a shard, or an ANN cache already at its memory budget simply reduces how much gets warmed.

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.index.prewarm.enabled` | `true` | Run the one-shot prewarm sweep after coordinator startup. Set `false` to keep indexes strictly lazy. |
| `neorunbase.index.prewarm.delay.seconds` | `30` | Grace period after coordinator startup before the sweep runs, so data nodes have registered and reported their shards first. |
| `neorunbase.index.prewarm.catalog.wait.seconds` | `120` | How long the sweep keeps waiting for the catalog to report any table before giving up. A coordinator can win leadership before its catalog has finished syncing, and a sweep at that moment sees zero tables and warms nothing — "no tables" and "not synced yet" look identical from the coordinator's side. An **empty** table list is therefore treated as not-ready and retried inside this window; a non-empty one is taken at face value, so a cluster whose tables genuinely carry no vector or full-text index finishes at once. |

## License

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.license.key` | (empty) | A license key the leader verifies and installs at startup; it is stored in the cluster metadata and stays after this setting is removed. An invalid key is logged and ignored. See [License](../features/license.md). |
| `neorunbase.license.check.interval.ms` | `3600000` | How often the leader records the latest time the cluster has seen (so the evaluation cannot be extended by moving the clock back), takes a key from `neorunbase.license.key`, and logs the license state. |

## Graph Traversal

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.graph.default.max.results` | `1000` | Default cap on the visited set when `GRAPH_NEIGHBORS` / `POST /admin/graph/neighbors` omit `max_results`. Per-call values always win. |

## CSR Adjacency (Graph Acceleration)

CSR (Compressed Sparse Row) materializes a per-shard adjacency-list view of selected edge tables so that BFS expansion becomes a sequential neighbor-block read instead of a B-tree IN-list lookup. Edge rows remain primary; CSR is a derived view rebuilt by background compaction (write-back / LSM style). Disabled by default — turn on per table once the edge schema (`src_id BIGINT`, `dst_id BIGINT`, `rel_type TEXT`) is in place. See [Graph Traversal & Analytics](../features/graph.md) for the full surface.

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.csr.enabled` | `false` | Master switch. When `false` the original row-scan traversal path is unchanged. |
| `neorunbase.csr.enabled.tables` | (empty) | Comma-separated list of qualified edge tables to materialize (e.g. `public.relations,public.edges`). |
| `neorunbase.csr.compaction.interval.seconds` | `3600` | Per-shard background interval at which the CSR compactor scans for new edge rows and rebuilds affected adjacency blocks. |
| `neorunbase.csr.max.delta.rows.before.compaction` | `100000` | Trigger an out-of-band compaction when delta rows since the last CSR build cross this threshold. Bounds CSR staleness under heavy ingest. |
| `neorunbase.csr.segment.size` | `67108864` | CSR segment file rollover (64 MiB). Mirrors `neorunbase.heap.segment.size`. |
| `neorunbase.csr.neighbor.timeout.ms` | `30000` | Per-node RPC timeout for one BFS-hop neighbor expansion through CSR. |

## Distributed Search Scatter (FTS / Vector / Hybrid)

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.search.scatter.stage.timeout.ms` | `30000` | Per-stage RPC timeout for FTS, Vector ANN, and Hybrid scatter calls. One query fans out to every owning data node in parallel; this is the wall-clock budget per node. The Hybrid path shares this value with its inner FTS + Vector executors. |

## Distributed PageRank (BSP / Pregel-lite)

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.pagerank.distributed.stage.timeout.ms` | `60000` | Per-superstep RPC timeout for `PAGERANK_LOCAL_STEP_REQ`. Caps how long any one node can take to return its sparse contribution map. Tighten on small graphs. |
| `neorunbase.pagerank.distributed.delta.broadcast.ratio` | `0.001` | Delta-broadcast threshold ratio. After the first superstep the coordinator only re-sends rank entries that moved by more than `max(convergenceThreshold × ratio, floor)`. Smaller = more entries re-sent; larger = wire savings at the cost of staleness. |
| `neorunbase.pagerank.distributed.delta.broadcast.floor` | `1e-12` | Absolute floor on the delta-broadcast threshold. Guards against a very small `convergenceThreshold` collapsing the derived threshold to ~zero. |

## Coordinator Cluster Sync

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.coordinator.sync.max.retries` | `3` | Maximum retries when the leader broadcasts metadata or IAM snapshots to peer coordinators over the internal protocol. |
| `neorunbase.coordinator.sync.retry.delay.ms` | `1000` | Sleep between sync retry attempts. With `max.retries` this caps total time spent retrying a single peer per round. |
| `neorunbase.coordinator.metadata.refresh.interval.ms` | `30000` | How often a follower coordinator re-pulls the metadata snapshot from the leader. The leader pushes on every change, so this is the safety net for a push that never landed — without it a follower that missed one answers "table not found" for a table that exists until it restarts. `0` disables the pull and relies on pushes alone. |

## Coordinator Query Execution

Timeout floors and caps for work the coordinator drives. Each is a floor, not a
replacement: the general RPC timeout still applies when it is the larger value.

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.coordinator.gather.min.timeout.seconds` | `30` | Floor for how long the coordinator waits while gathering shard results. The internal RPC timeout alone can be shorter than a wide fan-out legitimately takes, and giving up early reports a slow query as a failed one. |
| `neorunbase.coordinator.recursive.cte.max.iterations` | `1000` | Safety stop for `WITH RECURSIVE`. A recursive CTE whose termination condition never holds would otherwise run until the coordinator runs out of memory. |
| `neorunbase.coordinator.ddl.forward.min.timeout.ms` | `300000` | Floor for the DDL-forwarding call a follower makes to the leader. `CREATE TABLE … AS SELECT` executes the whole SELECT on the leader, so this waits out a query, not an RPC. |
| `neorunbase.iceberg.scan.min.timeout.ms` | `300000` | Floor for an Iceberg scan request. Scans read remote object storage, far slower than the cluster-local calls the general RPC timeout is sized for. |

## Cluster Bootstrap Fetch

On every startup, non-leader coordinators and data nodes pull authoritative KMS / metadata / IAM snapshots from the leader and overwrite their local RocksDB before signaling ready in ZooKeeper. If retries are exhausted the process exits with code 1 so the supervisor restarts it — it never serves stale state.

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.cluster.bootstrap.fetch.max.retries` | `30` | Maximum bootstrap-fetch attempts before the process exits with code 1. |
| `neorunbase.cluster.bootstrap.fetch.retry.delay.ms` | `1000` | Sleep between bootstrap-fetch retry attempts. |

## Sticky Leader Election

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.cluster.election.sticky.enabled` | `true` | When enabled, the previously-elected leader's node-id is persisted to ZK; non-incumbent nodes defer joining the election queue so the incumbent reclaims leadership on restart without a leadership toggle. Disabling falls back to first-lock-wins. |
| `neorunbase.cluster.election.deference.window.ms` | `3000` | How long non-incumbent nodes wait before entering the leader-selector queue at startup. Should be ≥ typical peer startup time. Increase for slow-booting nodes. |

## Distributed Query / DDL Timeouts

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.query.ann.rebuild.timeout.ms` | `300000` | RPC timeout for `ANN_REBUILD_REQ` when `REBUILD INDEX` is issued (5 min). Full vector index rebuilds can take minutes on large shards. |
| `neorunbase.query.table.sync.poll.interval.ms` | `100` | Poll interval used by `waitForTableSync` on non-leader coordinators when a freshly-created table needs to propagate from the leader's catalog. |
| `neorunbase.query.scatter.future.timeout.ms` | `30000` | Fallback per-shard scatter-future timeout used by inline scatter paths (full-table fetch, replica fan-out) that don't thread through `internal.rpc.timeout.ms`. |
| `neorunbase.query.merge.prepare.timeout.ms` | `60000` | Distributed merge PREPARE per-shard timeout (1 min). PREPARE writes pending tombstones + staged rows to the shard WAL, which may need to flush significant state. |
| `neorunbase.reshard.shard.operation.timeout.ms` | `120000` | Internal protocol RPC timeout for shard copy and shard replicate during resharding. |
| `neorunbase.reshard.ddl.operation.timeout.ms` | `60000` | Internal protocol RPC timeout for DDL fan-out (DROP TABLE, CREATE INDEX) during reshard. |

## Read Placement

Which replica of a shard serves a read. Writes are replicated **synchronously** — a DML waits for every replica of the shard before returning — so any live replica holds the same rows, and the same secondary-index column families, HNSW sidecars and Lucene indexes, as the primary. See [Replication & High Availability](../features/replication-ha.md#read-placement-failover).

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.query.read.replica.selection` | `primary` | `primary` reads the shard's primary and uses the other replicas only as failover, preserving the strict read-your-writes path. `round_robin` spreads shards over their replicas so the index copies that replication already keeps resident on every replica also serve queries instead of sitting idle. Failover applies under both settings. |

`round_robin` is opt-in because a replica that restarted and has not finished repair can lag behind the primary; `primary` never reads one.

## Disk Repair

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.disk.repair.enabled` | `false` | Enable the automatic disk-repair service. When enabled it detects failed/full data dirs and re-replicates affected shards onto healthy disks/nodes. |
| `neorunbase.disk.repair.interval.seconds` | `300` | Period between disk-repair scan cycles (5 min). |
| `neorunbase.disk.repair.grace.period.seconds` | `600` | How long a disk must remain unhealthy before it is confirmed dead and its shards are repaired elsewhere (10 min). Avoids reacting to transient blips. |
| `neorunbase.disk.repair.max.concurrent` | `4` | Maximum number of shard repairs running at once. Caps the IO/network impact of recovery. |
| `neorunbase.disk.repair.min.available.bytes` | `104857600` | Minimum free space for a disk to count as healthy (100 MiB); below this it is excluded from new shard placement. |

## Shard / Disk Repair & Balancing RPC

RPC timeouts and grace period for the per-shard copy/replicate operations that back whole-node shard repair, per-disk repair, and capacity rebalancing. The `enabled` flags, scan intervals, and other tunables live in the [Disk Repair](#disk-repair) section above.

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.shard.repair.grace.period.ms` | `600000` | Whole-node loss: grace period a node may be unreachable before its shards are confirmed lost and repair is triggered (10 min). Too low = spurious repairs on a brief network blip; too high = slow recovery. |
| `neorunbase.shard.repair.rpc.timeout.ms` | `60000` | RPC timeout for each per-shard `SHARD_COPY_REQ` / `SHARD_REPLICATE_REQ` during whole-node shard repair. |
| `neorunbase.disk.repair.rpc.timeout.ms` | `60000` | RPC timeout for each per-shard copy/replicate during disk repair (the per-disk-loss repair path). |
| `neorunbase.shard.balancing.rpc.timeout.ms` | `60000` | RPC timeout for each per-shard copy/replicate during shard balancing (capacity rebalance after a node-set change). |

## Reactive Shard Repair

Loop tunables for the divergence-driven reactive shard repair path. The enable flag, scan interval, and divergence fraction are set elsewhere in `NeorunConfig`; these are the inline loop knobs.

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.reactive.shard.repair.scan.floor.ms` | `5000` | Floor on the scan interval, so a tiny `scan.interval.seconds` can't turn the divergence detector into a busy-loop. |
| `neorunbase.reactive.shard.repair.idle.poll.ms` | `1000` | Idle poll in the drain loop when the repair queue is empty or this node is not the leader. |
| `neorunbase.reactive.shard.repair.failure.backoff.ms` | `5000` | Delay before a failed repair task is re-queued, so a transient error doesn't immediately hot-loop the same shard copy. |

## DR / Site Replication (WAL Streamer)

A leader-only WAL streamer ships `REPLICATE_WAL_BATCH` records to one or more standby clusters over the internal protocol. The peer set and enable flag are managed from the admin UI **Site Replication** page (`SiteReplicationConfig`); the properties below are the streamer-loop tunables. See [Operations](../operations/operations.md#cluster-lifecycle-notes).

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.site.replication.streamer.join.timeout.ms` | `2000` | Grace given to each streamer thread to finish on `stop()` before moving on. |
| `neorunbase.site.replication.tick.floor.ms` | `50` | Floor on the per-tick batch-readiness poll interval. Guards against a misconfigured `SiteReplicationConfig.tickMs` of `0` busy-looping the streamer. |
| `neorunbase.site.replication.failure.backoff.multiplier` | `5` | After a failed batch ship, the streamer backs off for `tickMs ×` this multiplier before retrying, so a flapping peer doesn't hot-loop the send path. |
| `neorunbase.site.replication.rpc.timeout.ms` | `30000` | RPC timeout for one `REPLICATE_WAL_BATCH_REQ` to a peer site. A WAL batch can be large and cross a WAN link, so this sits well above intra-cluster RPCs. |

## JVM Options

JVM flags applied to every NeorunBase process live in `conf/jvm.conf`. The shipped defaults enable G1 GC and string deduplication; heap and direct memory sizing are commented out and should be set per-host. Add additional `-Xms`, `-Xmx`, `-XX:MaxDirectMemorySize`, or `-XX:+...` flags as appropriate for the role and host.

```text
-XX:+UseG1GC
-XX:+UseStringDeduplication
-XX:+OptimizeStringConcat
-XX:+UseCondCardMark
-Dio.netty.noPreferDirect=true
```

The start scripts also append any `-D` and `-X` flags passed on the command line, so per-instance overrides do not require editing the shared file.
