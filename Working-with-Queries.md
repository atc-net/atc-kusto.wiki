# 📝 Working with Queries

This page shows how to add a Kusto query or command to your project, define its parameters, map its result, and execute it.

## 📑 Contents

- [🧩 Script types](#-script-types)
- [📁 Required project configuration](#-required-project-configuration)
- [🔢 Defining query parameters](#-defining-query-parameters)
- [📖 Reading the result yourself](#-reading-the-result-yourself)
- [💡 Examples](#-examples)
- [🚀 Executing a query](#-executing-a-query)
- [🚨 When a query fails](#-when-a-query-fails)

---

## 🧩 Script types

A Kusto query is two files in your project:

- a `.kusto` script file with the Kusto query itself (with "Build Action" set to "Embedded resource");
- a .NET record with the same name (and namespace) as the embedded `.kusto` script.

The record derives from one of these base types:

| Base type                | Description                                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------------------- |
| `KustoCommand`           | A Kusto command that doesn't produce an output. Run it with `ExecuteCommand`.                     |
| `KustoQuery<T>`          | A Kusto query whose rows are returned as an array, `T[]`. Run it with `ExecuteQuery` or `ExecutePagedQuery`. |
| `KustoStreamingQuery<T>` | A Kusto query whose rows are returned one at a time (see [[Working with Streaming Queries]]).      |

> 💡 The base types load the embedded `.kusto` script, pass the parameters and deserialize the output.

---

## 📁 Required project configuration

To enable compile-time validation of `.kusto` files, configure your `.csproj` to include them as both embedded resources and additional files:

```xml
<ItemGroup>
  <!-- Required for runtime: embeds .kusto files in the assembly -->
  <EmbeddedResource Include="**/*.kusto" />

  <!-- Required for compile-time validation: allows the analyzer to verify .kusto files exist -->
  <AdditionalFiles Include="**/*.kusto" />
</ItemGroup>
```

**What this enables:**

- ✅ **Compile-time errors** if a `.kusto` file is missing for a `KustoScript` class
- ✅ **Code fix** that creates stub `.kusto` files with example queries
- ✅ **Build failures** prevent runtime errors from missing query files

Without the `<AdditionalFiles>` configuration, the compiler reports errors (ATCK301) even if the `.kusto` files exist, because the analyzer cannot see them during compilation. See [[Analyzer Rules]].

---

## 🔢 Defining query parameters

The record's properties are the query's parameters. Declare them at the top of the `.kusto` script, with the property names in camelCase:

```csharp
// file: GetTeamQuery.cs
public record GetTeamQuery(long TeamId)
    : KustoQuery<Team>;
```

```kusto
// file: GetTeamQuery.kusto
declare query_parameters (
    teamId:long)
;
Teams
| where entityId == teamId
| project
    Id = tolong(payload.id),
    Name = tostring(payload.name)
```

Each row of the result is mapped to the result type, by matching the column names to its property names (case-insensitive):

```csharp
// file: Team.cs
public record Team(
    long Id,
    string Name);
```

`KustoQuery<Team>` returns a `Team[]`, which is empty when no row matches.

### Optional parameters

A property whose value is `null` is not sent, so the default value in `declare query_parameters` applies. That makes a parameter optional:

```kusto
declare query_parameters (
    customerId:long = long(null))
;
Customers
| where isnull(customerId) or CustomerKey == customerId
```

### `Guid` parameters

A `Guid` is sent as a `guid` literal, so declare it as `guid`:

```kusto
declare query_parameters (
    deviceId:guid)
;
Devices
| where DeviceId == deviceId
```

### Lists and objects

A collection, array, dictionary, record or class is serialized to JSON and sent as a `dynamic` literal, so declare it as `dynamic`. An `IReadOnlyList<string>` with `device-1` and `device-2` is sent as `dynamic(["device-1","device-2"])`, and an empty list as `dynamic([])`:

```kusto
declare query_parameters (
    deviceIds:dynamic)
;
Devices
| where DeviceId in (deviceIds)
```

### Parameters in commands

A management command (`KustoCommand`) can declare query parameters in the same way, for example in the query part of `.set-or-append`:

```kusto
.set-or-append DailyTotals <|
    declare query_parameters (
        fromUtc:datetime,
        toUtc:datetime,
        deviceIds:dynamic)
    ;
    CalculateDailyTotals(fromUtc, toUtc, deviceIds)
```

---

## 📖 Reading the result yourself

To return something other than an array, implement `IKustoQuery<T>` and its `ReadResult` method yourself. For example, to return a single team, or `null` when there is none:

```csharp
// file: GetTeamQuery.cs
public record GetTeamQuery(long TeamId)
    : KustoScript, IKustoQuery<Team>
{
    public Team? ReadResult(
        IDataReader reader,
        JsonSerializerOptions serializerOptions)
        => reader
            .ReadObjects<Team>(serializerOptions)
            .FirstOrDefault();
}
```

`ReadResult` receives the connection's [JSON serializer settings](Working-with-Configuration#-json-serializer-settings). Pass them on to `ReadObjects`, `ReadObject` and `ReadObjectsFromNextResult`, which require them.

Often it's simpler to keep `KustoQuery<Team>` and pick the row where the query is executed:

```csharp
var team = (await processor.ExecuteQuery(new GetTeamQuery(teamId), cancellationToken))?.FirstOrDefault();
```

A `KustoQuery<T>` is also checked by the analyzer against its result type, which a custom `IKustoQuery<T>` is not.

---

## 💡 Examples

The examples use the `ContosoSales` database of Microsoft's sample cluster, `https://help.kusto.windows.net`. They come from the [console sample](https://github.com/atc-net/atc-kusto/tree/main/sample/Atc.Kusto.Sample/Queries).

### By id

`ExecuteQuery` returns an array with the matching customer, or an empty array.

```csharp
public record CustomerByIdQuery(long CustomerId)
    : KustoQuery<Customer>;
```

```kusto
declare query_parameters (
    customerId:long
);
Customers
| where customerId == CustomerKey
| project
    CustomerKey,
    FirstName,
    LastName,
    CompanyName,
    CityName,
    StateProvinceName,
    RegionCountryName,
    ContinentName,
    Gender,
    MaritalStatus,
    Education,
    Occupation
```

### List

```csharp
public record CustomerSalesQuery
    : KustoQuery<CustomerSales>;
```

```kusto
Customers
| join kind=inner SalesFact on CustomerKey
| extend CustomerName = strcat(FirstName, ' ', LastName)
| summarize
    SalesAmount = todecimal(round(sum(SalesAmount), 2)),
    TotalCost = todecimal(round(sum(TotalCost), 2))
  by CustomerKey, CustomerName
```

### Multiple result sets

A query can return several tables. Read them in order with `ReadObjects` and `ReadObjectsFromNextResult`:

```csharp
public record CustomersSplitByGenderQuery
    : KustoScript, IKustoQuery<CustomersByGender>
{
    public CustomersByGender ReadResult(
        IDataReader reader,
        JsonSerializerOptions serializerOptions)
        => new(
            reader.ReadObjects<Customer>(serializerOptions),
            reader.ReadObjectsFromNextResult<Customer>(serializerOptions),
            reader.ReadObjectsFromNextResult<CustomerGenderCount>(serializerOptions));
}
```

```kusto
// Create materialized result with rows from customers
let customers = materialize(Customers
| project
    CustomerKey,
    FirstName,
    LastName,
    CompanyName,
    CityName,
    StateProvinceName,
    RegionCountryName,
    ContinentName,
    Gender,
    MaritalStatus,
    Education,
    Occupation)
;
// Female Customers
customers
| where Gender == "F"
;
// Male Customers
customers
| where Gender == "M"
;
// Customer count by gender
customers
| summarize Count = count() by Gender
```

---

## 🚀 Executing a query

Execute scripts with the `IKustoProcessor` registered in dependency injection:

```csharp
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
            })
    .WithName("GetCustomerById");
```

| Method | Use it for |
| --- | --- |
| `ExecuteQuery` | A `KustoQuery<T>` or your own `IKustoQuery<T>`: the whole result at once. Takes optional [query options](Working-with-Query-Options). |
| `ExecutePagedQuery` | A `KustoQuery<T>`, one page at a time. See [[Working with Paged Queries]]. |
| `ExecuteStreamingQuery` / `ExecuteBufferedStreamingQuery` | A `KustoStreamingQuery<T>`. See [[Working with Streaming Queries]]. |
| `ExecuteCommand` | A `KustoCommand`, which returns nothing. Takes optional [command options](Working-with-Query-Options#-command-options). |

To run a query against another named connection or database, see [Named connections and per-call databases](Working-with-Configuration#-named-connections-and-per-call-databases).

---

## 🚨 When a query fails

Temporary errors, such as throttling or a dropped connection, are retried first (see [[Working with Retries]]). When the query still fails, or fails with an error that retrying can't fix, such as a misspelled column, `ExecuteQuery` throws the exception as it is. So a failing query can never be mistaken for "no data".

Most failures are a `KustoException` from the Kusto SDK, for example a `SemanticException` for a misspelled column, or a `KustoServiceException` when the cluster can't be reached. But not all of them:

- a query that is cancelled on the cluster (`.cancel query`) fails with the SDK's `UtilsException`, which is not a `KustoException`;
- a sign-in failure is an `AuthenticationFailedException` from Azure.Identity;
- a result that can't be mapped to your type is a `JsonException`.

`ExecuteQuery` returns `null` only when your own `ReadResult` returns `null`, for example a `FirstOrDefault()` that finds no rows. A `KustoQuery<T>` returns an array, which is empty when there are no rows.

In an ASP.NET Core endpoint, an exception you don't catch becomes a 500 response. Catch it where a failure needs other handling, for example in a background job that should keep its last known state and try again later. Catch `Exception`, not only `KustoException`, and let cancellation through:

```csharp
try
{
    var alarms = await processor.ExecuteQuery(
        new ActiveAlarmsQuery(),
        cancellationToken);

    // ...
}
catch (Exception ex) when (ex is not OperationCanceledException)
{
    logger.LogWarning(ex, "Could not read the active alarms, keeping the current state");
}
```

When your token is cancelled, the query ends with an `OperationCanceledException` instead (see [[Working with Cancellation]]).
