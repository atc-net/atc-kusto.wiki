# 🧪 Samples

The repository has six runnable samples in the [`sample`](https://github.com/atc-net/atc-kusto/tree/main/sample) folder. The query samples use the `ContosoSales` and `Samples` databases of Microsoft's public sample cluster, `https://help.kusto.windows.net`, which is read-only. Sign in so `DefaultAzureCredential` finds you (for example `az login`) before you run them.

| Sample | Shows |
| --- | --- |
| [Atc.Kusto.Api.Sample](https://github.com/atc-net/atc-kusto/tree/main/sample/Atc.Kusto.Api.Sample) | Configuring the library in a minimal API: queries, paged queries, streaming endpoints and an ingestion endpoint. |
| [Atc.Kusto.Api.Client.Sample](https://github.com/atc-net/atc-kusto/tree/main/sample/Atc.Kusto.Api.Client.Sample) | A client that reads the API sample's paged and streaming endpoints. |
| [Atc.Kusto.Sample](https://github.com/atc-net/atc-kusto/tree/main/sample/Atc.Kusto.Sample) | Using the library directly in a console application, without an API. Run it with `commands` to see every way to run a management command, against the Kusto emulator. |
| [Atc.Kusto.Ingestion.Sample](https://github.com/atc-net/atc-kusto/tree/main/sample/Atc.Kusto.Ingestion.Sample) | Every ingestion scenario: modes, tracking, streams, empty input, mapping mismatches, failures. Needs a writable cluster. |
| [Atc.Kusto.HealthCheck.Sample](https://github.com/atc-net/atc-kusto/tree/main/sample/Atc.Kusto.HealthCheck.Sample) | The cluster health check. |
| [Atc.Kusto.Analyzer.Sample](https://github.com/atc-net/atc-kusto/tree/main/sample/Atc.Kusto.Analyzer.Sample) | One example per analyzer rule. |

---

## 🌐 API sample

A minimal API with two named connections to the sample cluster (`ContosoSales` and `Samples`), problem details for failing queries, and a Scalar API reference.

| Endpoint | Shows |
| --- | --- |
| `GET /customers` | A paged query, with session id, page size and continuation token in headers |
| `GET /customers/{customerId}` | A query by id, returning 200 or 404 |
| `GET /customers/sales` | A list query |
| `GET /customers/stream` | Direct streaming, returned as a JSON array while the rows arrive |
| `GET /customers/stream-with-streaming-query-result` | Buffered streaming, with header, schemas and completion |
| `GET /customers/stream-cancel-demo` | Cancellation with server-side cancel (the default) |
| `GET /customers/stream-cancel-demo-no-server` | Cancellation without server-side cancel |
| `GET /nyctaxitrips/stream` | Direct streaming of a large table |
| `GET /nyctaxitrips/stream-with-streaming-query-result` | Buffered streaming of a large table |
| `POST /device-readings` | Ingestion: returns 200 when streamed, 202 when queued, or a problem response |

`POST /device-readings` needs a writable cluster, because the sample cluster is read-only. Set `Ingestion:HostAddress` and `Ingestion:DatabaseName` (for example in `appsettings.json` or user secrets) and run the ingestion sample's `setup.kql` against that database first. Without them, the endpoint returns 503 with an explanation.

```bash
dotnet run --project sample/Atc.Kusto.Api.Sample
```

---

## 💻 Console sample

Uses the library without ASP.NET Core: a `ServiceCollection`, `IKustoProcessorFactory` with a named connection and a per-call database, `MapRecord`, and progressive mode.

```bash
dotnet run --project sample/Atc.Kusto.Sample
```

With `commands`, it runs every way to run a management command instead: with rows, with parameters and options, as a script with the three error modes, and with a text built in code (see [[Working with Commands]]). These create and drop tables, so they run against the [Kusto emulator](https://learn.microsoft.com/azure/data-explorer/kusto-emulator-overview) and need no sign-in:

```bash
docker run -d --name kusto-emulator -e ACCEPT_EULA=Y -m 4G -p 8080:8080 mcr.microsoft.com/azuredataexplorer/kustainer-linux:latest
dotnet run --project sample/Atc.Kusto.Sample -- commands http://localhost:8080
```

---

## 📥 Ingestion sample

A console app that runs every `IKustoIngestor` capability against a real, **writable** cluster. Each scenario logs what happened and, where possible, reads its rows back with a normal Atc.Kusto query.

### Setup

1. Run [`setup.kql`](https://github.com/atc-net/atc-kusto/blob/main/sample/Atc.Kusto.Ingestion.Sample/setup.kql) against the database once. It creates the `SampleDeviceReadings` table (camelCase columns), two JSON mappings (camelCase and snake_case paths), and enables the streaming ingestion policy. It can be run again.
2. Wait a few minutes, or run `.clear cache streaming ingestion schema`: a new table, mapping and streaming policy take a while to reach streaming ingestion (see [FAQ and Troubleshooting](FAQ-and-Troubleshooting)).
3. Set the environment variables:

   | Variable                    | Required | Example                                                    |
   | --------------------------- | -------- | ---------------------------------------------------------- |
   | `ATC_KUSTO_INGEST_CLUSTER`  | yes      | `https://mycluster.westeurope.kusto.windows.net`           |
   | `ATC_KUSTO_INGEST_DATABASE` | yes      | `MyDatabase`                                               |
   | `ATC_KUSTO_INGEST_BLOB_URL` | no       | A cluster-readable CSV blob (SAS URL) for the blob scenario |

4. Sign in so `DefaultAzureCredential` can find you. Your identity needs at least **Database Ingestor**, plus **Database Viewer** to read the rows back.
5. Run it:

   ```bash
   dotnet run --project sample/Atc.Kusto.Ingestion.Sample
   ```

### Scenarios

| # | Scenario | What to look for |
| - | -------- | ---------------- |
| 1 | In-memory rows, default mode | `ManagedStreaming`: `Succeeded` when streamed, `Queued` if it fell back (e.g. streaming not enabled yet). |
| 2 | `Streaming`, then read back | The rows are queryable immediately after the call returns. Fails if streaming isn't enabled on the cluster and table. |
| 3 | `Queued` with `EnableTracking` | `Queued`, an `OperationId` and an `OperationHandle`, then one `GetIngestionStatusAsync` check, normally still `InProgress`. The rows appear after the batching delay (typically minutes). |
| 4 | CSV from a stream | No mapping needed (columns by position); the caller's stream is left open. |
| 5 | Empty batch | `Skipped`, `IsSuccess = true`, the cluster isn't contacted. |
| 6 | Mapping mismatch | PascalCase JSON against camelCase mapping paths: the ingestion **succeeds**, but the read-back shows `(empty)` columns. This is why property names must match the mapping. |
| 7 | A connection with snake_case names | A second connection with `JsonNamingPolicy.SnakeCaseLower` writes `"device_id"`; against the snake_case mapping, the columns are filled. |
| 8 | Failure handling | A missing table gives `Status = Failed` with an error message, not an exception; `EnsureSuccess()` then throws `KustoIngestionException`. |
| 9 | Blob | Runs only when `ATC_KUSTO_INGEST_BLOB_URL` is set; queued ingestion of a CSV blob read by the cluster. |

Every row is tagged with a per-run `runId` and the scenario name, so repeated runs don't interfere. The row from scenario 6, with only `runId` and `scenario` filled, is intended. Clean up with `.drop table SampleDeviceReadings`.

To check the queued rows a few minutes later:

```kql
SampleDeviceReadings
| summarize rows = count(), firstIngested = min(ingestion_time()) by runId, scenario
| order by firstIngested desc
```

---

## 💓 Health check sample

Registers the cluster health check in an ASP.NET Core app. See its [README](https://github.com/atc-net/atc-kusto/blob/main/sample/Atc.Kusto.HealthCheck.Sample/README.md) and [[Working with Health Checks]].

---

## 🔍 Analyzer sample

One example per analyzer rule, so you can see each diagnostic in your IDE. See [[Analyzer Rules]].
