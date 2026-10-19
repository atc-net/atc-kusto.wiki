# 📡 Working with Telemetry

Atc.Kusto supports opt-in OpenTelemetry tracing. When enabled, the library emits spans for queries, commands, streaming queries and ingestion, which any OpenTelemetry-compatible backend can collect.

## 🔧 Enabling telemetry

Add the Atc.Kusto activity source to your OpenTelemetry configuration:

```csharp
using Atc.Kusto.Diagnostics;

builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddSource(KustoDiagnostics.SourceName));
```

> 💡 **Zero overhead when disabled:** if you don't add `KustoDiagnostics.SourceName` to your OpenTelemetry configuration, no activities are created and there is no performance overhead.

---

## 📊 Activity spans

| Span | Created by |
| --- | --- |
| `kusto.query` | `ExecuteQuery` (also the health check) |
| `kusto.command` | `ExecuteCommand` |
| `kusto.streaming` | `ExecuteStreamingQuery` and `ExecuteBufferedStreamingQuery` |
| `kusto.ingest` | `IngestAsync` and `IngestFromBlobAsync` (not for `Skipped` ingestions, which don't contact the cluster) |

Paged queries (`ExecutePagedQuery`) don't create spans. A span's status is `Error` when the operation failed.

---

## 🏷️ Span attributes

| Attribute | Spans | Value |
| --- | --- | --- |
| `db.statement` | `kusto.query`, `kusto.command`, `kusto.streaming` | The query or command text |
| `kusto.ingest.database` | `kusto.ingest` | The target database |
| `kusto.ingest.table` | `kusto.ingest` | The target table |
| `kusto.ingest.mode` | `kusto.ingest` | The resolved ingestion mode |
| `kusto.ingest.status` | `kusto.ingest` | The result's `Status` (`Succeeded`, `Queued` or `Failed`) |
| `kusto.ingest.operation_id` | `kusto.ingest` | The service's operation id, when the ingestion was accepted |

> ⚠️ `db.statement` contains the full query text. Query parameters are sent separately and are not part of it, but keep this in mind if your query text itself contains sensitive values.
