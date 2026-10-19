# 🚀 Getting Started with Basic

This guide takes you from an empty project to a running Kusto query: install the package, register a connection, write a query, and execute it.

## 📋 Prerequisites

- **.NET 10** or later
- An Azure Data Explorer cluster you can read from. The examples use Microsoft's public sample cluster, `https://help.kusto.windows.net`, and its `ContosoSales` database.
- An identity that `DefaultAzureCredential` can find, for example after `az login`.

---

## 1️⃣ Install the package

```bash
dotnet add package Atc.Kusto
```

The package also contains the Roslyn analyzer that checks your queries at compile time. There is nothing else to install.

## 2️⃣ Configure the project

Each query is a `.kusto` file. It must be an **embedded resource** (so it can be loaded at runtime) and an **additional file** (so the analyzer can see it):

```xml
<ItemGroup>
  <!-- Required for runtime: embeds .kusto files in the assembly -->
  <EmbeddedResource Include="**/*.kusto" />

  <!-- Required for compile-time validation: allows the analyzer to verify .kusto files exist -->
  <AdditionalFiles Include="**/*.kusto" />
</ItemGroup>
```

Without `<AdditionalFiles>`, the build reports [ATCK301](Analyzer-Rules) even when the `.kusto` files exist, because the analyzer can't see them.

## 3️⃣ Register a connection

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.ConfigureAzureDataExplorer(
    new Uri("https://help.kusto.windows.net"),
    "ContosoSales",
    new DefaultAzureCredential());
```

This registers `IKustoProcessor`, `IKustoProcessorFactory`, `IKustoIngestor` and `IKustoClusterDiagnosticsHealthCheck`. See [[Working with Configuration]] for the other ways to register a connection (options object, delegate, connection string, named connections).

## 4️⃣ Write a query

A query is two files with the same name, in the same folder and namespace:

```csharp
// file: CustomerByIdQuery.cs
public record CustomerByIdQuery(long CustomerId)
    : KustoQuery<Customer>;
```

```kusto
// file: CustomerByIdQuery.kusto
declare query_parameters (
    customerId:long
);
Customers
| where customerId == CustomerKey
| project
    CustomerKey,
    FirstName,
    LastName,
    CityName
```

The record's properties are the query's parameters; declare them in the `.kusto` file with camelCase names. Each row is mapped to the result type by matching column names to property names (case-insensitive):

```csharp
// file: Customer.cs
public record Customer(
    long CustomerKey,
    string FirstName,
    string LastName,
    string CityName);
```

## 5️⃣ Execute it

```csharp
var app = builder.Build();

app.MapGet(
    "/customers/{customerId}",
    async static Task<Results<Ok<Customer>, NotFound>> (
        long customerId,
        IKustoProcessor processor,
        CancellationToken cancellationToken)
        => await processor.ExecuteQuery(
                new CustomerByIdQuery(customerId),
                cancellationToken)
            switch
            {
                [{ } customer] => TypedResults.Ok(customer),
                _ => TypedResults.NotFound(),
            });

app.Run();
```

`KustoQuery<Customer>` returns a `Customer[]`, which is empty when no row matches. When the query fails, `ExecuteQuery` throws (after retrying temporary errors), so a failure is never mistaken for "no data". See [[Working with Queries]] and [[Working with Retries]].

---

## ✅ What the analyzer checks for you

Build the project. If the `.kusto` file is missing, if the parameters differ between the record and `declare query_parameters`, or if a projected column has no matching property on `Customer`, the build reports it. See [[Analyzer Rules]].

## 🔜 Next steps

- 📄 Page through large results: [[Working with Paged Queries]]
- 🌊 Stream rows as they arrive: [[Working with Streaming Queries]]
- 📥 Write data into a table: [[Working with Ingestion]]
- 🧪 Run the complete samples: [[Samples]]
