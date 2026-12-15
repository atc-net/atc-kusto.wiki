# ❓ FAQ & Troubleshooting

Common problems and questions when using Atc.Kusto.

## 📑 Contents

- [🔧 Common Issues](#-common-issues)
- [💬 Frequently Asked Questions](#-frequently-asked-questions)
- [🆘 Getting Help](#-getting-help)

---

## 🔧 Common Issues

### 📥 Ingestion

#### 🚨 Streaming fails with `StreamingIngestionPolicyNotEnabled`, although the policy is enabled

`.show table MyTable policy streamingingestion` says `"IsEnabled": true`, but `Streaming` ingestion fails with `BadRequest_StreamingIngestionPolicyNotEnabled`, and `ManagedStreaming` returns `Queued` instead of `Succeeded`.

**Cause:** the change hasn't reached the cluster's streaming ingestion yet. According to Microsoft, a streaming ingestion policy can take up to two minutes to take effect, and new tables and ingestion mappings up to five minutes.

**Fix:** wait a few minutes, or clear the cache right after the setup:

```kql
.clear cache streaming ingestion schema
```

Also check that streaming ingestion is enabled on the cluster itself (in the portal: the cluster → Configurations → Streaming ingestion). Microsoft's free clusters have it enabled.

#### 🚨 `ManagedStreaming` returns `Queued` instead of `Succeeded`

That's the managed streaming fallback: the payload was too large for streaming, streaming failed with transient errors, or streaming isn't enabled for the table (see above). The data still arrives, after the queued batching delay. Use `Streaming` if the call must fail instead. See [Ingestion modes](Working-with-Ingestion#-ingestion-modes).

#### 🚨 Rows arrive, but some columns are empty

The JSON property names don't match the ingestion mapping's paths, which are **case-sensitive**. Kusto doesn't report this as an error. By default, rows are written with camelCase names (`SerialNumber` → `"serialNumber"`), so the mapping needs `$.serialNumber`. See [JSON property names and ingestion mappings](Working-with-Ingestion#-json-property-names-and-ingestion-mappings).

#### 🚨 The ingestion failed, but nothing threw

`IngestAsync` returns failures as `Status = Failed` with an `ErrorMessage`; it doesn't throw for them. Check `result.IsSuccess`, or call `result.EnsureSuccess()`. See [Checking the result](Working-with-Ingestion#-checking-the-result).

#### 🚨 Queued rows don't show up

Queued ingestion is batched by the cluster: by default it can take up to 5 minutes (the batching policy decides). Check again later, or track the ingestion with `EnableTracking` and `GetIngestionStatusAsync`. If the rows never arrive, look for failures:

```kql
.show ingestion failures
| where Table == "MyTable"
```

#### 🚨 `InvalidOperationException` on the first ingestion

The connection has no `HostAddress`, or no `Credential` for an address that is not `http://`. A connection configured with only a `ConnectionString` can query, but not ingest.

---

### 🔎 Queries

#### 🚨 A large query fails with `KustoServicePartialQueryFailureLimitsExceededException`

Kusto limits a result to 500,000 rows or 64 MB by default. Direct streaming hands out the rows up to the limit and then throws; buffered streaming returns no rows and `Completion.HasErrors = true`. Set `NoTruncation` (or raise `TruncationMaxRecords`/`TruncationMaxSize`) in the [query options](Working-with-Query-Options).

#### 🚨 A query fails only after about 20 seconds

Temporary errors are retried 3 times (after 3, 6 and 12 seconds). Sign-in failures are always retried, because a temporary one can't be told apart from a wrong credential. Errors that retrying can't fix, such as a misspelled column, fail at once. See [[Working with Retries]].

#### 🚨 A command fails with `KustoRequestThrottledException`

The cluster is already running as many commands of that kind as it allows, e.g. one ingestion at a time on the smallest clusters. Set `ThrottledRetryDelays` to wait and try again. See [Retrying throttled commands](Working-with-Query-Options#retrying-throttled-commands).

#### 🚨 A paged query repeats or skips rows

The stored result expired and the query ran again, on data that has changed in the meantime. Sort paged queries with an `order by` that includes a unique column. See [When the stored result has expired](Working-with-Paged-Queries#-when-the-stored-result-has-expired).

#### 🚨 A `string?` property is `""` instead of `null`

Kusto's `string` type has no null, so a missing value arrives as `""`. Turn on `ConvertEmptyNullableStringsToNull` to map it to `null` for nullable `string` properties. See [Empty strings as null](Working-with-Configuration#empty-strings-as-null).

---

### 🔍 Analyzer

#### 🚨 ATCK301 although the `.kusto` file exists

The analyzer can't see the file: add it as an `AdditionalFiles` item, as well as an `EmbeddedResource`. See [[Analyzer Rules]].

#### 🚨 Warning CS9057 and the ATCK rules don't run

CS9057 means the compiler is older than the Roslyn version the analyzer was built against, so it skips the analyzer. The analyzer targets Roslyn 4.14, which every .NET 10 SDK supports. If you see it, check which SDK or Visual Studio version builds the project.

---

### 🖥️ CLI

#### 🚨 The CLI uses another account than expected

The CLI signs in with `DefaultAzureCredential`, which uses the first source that has a signed-in account (environment variables, managed identity, Visual Studio, Azure CLI, …). With several accounts signed in through different tools, it may not be the one `az login` uses. A query against a table that only the other account can read then fails.

#### 🚨 A query passes local validation but fails on the cluster

The local check only finds syntax errors. An unknown table or column (a semantic error) is only reported by the cluster.

---

## 💬 Frequently Asked Questions

### ❔ Which .NET versions are supported?

Atc.Kusto 4.0 and later target `net10.0`, so they need .NET 10 or later. 3.x targeted .NET 9. See [[Upgrading to v4]].

### ❔ Do I need a separate package for the analyzer?

No. The analyzer is bundled in the `Atc.Kusto` package and runs as soon as you reference it.

### ❔ Can I use the library with a connection string?

Yes, for queries and commands. Ingestion needs `HostAddress`, and a `Credential` unless the address is `http://`. See [Connection strings](Working-with-Configuration#-connection-strings).

### ❔ Does the CLI support ingestion?

No. The CLI runs queries, browses databases and tables, and exports schemas. Ingestion is part of the library (`IKustoIngestor`).

### ❔ Should my app use `IKustoIngestor` or an Event Hubs data connection?

It depends on how much data you send, how often, how many producers send it, and what should happen when the cluster can't be reached. See [IKustoIngestor or Event Hubs](Working-with-Ingestion-or-Event-Hubs).

### ❔ Is ingestion exactly once?

No, Kusto ingestion is at least once. A `Failed` result after a timeout doesn't prove that nothing was written. See [Retries and duplicates](Working-with-Ingestion#-retries-and-duplicates).

### ❔ How do I test code that uses Atc.Kusto?

Replace `IKustoProcessor` or `IKustoIngestor` with a mock (for example NSubstitute) in unit tests. To test the waits between retries, register a fake `TimeProvider` (see [The clock behind the retries](Working-with-Retries#-the-clock-behind-the-retries)). To check real ingestion behaviour, run the [ingestion sample](Samples) against a writable cluster. To run queries and commands without a cluster in Azure, use the [Kusto emulator](Working-with-Configuration#-using-the-kusto-emulator).

---

## 🆘 Getting Help

- 🐛 [Report an issue](https://github.com/atc-net/atc-kusto/issues)
- 📦 [Source code](https://github.com/atc-net/atc-kusto)
