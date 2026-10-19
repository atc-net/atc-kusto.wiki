# 🌊 Working with Streaming Queries

A streaming query returns its rows one at a time, mapped with [`MapRecord`](#-custom-row-mapping), instead of as one array. Atc.Kusto provides two ways to run one.

## 📑 Contents

- [🤔 Direct or buffered?](#-direct-or-buffered)
- [⚡ Direct streaming](#-direct-streaming)
- [📦 Buffered streaming](#-buffered-streaming)
- [🌐 Returning a stream from a web API](#-returning-a-stream-from-a-web-api)
- [🚨 When a streaming query fails](#-when-a-streaming-query-fails)
- [🧭 Custom row mapping](#-custom-row-mapping)
- [⏩ Progressive mode](#-progressive-mode)

---

## 🤔 Direct or buffered?

| | Direct streaming (`ExecuteStreamingQuery`) | Buffered streaming (`ExecuteBufferedStreamingQuery`) |
| --- | --- | --- |
| First row | As soon as it is read from the response | After the whole result has been read |
| Memory | Atc.Kusto keeps no rows | Every row is held until you have read it |
| Header, schema, completion | No | Yes |
| When the query fails | Throws, possibly after some rows (see [below](#-when-a-streaming-query-fails)) | Doesn't throw: `Completion.HasErrors` |

Both take a `KustoStreamingQuery<T>`:

```csharp
public record CustomersStreamingQuery()
    : KustoStreamingQuery<Customer>;
```

---

## ⚡ Direct streaming

Direct streaming maps each row as it is read from the response and hands it to you; Atc.Kusto doesn't keep it. Use it for large results, or when you want the first rows as early as possible:

```csharp
await foreach (var customer in kustoProcessor.ExecuteStreamingQuery(
    new CustomersStreamingQuery(),
    cancellationToken))
{
    // Process each customer as it arrives
    Console.WriteLine($"{customer.FirstName} {customer.LastName}");
}
```

---

## 📦 Buffered streaming

Buffered streaming reads the **whole result** before `ExecuteBufferedStreamingQuery` returns, so every row is in memory at that point; `Rows` then hands them to you one at a time. In return you get the data-set header, the table schemas and the completion information. Use it when you need that information, not to save memory:

```csharp
var streamingResult = await kustoProcessor.ExecuteBufferedStreamingQuery(
    new CustomersStreamingQuery(),
    cancellationToken);

// Access metadata if needed
Console.WriteLine($"Has errors: {streamingResult.Completion?.HasErrors}");

// Stream the results
await foreach (var customer in streamingResult.Rows.WithCancellation(cancellationToken))
{
    Console.WriteLine($"{customer.FirstName} {customer.LastName}");
}
```

The `StreamingQueryResult<T>` has:

| Property | Description |
| --- | --- |
| `Rows` | The mapped rows, as an `IAsyncEnumerable<T>`. |
| `Header` | The data-set header (`KustoDataSetHeader`). |
| `TableSchemas` | The schema of each result table (`KustoTableSchema`). |
| `Completion` | The completion information (`KustoResultCompletion`), including `HasErrors` and `ErrorMessage`. |

`AtcStreamingQueryOptions.OptionalFrames` chooses which of these frames buffered streaming reads into its result. The default includes all of them; direct streaming ignores the setting.

---

## 🌐 Returning a stream from a web API

In a web API, you can return the stream directly. ASP.NET Core writes it as a JSON array while the rows arrive:

```csharp
app.MapGet(
    "/customers/stream",
    (IKustoProcessor processor, CancellationToken cancellationToken)
        => processor.ExecuteStreamingQuery(
            new CustomersStreamingQuery(),
            cancellationToken))
    .WithName("GetCustomersStream");
```

Once the first rows are sent, the status code can't change anymore: when the query fails halfway, the response is aborted instead of becoming a 500.

---

## 🚨 When a streaming query fails

**Direct streaming** throws the exception from the Kusto SDK, like [`ExecuteQuery`](Working-with-Queries#-when-a-query-fails). A failure can come after rows were already handed out, so code that writes rows somewhere as they arrive must be ready for a partial result.

**Buffered streaming** doesn't throw for a failing query (only for [cancellation](Working-with-Cancellation)). It returns a result with `Completion.HasErrors = true` and the error in `Completion.ErrorMessage`, and `Rows` is empty (or, when mapping a row failed, holds the rows mapped before it). Always check `Completion`:

```csharp
var result = await kustoProcessor.ExecuteBufferedStreamingQuery(
    new CustomersStreamingQuery(),
    cancellationToken);

if (result?.Completion?.HasErrors == true)
{
    logger.LogError("The query failed: {Error}", result.Completion.ErrorMessage);
    return;
}
```

### The result limit

A common failure for large results is Kusto's result limit: by default a query may return at most 500,000 rows or 64 MB. For a 600,000-row result, direct streaming hands out the first 500,000 rows and then throws `KustoServicePartialQueryFailureLimitsExceededException`; buffered streaming returns no rows and `HasErrors = true`. To read a larger result, set `NoTruncation` (or raise `TruncationMaxRecords`/`TruncationMaxSize`) in the [per-call query options](Working-with-Query-Options).

Streaming queries are not retried by Atc.Kusto (see [[Working with Retries]]).

---

## 🧭 Custom row mapping

By default each row is mapped the same way as a `KustoQuery<T>` result (columns matched to properties by name, case-insensitive), with the connection's [JSON serializer settings](Working-with-Configuration#-json-serializer-settings). To map a row yourself, override `MapRecord`. Read the values you need inside the method: the `IDataRecord` is only valid during the call. Return `null` to skip a row.

```csharp
public record CustomerNamesStreamingQuery()
    : KustoStreamingQuery<string>
{
    public override string? MapRecord(
        IDataRecord record,
        JsonSerializerOptions serializerOptions)
        => $"{record.GetString(record.GetOrdinal("FirstName"))} {record.GetString(record.GetOrdinal("LastName"))}";
}
```

---

## ⏩ Progressive mode

`AtcStreamingQueryOptions.ProgressiveEnabled` controls how Kusto packages the result. It is **off by default**.

- **Off**: Kusto sends each result table as one package, and Atc.Kusto reads it row by row as it arrives. The rows are always final.
- **On**: Kusto sends the table in chunks and may send a *preview* while the query is still running. A later chunk can **replace** the rows sent so far, for example when a `summarize` sends an early count and then the final one.

What happens when Kusto replaces rows:

| | Progressive off | Progressive on |
|---|---|---|
| **Direct streaming** (`ExecuteStreamingQuery`) | Final rows only | Rows are handed out immediately and can't be taken back: a replace after rows were returned ends the stream with an `InvalidOperationException` |
| **Buffered streaming** (`ExecuteBufferedStreamingQuery`) | Final rows only | The replace is applied before any row is handed out, so you get the final rows |

When to turn it on:

- Only for **long-running queries** where seeing a preview early is worth it, preferably with buffered streaming.
- Be careful with **aggregations** (`summarize`, `count`, `dcount`, `top` over large data) in direct streaming: they are the queries Kusto replaces.
- Plain `take`/`where`/`project` queries gain nothing: their rows arrive just as fast (often faster) with progressive mode off.

```csharp
var result = await kustoProcessor.ExecuteBufferedStreamingQuery(
    new SalesSummaryQuery(),
    new AtcStreamingQueryOptions { ProgressiveEnabled = true },
    cancellationToken);
```
