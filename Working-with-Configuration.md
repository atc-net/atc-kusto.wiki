# 🔧 Working with Configuration

This page shows the ways to register a Kusto connection, how to use several connections and databases, and how to change the JSON serializer settings that map rows to your types.

## 📑 Contents

- [🔌 Registering a connection](#-registering-a-connection)
- [🔗 Connection strings](#-connection-strings)
- [🔀 Named connections and per-call databases](#-named-connections-and-per-call-databases)
- [🧾 JSON serializer settings](#-json-serializer-settings)
- [📚 AtcKustoOptions reference](#-atckustooptions-reference)

---

## 🔌 Registering a connection

`ConfigureAzureDataExplorer` adds the Kusto services to the service collection and configures a connection. It registers `IKustoProcessor`, `IKustoProcessorFactory`, `IKustoIngestor` and `IKustoClusterDiagnosticsHealthCheck`, so they are available everywhere through dependency injection. There are three ways to call it.

### With explicit parameters

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.ConfigureAzureDataExplorer(
    new Uri(builder.Configuration["Kusto:HostAddress"]!),
    builder.Configuration["Kusto:DatabaseName"]!,
    new DefaultAzureCredential());
```

### With a pre-configured options object

```csharp
var builder = WebApplication.CreateBuilder(args);

var kustoOptions = new AtcKustoOptions
{
    HostAddress = new Uri(builder.Configuration["Kusto:HostAddress"]!),
    DatabaseName = builder.Configuration["Kusto:DatabaseName"],
    Credential = new DefaultAzureCredential(),
};

builder.Services.ConfigureAzureDataExplorer(kustoOptions);
```

### With a configuration delegate

Useful when you need to adjust settings during startup:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.ConfigureAzureDataExplorer(options =>
{
    options.HostAddress = new Uri(builder.Configuration["Kusto:HostAddress"]!);
    options.DatabaseName = builder.Configuration["Kusto:DatabaseName"];
    options.Credential = new DefaultAzureCredential();
});
```

All three overloads take an optional last parameter, `configurationName`, which registers a [named connection](#-named-connections-and-per-call-databases) instead of the default one.

---

## 🔗 Connection strings

Instead of `HostAddress`, a connection can use a Kusto connection string:

```csharp
builder.Services.ConfigureAzureDataExplorer(options =>
{
    options.ConnectionString = "Data Source=https://mycluster.westeurope.kusto.windows.net;Initial Catalog=MyDatabase";
    options.Credential = new DefaultAzureCredential();
});
```

- When `Credential` is set, it is used to sign in; otherwise the connection string must contain the authentication itself.
- `DatabaseName` (or a database passed to `IKustoProcessorFactory.Create`) overrides `Initial Catalog`.
- When `HostAddress` is set too, `HostAddress` is used whenever a database is known.
- A connection string connection can query, but not ingest: [ingestion](Working-with-Ingestion) needs `HostAddress` and `Credential`.

---

## 🔀 Named connections and per-call databases

Register more connections by passing a name as the last argument:

```csharp
builder.Services.ConfigureAzureDataExplorer(options =>
{
    options.HostAddress = new Uri("https://reporting.westeurope.kusto.windows.net");
    options.DatabaseName = "Reporting";
    options.Credential = new DefaultAzureCredential();
}, "Reporting");
```

The injected `IKustoProcessor` uses the default connection and its configured `DatabaseName`. To target another named connection or another database on the same cluster, create a processor with `IKustoProcessorFactory`:

```csharp
// Another database on the default connection
var archive = processorFactory.Create(databaseName: "ArchiveDb");

// A named connection, using its configured DatabaseName
var reporting = processorFactory.Create(connectionName: "Reporting");

// A named connection and a specific database
var reportingArchive = processorFactory.Create("Reporting", "ArchiveDb");

var customers = await archive.ExecuteQuery(new CustomersQuery(), cancellationToken);
```

The database is resolved in this order, for both `HostAddress` and `ConnectionString` configurations:

1. the `databaseName` passed to `Create(...)`;
2. the connection's `AtcKustoOptions.DatabaseName`;
3. for a `ConnectionString` only: the database in the connection string itself (`Initial Catalog=...`), otherwise the SDK default.

A `HostAddress` connection with neither 1 nor 2 throws `InvalidOperationException` on first use.

For ingestion, choose the connection and database per call with `KustoIngestTarget.ConnectionName` and `KustoIngestTarget.DatabaseName` (see [[Working with Ingestion]]).

---

## 🧾 JSON serializer settings

Each connection has its own JSON serializer settings, `AtcKustoOptions.SerializerOptions`. They are used to map query results and streaming rows to your types, and to write rows for ingestion. The defaults:

- write property names in camelCase (`SerialNumber` → `"serialNumber"`), and read them case-insensitively;
- read numbers that arrive as strings;
- write and read enums as strings;
- handle Kusto's `bool` (also `0`/`1`) and `DateOnly` values.

To change them, call `ConfigureSerializerOptions` when you register the connection. It changes a copy of the defaults, so everything you don't change stays as it is:

```csharp
builder.Services.ConfigureAzureDataExplorer(options =>
{
    options.HostAddress = new Uri(builder.Configuration["Kusto:HostAddress"]!);
    options.DatabaseName = builder.Configuration["Kusto:DatabaseName"];
    options.Credential = new DefaultAzureCredential();
    options.ConfigureSerializerOptions(json => json.PropertyNamingPolicy = JsonNamingPolicy.SnakeCaseLower);
}, "Sales");
```

> ⚠️ Configure them during registration: System.Text.Json doesn't allow changes once the settings have been used by a query or an ingestion. Named connections can have different settings.

The settings are passed to your own `ReadResult` and `MapRecord` implementations, so custom readers map values the same way (see [[Working with Queries]] and [[Working with Streaming Queries]]).

---

## 📚 AtcKustoOptions reference

| Property | Default | Description |
| --- | --- | --- |
| `HostAddress` | | The cluster URI, e.g. `https://mycluster.westeurope.kusto.windows.net`. Needed for ingestion. |
| `DatabaseName` | | The default database for queries, commands and ingestion on this connection. |
| `Credential` | | The `TokenCredential` used to sign in, e.g. `DefaultAzureCredential`. Needed for ingestion. |
| `ConnectionString` | | A Kusto connection string, as an alternative to `HostAddress` (see [above](#-connection-strings)). |
| `DefaultIngestionMode` | `ManagedStreaming` | The ingestion mode used when `KustoIngestTarget.Mode` isn't set (see [Ingestion modes](Working-with-Ingestion#-ingestion-modes)). |
| `IngestUploadContainers` | empty | Your own blob containers for queued and managed-streaming ingestion, e.g. behind a private endpoint (see [Private endpoints](Working-with-Ingestion#-private-endpoints-upload-containers)). |
| `PagedResultExpiration` | 1 hour | How long the cluster keeps the stored result of a paged query: 1 second to 24 hours, in whole seconds (see [When the stored result has expired](Working-with-Paged-Queries#-when-the-stored-result-has-expired)). |
| `SerializerOptions` | camelCase, see [above](#-json-serializer-settings) | The connection's JSON serializer settings. Read-only; change them with `ConfigureSerializerOptions(...)`. |
