# License

NeorunBase judges its own license. It needs nothing outside the cluster to do so: a license key is
verified offline with a public key built into the product.

## Evaluation

A new cluster runs for **30 days** from its first start without a license key, with every feature.
The first start is recorded in the cluster metadata, which is encrypted at rest with the metadata KMS key
and kept on every coordinator. Moving a server's clock back does not extend the evaluation: the cluster
also records the latest time it has seen and never judges by an earlier one.

## What happens when the license ends

When the evaluation is over, or a license key has expired:

| Keeps working | Refused until a key is entered |
| --- | --- |
| `SELECT`, `SHOW`, `EXPLAIN`, `SET` / `RESET`, transaction control | `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `COPY` and every DDL (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`, ...) |
| The whole admin console, including IAM, KMS, TLS, SSO and catalog settings | Starting an Iceberg sync, an Iceberg load, WAP publish / cherry-pick |
| Taking a backup (so the data can always be taken out) | Starting a Kafka consumer group, restoring a backup |
| Stopping a running job | Rebalance, reshard, changing a table's replicas, creating a schema, CSR compaction |

A refused statement or request answers with a message that starts with `license expired` and says what
to do. While the license is expired, the periodic Iceberg sync pauses and running Kafka consumer groups
are stopped; start the groups again once a key is entered.

## Entering a license key

In the admin console, open **License** (Governance), paste the key and choose **Install key**. The key is
verified on the leader and stored in the cluster metadata; every coordinator takes it at once, **without a
restart**. Writes are accepted again immediately.

A key is refused, and the current license is kept, when:

- it is for another product (`this license key is for '<product>', not for NeorunBase`),
- its signature does not verify (a changed or made-up key),
- it has already expired.

The key can also be given at installation, in `neorunbase.properties` of the coordinators:

```properties
neorunbase.license.key=<license key>
```

The leader verifies it at startup and stores it like a key entered in the console, so it stays after the
setting is removed. An invalid key there is logged and ignored. A key entered later in the console replaces
it.

The API is `GET /admin/api/license` (any signed-in user; it is what the console banner shows) and
`POST /admin/api/license` with `{"key": "..."}` (administrators). The key is never returned.

## Warnings

From 30 days before a license key ends, and throughout the evaluation, the console shows a banner on every
page, `GET /admin/api/license` answers `"warning": true` with the days left, and the leader logs a warning
once a day (an error once expired). A perpetual key (no expiry) never warns.

## Configuration

| Property | Default | Description |
| --- | --- | --- |
| `neorunbase.license.key` | (empty) | A license key to install at startup (see above). |
| `neorunbase.license.check.interval.ms` | `3600000` | How often the leader records the time it has seen, takes a key from `neorunbase.license.key`, and logs the license state. |
