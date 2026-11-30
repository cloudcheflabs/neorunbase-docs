# Iceberg Serving (LakeBase)

NeorunBase serves Apache Iceberg tables as a **LakeBase**: a low-latency, high-QPS
*serving* layer over the open lakehouse, **without copying rows into NeorunBase's own
storage**. A `SELECT` with a primary-key predicate on an Iceberg table is answered in
**single-digit milliseconds at thousands of QPS** — comparable to, and in the point-lookup
case faster than, a native RocksDB read — while the data itself stays in Iceberg/S3 and
remains readable by every other engine (Spark, Trino, Flink, …).

Analytics (large scans, joins, aggregations) belong on an analytical engine; NeorunBase's
job here is **serving**: fast point and range reads of governed Iceberg tables.

!!! info "How fast?"
    On a 20,000-row table split across 8 data files, 16 concurrent clients over the
    PostgreSQL wire protocol: **point lookup ≈ 9,000 TPS / ~1.8 ms**, **range scan
    (`BETWEEN`) ≈ 9,000 TPS / ~1.8 ms**. Without the index the same workload is a
    multi-file S3 scan at tens of TPS and hundreds of milliseconds.

## Why Iceberg alone is slow to serve

Iceberg is an excellent *table format*, but it has **no row-level index**. Its only pruning
inputs are:

- **partition values**, and
- **per-file column min/max statistics** (used to skip whole data files).

For a serving workload these are often not enough:

- Primary keys are frequently **hash-distributed across files** (e.g. a NeorunBase native
  table synced to Iceberg shards rows by primary key), so every file's `[min, max]` for the
  key column overlaps and min/max pruning cannot isolate a single file.
- Even when pruning isolates one file, that file still has to be read from S3 and scanned
  row by row to find the one matching row.

NeorunBase closes this gap with a **secondary index that stores locations only** — never the
row data. This is the LakeBase "pointer index": the keys and their `(file, row)` locations
live in NeorunBase; the rows stay in Iceberg.

## The primary-key index

For an Iceberg table that declares a **single identifier (primary-key) field**, NeorunBase
keeps a per-snapshot ordered map:

```
primary key  ->  (data file, row ordinal)
```

A serving query then resolves the matching key(s) and reads **only the matching rows** from
the (cached) data files — no multi-file scan, no data-node round trip.

### Supported predicates

The index fast path activates when the `WHERE` clause filters the indexed column with any of:

| Form | Example |
| --- | --- |
| Equality | `WHERE id = 42` |
| `IN` list | `WHERE id IN (1, 2, 3)` |
| `BETWEEN` | `WHERE id BETWEEN 100 AND 199` |
| Range comparison | `WHERE id >= 1000`, `WHERE id < 50` |
| `AND` of the above on the same column | `WHERE id >= 100 AND id <= 199` |

The index is an **ordered** structure, so range predicates are served by an in-memory range
scan over the keys. Constant-folded bounds (e.g. `id BETWEEN :lo AND :lo + 99`) are evaluated
before lookup. Any other predicate shape (or a column without an index) falls back to the
normal scan path, and the full `WHERE` is always re-applied to the returned rows so results
are correct regardless of which path ran.

Range lookups require an ordered key type (integer, bigint, or string/uuid). Other key types
(decimal, float) support equality/`IN` only.

### Fully automatic

There is **no `CREATE INDEX` required** for the primary-key index:

- It is **built lazily** on the first primary-key query against a table.
- It **follows the table's snapshots** — when a write or a compaction produces a new snapshot
  the index is updated automatically, incrementally where the change allows it (see
  *Maintenance* below). No cron job, no manual rebuild.
- It is **scoped by catalog index patterns** (see *Governance* below), so a catalog with
  thousands of tables never indexes anything unintentionally.

### Persistence across restart

The index is persisted to a local RocksDB store under
`<neorunbase.base.data.dir>/iceberg-pk-index`. On a coordinator restart the index is
**restored from local disk** instead of re-reading every data file from S3. Every update of
the index — a full build and an incremental one alike — is written there.

The table may have moved on while the coordinator was down — another engine appended, compacted,
or rewrote manifests. The persisted index is then for an older snapshot, and it is still used:

