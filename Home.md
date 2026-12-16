# 🏠 Atc.Kusto

A .NET library for running Kusto queries and commands against Azure Data Explorer, and for ingesting data into it. Queries live in `.kusto` files next to typed C# records, are checked at compile time by a bundled analyzer, and run through one injectable `IKustoProcessor`.

> ⬆️ Upgrading from 4.x? See [[Upgrading to v5]]. From 3.x? See [[Upgrading to v4]] first.

## ✨ Key Features

| Area            | Feature                          | Description                                                                                             |
|-----------------|----------------------------------|---------------------------------------------------------------------------------------------------------|
| **Queries**     | 📝 **Queries as code**           | Each query is a `.kusto` file embedded in your assembly, paired with a C# record whose properties are the parameters |
|                 | 🎯 **Typed results**             | Rows are mapped to your types, with the connection's JSON serializer settings                           |
|                 | 🔍 **Compile-time checks**       | A bundled analyzer checks that the `.kusto` file exists, and that parameters and columns match          |
|                 | 📄 **Paged queries**             | Results are stored on the cluster and read page by page with a continuation token, optionally with a total count |
|                 | 🌊 **Streaming queries**         | Direct streaming hands out each row as it is read; buffered streaming adds header, schemas and completion |
| **Ingestion**   | 📥 **`IKustoIngestor`**          | Ingests in-memory rows, streams and blobs with managed streaming, streaming or queued ingestion         |
|                 | 🔎 **Tracking**                  | Check the outcome of a queued ingestion later with an operation handle                                  |
| **Reliability** | 🔄 **Retries**                   | Temporary errors are retried; permanent errors fail at once                                             |
|                 | 🛑 **Cancellation**              | Cancelling your token also cancels the query on the cluster                                             |
| **Operations**  | 🔌 **Several connections**       | Named connections and per-call databases, each connection with its own JSON serializer settings         |
|                 | 💓 **Health checks**             | A cluster health check for ASP.NET Core                                                                 |
|                 | 📡 **Telemetry**                 | Opt-in OpenTelemetry tracing for queries, commands, streaming and ingestion                             |
| **Types**       | 🔢 **Kusto types**               | `decimal` (rounded when it has more digits than .NET's `decimal` holds), `bool` (also `0`/`1`), `DateOnly` and `dynamic` map to .NET types |
| **CLI**         | 🖥️ **`atc-kusto` tool**          | Run queries, browse databases and tables, and export schemas as `.kql` files                           |

## ⚡ Quick Start

### 1️⃣ Install the package

```bash
dotnet add package Atc.Kusto
```

### 2️⃣ Include your `.kusto` files

```xml
<ItemGroup>
  <!-- Required for runtime: embeds .kusto files in the assembly -->
  <EmbeddedResource Include="**/*.kusto" />

  <!-- Required for compile-time validation: allows the analyzer to verify .kusto files exist -->
  <AdditionalFiles Include="**/*.kusto" />
</ItemGroup>
```

### 3️⃣ Register a connection

```csharp
builder.Services.ConfigureAzureDataExplorer(
    new Uri("https://mycluster.westeurope.kusto.windows.net"),
    "MyDatabase",
    new DefaultAzureCredential());
```

### 4️⃣ Write a query and run it

```csharp
// GetTeamQuery.cs
public record GetTeamQuery(long TeamId)
    : KustoQuery<Team>;

public record Team(
    long Id,
    string Name);
```

```kusto
// GetTeamQuery.kusto (same name and namespace as the record)
declare query_parameters (
    teamId:long)
;
Teams
| where entityId == teamId
| project
    Id = tolong(payload.id),
    Name = tostring(payload.name)
```

```csharp
Team[]? teams = await processor.ExecuteQuery(
    new GetTeamQuery(teamId),
    cancellationToken);
```

See [[Getting Started with Basic]] for the full walkthrough, or [[Getting Started with CLI]] for the command-line tool.

## 📋 Requirements

- **.NET 10** or later (the package targets `net10.0`)
- For ingestion: a connection with `HostAddress` and a `Credential` (not needed for an `http://` address), and a table (with a JSON ingestion mapping for JSON data). See [[Working with Ingestion]].

## 🏗️ Packages and projects

| Package / project  | Description                                                                                                       |
|--------------------|-------------------------------------------------------------------------------------------------------------------|
| 📦 **`Atc.Kusto`** | The library: `IKustoProcessor`, `IKustoIngestor`, health checks and telemetry. The analyzer is bundled in this package |
| 🔍 **Analyzer**    | Roslyn analyzer and code fixes (rules ATCK301–ATCK309), shipped inside `Atc.Kusto`. See [Analyzer Rules](Analyzer-Rules) |
| 🖥️ **`atc-kusto`** | A .NET tool for running queries, browsing clusters and exporting schemas. Released separately. See [Working with CLI](Working-with-CLI) |

## 🗺️ Where to go next

| I want to…                                            | Page                                                                          |
|-------------------------------------------------------|-------------------------------------------------------------------------------|
| Set up connections, named connections, JSON settings  | [Working with Configuration](Working-with-Configuration)                       |
| Write queries and custom result readers               | [Working with Queries](Working-with-Queries)                                   |
| Run management commands and scripts                   | [Working with Commands](Working-with-Commands)                                 |
| Page through large results                            | [Working with Paged Queries](Working-with-Paged-Queries)                       |
| Stream rows as they arrive                            | [Working with Streaming Queries](Working-with-Streaming-Queries)               |
| Write data into a table                               | [Working with Ingestion](Working-with-Ingestion)                               |
| Decide between `IKustoIngestor` and Event Hubs        | [IKustoIngestor or Event Hubs](Working-with-Ingestion-or-Event-Hubs)           |
| Understand what is retried and what throws            | [Working with Retries](Working-with-Retries)                                   |
| Look up a type or method                              | [API Reference](API-Reference)                                                 |
| Fix a common problem                                  | [FAQ and Troubleshooting](FAQ-and-Troubleshooting)                             |
