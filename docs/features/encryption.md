# Encryption at Rest

NeorunBase provides built-in encryption at rest to protect data stored on disk, ensuring that sensitive data is always encrypted without any application-level changes.

## Envelope Encryption

NeorunBase uses envelope encryption, a widely adopted encryption approach used by major cloud providers. Each shard is encrypted with its own unique Data Encryption Key (DEK), and DEKs are encrypted with a master key managed by the built-in Key Management Service (KMS).

## Built-in KMS

NeorunBase includes a built-in Key Management Service that:

- Generates and manages encryption keys
- Distributes keys securely across the cluster
- Synchronizes keys between Coordinators and Data Nodes automatically

### Managing keys

Keys are created and rotated from the Admin UI's **Security & KMS** page or the admin API
(`POST /admin/kms/create {"keyId": "..."}`, `POST /admin/kms/rotate/<keyId>`, `GET /admin/kms/list`,
`GET /admin/kms/status/<keyId>`). Creating a key ID that already exists is refused with **409** —
rotation (a new active version, the previous one retired but still decrypting) is always an explicit
action. Key IDs may contain letters, digits, `.`, `_` and `-`. The status endpoint reports each version's
number, state and creation time; key material is never returned. All KMS endpoints require an
administrator.

## What Is Encrypted

- **Row data**: Stored in append-only heap segment files on each Data Node, with AES-256-GCM applied per record using a per-segment Data Encryption Key.
- **RocksDB-resident metadata**: Row pointers, secondary indexes, and the change log are encrypted with the per-shard DEK.
- **Vector / ANN sidecars**: HNSW graph files use the same envelope-encryption pattern as row data.
- **Metadata store**: Table schemas and shard maps maintained by the Coordinator are encrypted.
- **Write-Ahead Log (WAL)**: WAL segments are encrypted record-by-record; the inner WAL record carries an additional CRC32 checksum so any tamper or partial decode is caught even before the GCM tag.
- **Internal communication**: Data transmitted between Coordinators and Data Nodes is encrypted using AES.

## Bitrot Detection

Every persistence layer carries strong on-read corruption detection out of the box:

- AES-GCM authentication tags reject any tampered or bit-rotted record on the heap and WAL paths.
- RocksDB's per-block CRC32C catches storage-side corruption on every read.
- An optional **bitrot scrubber** can be enabled per Data Node to proactively walk closed heap segments in the background, throttled to a configurable bytes-per-second budget so it never starves OLTP traffic. Findings are exposed via the Admin API for operator review.
- WAL recovery refuses to silently skip corrupted records: a structured corruption signal halts shard startup so the operator can investigate before any divergent state is created.

## Transparent to Clients

Encryption is fully transparent to clients. No changes to queries, connection settings, or application code are required. Data is encrypted when written to disk and decrypted when read, all handled internally by NeorunBase.

## In-Flight Encryption

### Internal ports accept cluster nodes only

Coordinators and Data Nodes talk to each other on their internal ports (`neorunbase.coordinator.internal.port`, `neorunbase.datanode.internal.port`). Every request is encrypted with the cluster's `internal-protocol` KMS key, and since 1.1.0 the receiving node **refuses a request that was not** - one sent in plaintext, or encrypted with another key. Possession of that key is what identifies a cluster node; the ports have no other authentication. The rule holds from the moment the port opens: while a node is still fetching its keys, only the key exchange gets through, and the keystore it carries is wrapped with the master key.

A refused request is answered with an error, never reaches a handler, and is logged (at most one line a second):

```text
Refused 3 unencrypted internal request(s), last from /10.0.0.9:51234: internal request DROP_TABLE refused: ...
```

Things to know:

- **Upgrading from a release before 1.1.0.** Older nodes send some requests in plaintext and are refused by 1.1.0 nodes. Replace all nodes in one step, or set `neorunbase.kms.internal.protocol.require.encrypted=false` on every node until the last one runs 1.1.0, then set it back to `true`. A node started with the rule off logs a warning.
- **Cross-site replication is not covered.** The peer site has its own KMS, so WAL batches between sites travel in plaintext and are not authenticated; a node without site replication configured refuses them. Protect that link on the network - see [Site Replication](site-replication.md#network-requirements).
- The internal ports should still be reachable from cluster nodes only. The rule stops requests from outside the cluster from being processed; it does not hide the ports, and a captured encrypted request is not protected against being sent again.

### Client connections

The mechanisms above all cover data **at rest** and the always-on internal protocol between Coordinators and Data Nodes. For client → Coordinator (PostgreSQL wire) traffic, NeorunBase exposes a separate, opt-in TLS surface that is enabled by uploading a certificate through the Admin UI and propagated cluster-wide without a restart. See [pg-wire TLS](pg-wire-tls.md) for the full feature.
