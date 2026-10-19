# ⬆️ Upgrading to v4

4.0 requires .NET 10, changes a few extension points, and changes how failures and cancellation are reported. Go through this list when you upgrade from 3.x.

## 📑 Contents

- [🔧 Changes that need code changes](#-changes-that-need-code-changes)
- [🔄 Changes in behaviour](#-changes-in-behaviour)
- [🆕 New in 4.0](#-new-in-40)

---

## 🔧 Changes that need code changes

### .NET 10 is required

4.0 targets `net10.0` (3.x targeted `net9.0`), so an app on .NET 9 has to move to .NET 10 before it can use 4.0. The `atc-kusto` CLI tool also needs the .NET 10 runtime.

### Custom `ReadResult` implementations

`IKustoQuery<T>.ReadResult` gets the connection's [JSON serializer settings](Working-with-Configuration#-json-serializer-settings) as a second parameter, and `ReadObjects<T>` and `ReadObjectsFromNextResult<T>` (like the new `ReadObject<T>`) require them. Queries that inherit `KustoQuery<T>` need no change.

```csharp
// 3.x
public Team? ReadResult(IDataReader reader)
    => reader.ReadObjects<Team>().FirstOrDefault();

// 4.0
public Team? ReadResult(
    IDataReader reader,
    JsonSerializerOptions serializerOptions)
    => reader
        .ReadObjects<Team>(serializerOptions)
        .FirstOrDefault();
```

### Custom row mapping in streaming queries

`MapDataRow(DataRow row)` is now `MapRecord(IDataRecord record, JsonSerializerOptions serializerOptions)` (see [Custom row mapping](Working-with-Streaming-Queries#-custom-row-mapping)):

- `row["Name"]` becomes `record["Name"]`;
- `row.Field<T>("Name")` becomes `(T)record["Name"]`, or one of the typed getters, such as `record.GetString(...)`;
- a null value is `DBNull.Value`, so check `record.IsDBNull(...)` first;
- the record is only valid during the call, so read the values you need inside the method.

```csharp
// 3.x
public override string? MapDataRow(DataRow row)
    => $"{row["FirstName"]} {row["LastName"]}";

// 4.0
public override string? MapRecord(
    IDataRecord record,
    JsonSerializerOptions serializerOptions)
    => $"{record["FirstName"]} {record["LastName"]}";
```

### Your own implementations of `IKustoProcessor` or `IScriptHandlerFactory`

`IKustoProcessor` has a new `ExecutePagedQuery` overload with `AtcPagedQueryOptions`, and the paged `IScriptHandlerFactory.Create` has a new optional `options` parameter. Add them to your implementation. Mocks, for example with NSubstitute, need no change.

---

## 🔄 Changes in behaviour

### Failing queries throw

In 3.x, `ExecuteQuery` and page 2 or later of `ExecutePagedQuery` logged the error and returned `null`, so a failing query looked like a query without rows. In 4.0 they throw the exception once the retries are used up (usually, but not always, a `KustoException`), on every page and also without a page size.

Check code that treats `null` as "no data": `null` now only means that your own `ReadResult` returned `null`, or (paged) that the continuation token can't be read. See [When a query fails](Working-with-Queries#-when-a-query-fails).

### Cancellation throws `OperationCanceledException`

In 3.x, when your token was cancelled, the Kusto SDK's cancel errors were logged and the query returned `null`. In 4.0 queries, paged queries and streaming queries end with an `OperationCanceledException`, with the SDK's error as `InnerException`. See [[Working with Cancellation]].

### The health check throws when its token is cancelled

In 3.x, `IKustoClusterDiagnosticsHealthCheck.CheckHealthAsync` and the registered health check reported a cancelled check as an unhealthy cluster. In 4.0 they throw `OperationCanceledException`, so ASP.NET Core reports a timeout as a timeout and stops quietly on shutdown. See [[Working with Health Checks]].

### Progressive mode is off by default

In 3.x, `AtcStreamingQueryOptions.ProgressiveEnabled` was on, and rows that Kusto replaced were added to the earlier ones, which gave duplicate and partial rows for aggregations. In 4.0 it is off. To turn it on, set `ProgressiveEnabled = true`; see [Progressive mode](Working-with-Streaming-Queries#-progressive-mode) for how replaced rows are handled.

### Continuation tokens have a new format

In 3.x the token contained the name of the stored result. In 4.0 it looks like `v2;{nonce};{itemsReturned}`, and the name is calculated on the server (see [Continuation tokens](Working-with-Paged-Queries#-continuation-tokens)). `ExecutePagedQuery` returns `null` for a token from 3.x, so a client that is paging during the upgrade starts again from page 1.

### Other changes you may notice

- `ExecutePagedQuery` throws `ArgumentOutOfRangeException` for a page size below 1.
- A page requested after the stored result has expired runs the query again, instead of failing. Sort paged queries with an `order by` (see [When the stored result has expired](Working-with-Paged-Queries#-when-the-stored-result-has-expired)).
- Page 1 of a paged query is also retried on temporary errors.

---

## 🆕 New in 4.0

Not breaking, but worth knowing when you upgrade:

| Feature | Page |
| --- | --- |
| `IKustoIngestor`: ingest rows, streams and blobs, and track queued ingestion | [[Working with Ingestion]] |
| Each connection has its own JSON serializer settings (`ConfigureSerializerOptions`) | [[Working with Configuration]] |
| Paged queries can return the total count (`AtcPagedQueryOptions.IncludeTotalCount`) | [[Working with Paged Queries]] |
| The lifetime of stored query results is configurable (`AtcKustoOptions.PagedResultExpiration`) | [[Working with Paged Queries]] |
| Retries and reported durations use the `TimeProvider` registered in dependency injection | [[Working with Retries]] |
| `ConfigureAzureDataExplorer` registers `IKustoClusterDiagnosticsHealthCheck`, so you can inject it to check a cluster from your own code | [[Working with Health Checks]] |