| Persisted index vs. current snapshot | On the first lookup after the restart |
| --- | --- |
| Same snapshot | Restored as it is. No data file is read. |
| Older snapshot, only appends / compactions since | Restored, then updated incrementally: only the files the table gained are read. |
| Older snapshot with an overwrite or delete since, or no lineage | Rebuilt from every data file. | Only `(file, row)` locations and a small file dictionary
are stored — never row data.

Toggle with `neorunbase.iceberg.pk.index.persist` (default `true`).

## Maintenance: how the index follows the table

An index belongs to one snapshot. When the table moves to a new snapshot the index has to move
with it, and how much work that is depends on what happened in between.

### Noticing a new snapshot

**Own writes are seen immediately.** After a write commits a new snapshot — a native→Iceberg
sync, a `MERGE INTO`, a row-level [`DELETE` / `UPDATE` / `INSERT`](iceberg-dml.md), an append,
or a CTAS — NeorunBase eagerly evicts the cached snapshot for that table across **every
catalog** that exposes it, so the *next* read sees the new data.

**Commits by other engines are seen after the metadata TTL.** A snapshot committed by Spark,
Trino, Ontul or any other engine is picked up by the asynchronous metadata refresh, at most
`neorunbase.iceberg.read.cache.ttl.ms` (default 30 s) after it was committed. Until then
NeorunBase keeps serving the snapshot it has, which is a consistent view of the table as it
was.

### What is read when the snapshot changes

| What happened since the indexed snapshot | What NeorunBase does | Lookups meanwhile |
| --- | --- | --- |
| Only **appends** | Carries the index over and reads only the data files the table gained. | Wait for the update (the new rows must be visible). |
| Only **replaces** — a compaction: same rows, other files | Carries the index over, drops the entries of the files the table lost, and reads only the files it gained. | **Keep being answered from the previous index** while the new one is built in the background. |
| Appends **and** replaces | Same incremental update as above. | Wait for the update. |
| An **overwrite** or **delete** (`UPDATE` / `DELETE` / `MERGE`, an upsert sync) | Rebuilds the index from every data file. | Wait for the rebuild. |
| No lineage between the two snapshots (e.g. the indexed snapshot was expired, or the table was rolled back) | Rebuilds from every data file. | Wait for the rebuild. |

Between snapshots the table is immutable, so the index needs no work at all.

Three properties hold in every row of that table:

- **One build per table at a time.** Lookups that arrive while an index is being built share
  that build; they do not each start their own and read the same files again. The same is true
  of a data file's rows: concurrent lookups landing in one uncached file read it once.
- **Deletes are applied while building.** A row hidden by a position delete, a deletion vector
  or an equality delete is never put in the index.
- **A failed build never returns a wrong answer.** The query falls back to the scan path.

### Compaction by another engine

A compaction (Spark `rewrite_data_files`, Trino/Ontul `optimize`, …) commits a **replace**
snapshot: not one row changes, but every row it touches now lives in a different file at a
different position. An index of `(file, row ordinal)` locations therefore *must* be updated for
those rows — there is no way around it — but it does not have to hurt:

- **No lookup waits.** The previous index still points at the pre-compaction files, and those
  stay on storage until the old snapshot is expired and its files are cleaned up. They hold the
  same rows, so NeorunBase goes on answering from the previous index and swaps in the new one
  when it is ready. Set `neorunbase.iceberg.index.rebuild.background=false` to make lookups wait
  instead.
- **Only the rewritten files are read.** A compaction that rewrites three partitions out of a
  hundred costs three partitions' worth of reading. A compaction of the whole table reads the
  whole table once — in the background.
