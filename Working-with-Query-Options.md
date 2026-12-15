# 🎛️ Working with Query Options

Query options can be set per call with `AtcQueryOptions` (for `ExecuteQuery`) or `AtcStreamingQueryOptions` (for streaming queries). Paged queries don't take these options. Commands have their own [command options](#-command-options).

## 📚 Options

| Option | Kusto request property | What it does |
| --- | --- | --- |
| `QueryTimeout` | `servertimeout` | How long the cluster runs the query before it times out. Default: the cluster's default, about 4 minutes. |
| `QueryTakeMaxRecords` | `query_take_max_records` | Returns at most this many rows. The rest is dropped silently, without an error. |
| `NoTruncation` | `notruncation` | Lifts the result limit of 500,000 rows or 64 MB. |
| `TruncationMaxRecords` | `truncationmaxrecords` | Changes the row limit. |
| `TruncationMaxSize` | `truncationmaxsize` | Changes the size limit, in bytes. |
| `EnableServerSideCancellation` | | Sends `.cancel query` when your token is cancelled (default `true`, see [[Working with Cancellation]]). |

`AtcStreamingQueryOptions` also has:

| Option | What it does |
| --- | --- |
| `ProgressiveEnabled` | Lets Kusto send the result in chunks, with previews it may replace (default `false`). See [Progressive mode](Working-with-Streaming-Queries#-progressive-mode). |
| `OptionalFrames` | Which frames buffered streaming reads into its result: data-set header, table headers, completion summary. The default includes all of them; direct streaming ignores it. |

A query that goes over the result limit fails: see [When a streaming query fails](Working-with-Streaming-Queries#-when-a-streaming-query-fails) for what that looks like.

---

## ⏱️ Query timeout

`QueryTimeout` limits how long the Kusto cluster executes your query before timing out:

```csharp
var options = new AtcQueryOptions
{
    QueryTimeout = TimeSpan.FromMinutes(10), // Extend timeout for long-running queries
};

var result = await processor.ExecuteQuery(
    new LongRunningQuery(),
    options,
    cancellationToken);
```

For streaming queries:

```csharp
var options = new AtcStreamingQueryOptions
{
    QueryTimeout = TimeSpan.FromMinutes(10),
};

await foreach (var row in processor.ExecuteStreamingQuery(new LargeDataQuery(), options, cancellationToken))
{
    // Process rows
}
```

**Default behaviour:** when `QueryTimeout` is not set (`null`), the Kusto server default timeout of approximately 4 minutes applies.

---

## 📏 Reading more than 500,000 rows

```csharp
var options = new AtcStreamingQueryOptions
{
    NoTruncation = true,
};

await foreach (var row in processor.ExecuteStreamingQuery(new LargeDataQuery(), options, cancellationToken))
{
    // Process rows
}
```

For large results, prefer direct streaming: it doesn't keep the rows in memory (see [[Working with Streaming Queries]]).

---

## 🛠 Command options

`ExecuteCommand` takes an `AtcCommandOptions`:

| Option | Kusto request property | What it does |
| --- | --- | --- |
| `CommandTimeout` | `servertimeout` | How long the cluster runs the command before it times out. Default: the Kusto default for management commands, 10 minutes. At most 1 hour. |
| `LogQueryParameters` | `query_log_query_parameters` | Logs the values of the command's query parameters. `.show commands` and `.show commands-and-queries` then show them under `Parameters` in the `ClientRequestProperties` column; without it they show `*****`. Default `false`. |
| `ThrottledRetryDelays` | | How long to wait before each retry when the cluster throttles the command. Default `null`: the command is sent once. See [Retrying throttled commands](#retrying-throttled-commands). |

```csharp
var options = new AtcCommandOptions
{
    CommandTimeout = TimeSpan.FromMinutes(30),
    LogQueryParameters = true,
};

await processor.ExecuteCommand(
    new AppendDailyTotalsCommand(fromUtc, toUtc, deviceIds),
    options,
    cancellationToken);
```

> ⚠️ `LogQueryParameters` stores the values on the cluster, so leave it off for sensitive parameters.

### Retrying throttled commands

A cluster limits how many ingestion and export commands run at the same time (`.show capacity`); on the smallest clusters the ingestion limit can be 1. A command over the limit, such as a `.set-or-append` while another ingestion runs, is rejected with a `KustoRequestThrottledException`. Set `ThrottledRetryDelays` to wait and send it again:

```csharp
var options = new AtcCommandOptions
{
    ThrottledRetryDelays =
    [
        TimeSpan.FromSeconds(15),
        TimeSpan.FromSeconds(30),
        TimeSpan.FromMinutes(1),
    ],
};
```

- The number of waits is the number of retries, so this command is sent at most four times. If it's still throttled after that, the `KustoRequestThrottledException` is thrown.
- Only a command that the cluster rejected before running it is retried. After any other failure, such as a timeout, the command may have run, so sending it again could write the data twice.
- A script (`.execute database script`) that stops at a throttled command is not retried, because the commands before it have already run.
- A used-up [resource quota](https://learn.microsoft.com/kusto/management/request-rate-limit-policy) (`KustoQuotaExceededException`) is not retried.
- `CommandTimeout` applies to each try, and the waits come on top.
- Each retry is logged as a warning. Cancelling your token during a wait stops without sending the command again.

See Microsoft's [capacity policy](https://learn.microsoft.com/kusto/management/capacity-policy#management-commands-throttling) documentation for the commands that have a limit.
