# OpenTelemetry Export

NeorunBase can send its own logs, traces and metrics to any receiver that speaks **OpenTelemetry (OTLP over HTTP)**: Ontul
Telemetry, an OpenTelemetry Collector, or another product. It is **off by default**.

## Turning it on

Open **OpenTelemetry Export** in the admin console as an administrator.

| Field | |
|---|---|
| **Endpoint** | Base address of the receiver, such as `http://ontul.example:4318`. `/v1/logs`, `/v1/traces` and `/v1/metrics` are added |
| **Token** | Sent as `Authorization: Token …`. A value with a space is sent as it is (`Bearer …`). Stored encrypted and never shown again; enter it anew when the endpoint changes |
| **Logs**, **Traces**, **Metrics** | What to send |
| **Least severe log level** | What is below is not sent. The log files do not change |
| **Share of traces** | Share of traces sent, 0 to 1 |
| **Metrics every (seconds)** | Seconds between two sends |

**Send a test line** sends one log line with what is on the screen and shows the receiver's answer. **Save** applies to every
node without a restart, and the table below shows for each node what was sent, what was dropped and the last error.

For Ontul Telemetry, use the token of an Ontul access key whose user is allowed `telemetry:Write` on
`telemetry:signal:*`.

## What is sent

- **Traces**: each statement on the coordinator and its parts on the data nodes. The SQL REST endpoints go on with the trace of a `traceparent` header.
- **Metrics**: number and duration of statements and of requests between the nodes.
- **Logs**: the log lines of coordinators and data nodes; parts that handle rows send only the fixed text of a line.

SQL is sent with every value replaced by `?`. Rows, bind values and error texts are not sent.

!!! note
    Turn the export on only when all nodes run the same version. On a cluster with many short queries, lower the sample
    ratio.

## When the receiver is slow or down

NeorunBase never waits for it. Data is queued in memory up to a fixed size and tried again for a while; what does not fit is
dropped and counted on the screen. The local log files stay complete.

## Settings

The keys `neorunbase.otel.export.*` in `neorunbase.properties` are the defaults until something is saved on the console.

| Key | Default |
|---|---|
| `neorunbase.otel.export.enabled` | `false` |
| `neorunbase.otel.export.endpoint`, `neorunbase.otel.export.token` | empty |
| `neorunbase.otel.export.logs`, `neorunbase.otel.export.traces`, `neorunbase.otel.export.metrics` | `true` |
| `neorunbase.otel.export.logLevel` | `INFO` |
| `neorunbase.otel.export.sampleRatio` | `1` |
| `neorunbase.otel.export.metricsIntervalSeconds` | `60` |