- **The update is persisted**, so a coordinator restart after a compaction restores the index
  from local disk rather than rebuilding it — including when the compaction happened while the
  coordinator was down (see [Persistence across restart](#persistence-across-restart)).

If the pre-compaction files disappear before the new index is ready (an aggressive
`expire_snapshots` + orphan cleanup right behind the compaction), a lookup that needs a row
from a missing file falls back to the scan path on the new snapshot; the answer is still
correct, only slower for that moment.

The coordinator log shows each step:

```
Rebuilding PK index for sales.orders in the background for snapshot 7959037694735193341; lookups keep using the previous index
Incrementally updated PK index for sales.orders: 20001 keys, read 1 of 16 files (snapshot 7959037694735193341) in 42 ms
```

`Built PK index …` means every file was read; `Incrementally updated PK index … read X of Y
files` means only `X` were; `Restored PK index … from disk` means none were.

### What a build reads from each file

A build needs only the indexed column, but the rows a lookup returns come from the in-memory
data-file cache (`neorunbase.iceberg.data.cache.rows`). So a build chooses per run:

- If the files it has to read **fit in the data cache**, it reads their full rows and leaves
  them in the cache. The first lookup into a freshly compacted file is then already a memory
  hit. Because the read happens during the (background) build, no query pays for it.
- If they **do not fit**, it reads **only the indexed column** — a fraction of the bytes on a
  wide table — and a file's rows are read the first time a lookup lands in it.

`neorunbase.iceberg.index.build.warm.cache=false` forces the column-only read always.

Files are read in parallel on the scan pool (`neorunbase.iceberg.scan.threads`).

!!! note "Leader-master"
    All DDL and declarations (`CREATE INDEX`, catalog changes) are performed by the cluster
    **leader** (followers transparently forward them), and declarations are written to the
    replicated metadata store, so they are honored cluster-wide.

## Scan-path pruning for everything else

A predicate the index cannot answer — a non-indexed column, or a `WHERE` touching more than
one column — falls back to the scan path, which still prunes at **file** granularity before
anything is read from S3.

The file plan is built once per snapshot and cached (`neorunbase.iceberg.plan.cache.enabled`),
and the predicate is then evaluated **in memory** against each file's per-column min/max
bounds, so a selective query never re-reads the manifests. Files whose bounds cannot overlap
the predicate are dropped from the plan:

```sql
-- two data files, id [1,50] and id [51,100]
SELECT count(*) FROM ice.public.events WHERE id <= 30 AND val > 0;
-- plans 1 file split, not 2
```

The coordinator logs the outcome, which is the quickest way to confirm pruning is doing work:

```
Planned 1 file splits for public.events (hasDeleteFiles=false, pushdown=true)
```

For this to work the cached plan must retain the per-column statistics. Iceberg strips column
bounds from a scan that carries no filter — they would be dead weight — so NeorunBase asks for
them explicitly when it builds the cached plan. The cost is a modest amount of coordinator
memory per file; the benefit is that the plan can be reused across queries with completely
different predicates and still prune each one.

!!! note
    A predicate on the primary key alone never reaches this path — the PK index answers it
    before a plan is consulted at all. Pruning matters for the other predicates.

### `count(*)` without a WHERE

An unfiltered `SELECT count(*)` is answered from metadata whenever metadata can answer it
**exactly** — no data file is read:

| Table state | Answer |
| --- | --- |
| No delete files | Sum of each data file's `record_count`. |
| **v3 deletion vectors only** | `sum(data.record_count) − sum(dv.record_count)`, still exact: a deletion vector is 1:1 with its data file, so no position can be subtracted twice. |
| v2 position deletes | Scanned. Two position-delete files may legally list the same `(file, pos)`, so subtracting record counts could over-delete. |
| Equality deletes | Scanned. They match by key; the live-row impact is not in the metadata. |

So a v3 serving table keeps answering `count(*)` in constant time after a `DELETE`, which is
where a full scan costs the most. See
[Row-Level DML on Iceberg Tables](iceberg-dml.md#count-after-a-delete).

## Manual secondary indexes

For columns that are **not** the primary key — or for external Iceberg tables that do not
declare an identifier field at all — you can declare a secondary index explicitly:

```sql
CREATE INDEX idx_grp ON ice.public.events (grp);
```

```sql
DROP INDEX grp ON ice.public.events;   -- the index name is the column name
```

A secondary index is **non-unique** (a value maps to many rows) and supports the same point
and range predicates as the primary-key index. It follows the table's snapshots by the same
rules as the primary-key index (incremental after appends and compactions, served from the
previous index during a compaction, one build at a time); it is kept in memory only, so it is
rebuilt on the first query after a coordinator restart. The declaration is stored in the replicated
metadata store, so a `CREATE INDEX` issued on one coordinator is honored by all of them; the
index itself builds lazily on the next query. Manual secondary indexes are **always honored**,
independent of the catalog's auto-index patterns.

## Governance: which tables get indexed

A single Iceberg catalog can expose **thousands of tables**. Automatically indexing all of
them would be wasteful, so the automatic primary-key index is **scoped by a per-catalog table
pattern**:

```sql
CREATE CATALOG IF NOT EXISTS "ice" WITH (
  'type'             = 'rest',
  'uri'              = 'http://polaris:8181/api/catalog',
  ...
  'index.patterns'   = 'sales.*, users.tuser*, ops.events'
);
```

`index.patterns` is a comma-separated list of `namespace.tableGlob` patterns where `*` matches
any run of characters and `?` matches one character:

| Pattern | Matches |
| --- | --- |
| `sales.*` | every table in the `sales` namespace |
| `users.tuser*` | tables in `users` whose name starts with `tuser` |
| `ops.events` | exactly `ops.events` |

- **Blank (the default) = opt-in OFF**: no table in the catalog is auto-indexed. This makes a
  large catalog safe by default.
- Changing the patterns (via `ALTER CATALOG` or the Admin UI) takes effect on the next query:
  newly matching tables get indexed, no-longer-matching tables stop using the index.
- Manually declared secondary indexes ignore this setting (they are an explicit opt-in for
  their table).

The pattern can also be set in the **Admin UI → Catalogs** form ("Index table patterns"), or
for the startup default catalog via `neorunbase.iceberg.index.patterns` in
`neorunbase.properties`.

## Configuration

All serving knobs live in `neorunbase.properties` (and may be overridden with a matching `-D`
JVM flag, which always wins):

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.iceberg.pk.index.enabled` | `true` | Enable the PK point/range index. |
| `neorunbase.iceberg.pk.index.persist` | `true` | Persist the index to local RocksDB for restart restore. |
| `neorunbase.iceberg.index.patterns` | *(blank)* | Auto-index table patterns for the **default** catalog (named catalogs set their own). |
| `neorunbase.iceberg.index.rebuild.background` | `true` | After a compaction (only "replace" snapshots since the indexed one), keep answering from the previous index while the new one is built in the background. `false` = lookups wait. |
| `neorunbase.iceberg.index.build.threads` | `2` | Threads running those background index builds (shared by all tables of a coordinator). |
| `neorunbase.iceberg.index.build.warm.cache` | `true` | When the files a build must read fit in the data cache, read their full rows into it; otherwise read only the indexed column. `false` = always column-only. |
| `neorunbase.iceberg.read.cache.ttl.ms` | `30000` | Metadata cache TTL; bounds freshness for changes made by *other* engines (own writes evict eagerly). |
| `neorunbase.iceberg.data.cache.rows` | `2000000` | Max rows held in the in-memory data-file cache (LRU). `0` disables. |
| `neorunbase.iceberg.eqdelete.cache.files` | `1024` | Max equality-delete files whose keys are cached (LRU). |
| `neorunbase.iceberg.plan.cache.enabled` | `true` | Cache the per-snapshot file plan + do in-memory min/max pruning. |
| `neorunbase.iceberg.scan.threads` | `16` | Parallel scan pool for delete-bearing table reads. |
| `neorunbase.plan.cache.size` | `2000` | Coordinator SQL plan cache size (parsed non-aggregation SELECTs). |

## What stays in Iceberg

The index and caches are **acceleration structures, not a copy of the data**:

- Row data is never moved into NeorunBase storage; the index holds only keys and
  `(file, row)` locations.
- Other engines continue to read and write the table normally.
- A dropped index, a disabled index, or a cold cache only affects latency — never
  correctness. The serving query transparently falls back to scanning Iceberg.

## See also

- [Iceberg Integration](iceberg-integration.md) — sync, partitioning, multi-format reads.
- [Catalogs](catalogs.md) — registering and governing Iceberg catalogs.
