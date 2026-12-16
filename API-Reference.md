# 📖 API Reference

The public API of `Atc.Kusto`, grouped by what you use it for. Each section links to the page that explains it.

## 📑 Contents

- [🔌 Registration](#-registration)
- [🧩 Scripts](#-scripts)
- [🚀 IKustoProcessor](#-ikustoprocessor)
- [🏭 IKustoProcessorFactory](#-ikustoprocessorfactory)
- [🔧 Options](#-options)
- [📦 Query results](#-query-results)
- [📥 IKustoIngestor](#-ikustoingestor)
- [📋 Ingestion types](#-ingestion-types)
- [💓 Health checks](#-health-checks)
- [📡 Diagnostics](#-diagnostics)
- [🧰 Extension methods](#-extension-methods)

---

## 🔌 Registration

`ServiceCollectionExtensions` (namespace `Atc.Kusto`), see [[Working with Configuration]].

```csharp
IServiceCollection ConfigureAzureDataExplorer(
    this IServiceCollection services,
    Uri hostAddress,
    string databaseName,
    TokenCredential tokenCredential,
    string? configurationName = null);

IServiceCollection ConfigureAzureDataExplorer(
    this IServiceCollection services,
    AtcKustoOptions kustoOptions,
    string? configurationName = null);

IServiceCollection ConfigureAzureDataExplorer(
    this IServiceCollection services,
    Action<AtcKustoOptions> configureOptions,
    string? configurationName = null);
```

`configurationName` registers a named connection; without it, the default connection is configured. Registers `IKustoProcessor`, `IKustoProcessorFactory`, `IKustoIngestor`, `IKustoClusterDiagnosticsHealthCheck`, and `TimeProvider.System` unless a `TimeProvider` is already registered.

---

## 🧩 Scripts

See [[Working with Queries]], [[Working with Commands]] and [[Working with Streaming Queries]].

| Type | Description |
| --- | --- |
| `KustoScript` | Abstract base record: loads the embedded `.kusto` file with the same name (`GetQueryText()`) and turns the record's properties into query parameters (`GetParameters()`). Both are virtual. |
| `KustoCommand` | A command without output. Implements `IKustoCommand`. |
| `KustoCommand<T>` | A command whose rows are returned as `T[]`. Implements `IKustoCommand<T[]>`. |
| `KustoDatabaseScriptCommand` | Runs several commands with `.execute database script`. Takes the script and a `KustoScriptErrorMode`, and returns `KustoDatabaseScriptCommandResult[]`. See [Running several commands as a script](Working-with-Commands#-running-several-commands-as-a-script). |
| `KustoQuery<T>` | A query whose rows are returned as `T[]`. Implements `IKustoQuery<T[]>`. |
| `KustoStreamingQuery<T>` | A query whose rows are returned one at a time. Override `MapRecord(IDataRecord, JsonSerializerOptions)` to map a row yourself; return `null` to skip it. |
| `IKustoQuery<T>` | Implement `T? ReadResult(IDataReader reader, JsonSerializerOptions serializerOptions)` to read the result yourself. |
| `IKustoCommand<T>` | The same for a command that returns rows. |
| `IKustoCommand`, `IKustoStreamingQuery<T>`, `IKustoScript` | The interfaces behind the base types. |

---

## 🚀 IKustoProcessor

Injected for the default connection, or created with `IKustoProcessorFactory`.

```csharp
Task ExecuteCommand(
    IKustoCommand command,
    AtcCommandOptions? options,                     // optional overload
    CancellationToken cancellationToken = default);

Task<T?> ExecuteCommand<T>(
    IKustoCommand<T> command,
    AtcCommandOptions? options,                     // optional overload
    CancellationToken cancellationToken = default);

Task<T?> ExecuteQuery<T>(
    IKustoQuery<T> query,
    AtcQueryOptions? options,                       // optional overload
    CancellationToken cancellationToken = default);

Task<PagedResult<T>?> ExecutePagedQuery<T>(
    IKustoQuery<IReadOnlyList<T>> query,
    string? sessionId,
    int? pageSize,
    string? continuationToken,
    AtcPagedQueryOptions? options,                  // optional overload
    CancellationToken cancellationToken = default);

IAsyncEnumerable<T> ExecuteStreamingQuery<T>(
    IKustoStreamingQuery<T> query,
    AtcStreamingQueryOptions? options,              // optional overload
    CancellationToken cancellationToken = default);

Task<StreamingQueryResult<T>?> ExecuteBufferedStreamingQuery<T>(
    IKustoStreamingQuery<T> query,
    AtcStreamingQueryOptions? options,              // optional overload
    CancellationToken cancellationToken = default);
```

Each method with an `options` parameter also has an overload without it.

| Method | Retried | Throws on failure | Page |
| --- | --- | --- | --- |
| `ExecuteCommand` | Only when throttled, with `ThrottledRetryDelays` set | Yes | [[Working with Commands]] |
| `ExecuteQuery` | Yes | Yes, after the retries | [[Working with Queries]] |
| `ExecutePagedQuery` | Yes, every page | Yes; `null` only for an unreadable continuation token | [[Working with Paged Queries]] |
| `ExecuteStreamingQuery` | No | Yes, possibly after some rows | [[Working with Streaming Queries]] |
| `ExecuteBufferedStreamingQuery` | No | No: `Completion.HasErrors` | [[Working with Streaming Queries]] |

All of them throw `OperationCanceledException` when your token is cancelled (see [[Working with Cancellation]]).

---

## 🏭 IKustoProcessorFactory

```csharp
IKustoProcessor Create(
    string? connectionName = null,
    string? databaseName = null);
```

Creates a processor for a named connection and/or another database. See [Named connections and per-call databases](Working-with-Configuration#-named-connections-and-per-call-databases).

---

## 🔧 Options

The options classes are in namespace `Atc.Kusto.Options`.

### AtcKustoOptions

The connection settings. See the [AtcKustoOptions reference](Working-with-Configuration#-atckustooptions-reference).

| Member | Type | Default |
| --- | --- | --- |
| `HostAddress` | `Uri?` | |
| `DatabaseName` | `string?` | |
| `Credential` | `TokenCredential?` | |
| `ConnectionString` | `string?` | |
| `DefaultIngestionMode` | `IngestionMode` | `ManagedStreaming` |
| `IngestUploadContainers` | `IList<Uri>` | empty |
| `PagedResultExpiration` | `TimeSpan` | 1 hour |
| `SerializerOptions` | `JsonSerializerOptions` (read-only) | camelCase defaults |
| `ConfigureSerializerOptions(Action<JsonSerializerOptions>)` | method | |
| `ConvertEmptyNullableStringsToNull` | `bool` | `false` |

### AtcQueryOptions and AtcStreamingQueryOptions

Both derive from `AtcQueryOptionsBase`. See [[Working with Query Options]].

| Member | Type | Default | On |
| --- | --- | --- | --- |
| `QueryTimeout` | `TimeSpan?` | cluster default (~4 minutes) | both |
| `QueryTakeMaxRecords` | `long?` | | both |
| `NoTruncation` | `bool` | `false` | both |
| `TruncationMaxRecords` | `long?` | | both |
| `TruncationMaxSize` | `long?` | | both |
| `EnableServerSideCancellation` | `bool` | `true` | both |
| `ProgressiveEnabled` | `bool` | `false` | streaming |
| `OptionalFrames` | `FrameHeaders` | `None` (buffered streaming reads all frames) | streaming |

`FrameHeaders` is a flags enum: `None`, `DataSetHeader`, `TableHeader`, `CompletionSummary`, `All`.

### AtcCommandOptions

See [Command options](Working-with-Commands#-command-options).

| Member | Type | Default |
| --- | --- | --- |
| `CommandTimeout` | `TimeSpan?` | cluster default (10 minutes) |
| `LogQueryParameters` | `bool` | `false` |
| `ThrottledRetryDelays` | `IReadOnlyList<TimeSpan>?` | `null` (not retried) |

### AtcPagedQueryOptions

| Member | Type | Default |
| --- | --- | --- |
| `IncludeTotalCount` | `bool` | `false` |

---

## 📦 Query results

| Type | Members |
| --- | --- |
| `PagedResult<T>` | `IReadOnlyList<T> Items`, `string? ContinuationToken`, `long? TotalCount` |
| `StreamingQueryResult<T>` | `IAsyncEnumerable<T> Rows`, `KustoDataSetHeader? Header`, `IList<KustoTableSchema>? TableSchemas`, `KustoResultCompletion? Completion` |
| `KustoDataSetHeader` | `string Version`, `bool IsProgressive` |
| `KustoTableSchema` | `string TableName`, `IReadOnlyList<KustoColumn> Columns` |
| `KustoColumn` | `string Name`, `string Type` |
| `KustoResultCompletion` | `bool HasErrors`, `string? ErrorMessage`, `IList<KustoTableCompletionInfo>? TableCompletions` |
| `KustoTableCompletionInfo` | `string TableName`, `long RowCount`, `string? Exception` |

---

## 📥 IKustoIngestor

See [[Working with Ingestion]].

```csharp
Task<KustoIngestionResult> IngestAsync<T>(
    IEnumerable<T> rows,
    KustoIngestTarget target,
    JsonSerializerOptions? serializerOptions = null,
    CancellationToken cancellationToken = default);

Task<KustoIngestionResult> IngestAsync(
    Stream data,
    KustoIngestTarget target,
    CancellationToken cancellationToken = default);

Task<KustoIngestionResult> IngestFromBlobAsync(
    Uri blobUri,
    KustoIngestTarget target,
    CancellationToken cancellationToken = default);

Task<KustoIngestionOperationResult> GetIngestionStatusAsync(
    string operationHandle,
    string? connectionName = null,
    CancellationToken cancellationToken = default);
```

The ingest methods return failures as `Status = Failed` instead of throwing. `GetIngestionStatusAsync` throws `KustoIngestionException` when the status can't be read.

---

## 📋 Ingestion types

| Type | Members |
| --- | --- |
| `KustoIngestTarget` | `TableName`, `Format`, `MappingReference`, `Mode`, `ConnectionName`, `DatabaseName`, `EnableTracking` (see [KustoIngestTarget](Working-with-Ingestion#-kustoingesttarget)) |
| `KustoIngestionResult` | `Status`, `Mode`, `OperationId`, `OperationHandle`, `ErrorMessage`, `IsSuccess`, `EnsureSuccess()` |
| `KustoIngestionOperationResult` | `OperationId`, `Status`, `IsCompleted`, `InProgressCount`, `SucceededCount`, `FailedCount`, `CancelledCount`, `StartTime`, `LastUpdateTime`, `Errors` |
| `KustoIngestionOperationError` | `ErrorCode`, `IsTransient`, `Details` |
| `KustoIngestionException` | Thrown by `EnsureSuccess()` and `GetIngestionStatusAsync`; `Result` holds the failed `KustoIngestionResult`, when there is one |

| Enum | Values |
| --- | --- |
| `IngestionMode` | `Streaming`, `ManagedStreaming`, `Queued` |
| `KustoIngestFormat` | `MultiJson`, `Json`, `Csv`, `Tsv` |
| `KustoIngestionStatus` | `Succeeded`, `Queued`, `Skipped`, `Failed` |
| `KustoIngestionOperationStatus` | `InProgress`, `Succeeded`, `PartialSuccess`, `Failed`, `Cancelled` |

---

## 💓 Health checks

Namespace `Atc.Kusto.HealthChecks`, see [[Working with Health Checks]].

```csharp
IHealthChecksBuilder AddKustoClusterDiagnosticsHealthCheck(
    this IHealthChecksBuilder builder,
    string name = "kusto",
    string? connectionName = null,
    string? databaseName = null,
    HealthStatus? failureStatus = null,
    IEnumerable<string>? tags = null,
    TimeSpan? timeout = null);

// IKustoClusterDiagnosticsHealthCheck
Task<KustoHealthCheckResult> CheckHealthAsync(
    string? connectionName = null,
    string? databaseName = null,
    CancellationToken cancellationToken = default);
```

`KustoHealthCheckResult`: `IsHealthy`, `NotHealthyReason`, `IsAttentionRequired`, `AttentionRequiredReason`, `IsScaleOutRequired`, `Duration`.

---

## 📡 Diagnostics

`KustoDiagnostics` (namespace `Atc.Kusto.Diagnostics`), see [[Working with Telemetry]].

| Member | Value |
| --- | --- |
| `SourceName` | `"Atc.Kusto"`, the activity source to add to your OpenTelemetry tracing |

The span names (`kusto.query`, `kusto.command`, `kusto.streaming`, `kusto.ingest`) and attribute names are listed on [[Working with Telemetry]].

---

## 🧰 Extension methods

`DataReaderExtensions` (namespace `Atc.Kusto`), for your own `ReadResult` and `MapRecord` implementations. All of them require the connection's serializer settings, which are passed to `ReadResult` and `MapRecord`.

```csharp
T[] ReadObjects<T>(this IDataReader reader, JsonSerializerOptions options);
T[] ReadObjectsFromNextResult<T>(this IDataReader reader, JsonSerializerOptions options);
T ReadObject<T>(this IDataRecord record, JsonSerializerOptions options);
```
