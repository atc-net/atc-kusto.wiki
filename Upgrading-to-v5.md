# ⬆️ Upgrading to v5

5.0 has a few small breaking changes. Most projects need no code changes. Go through this page when you upgrade from 4.x. From 3.x, start with [[Upgrading to v4]].

## 📑 Contents

- [🔧 Changes that need code changes](#-changes-that-need-code-changes)
- [🆕 New in 5.0](#-new-in-50)

---

## 🔧 Changes that need code changes

### The `MapDataRow<T>()` extension on `DataRow` is removed

The library has not used it since 4.0, when streaming queries moved to `IDataRecord`. To map the rows of a `DataTable`, read them with `ReadObjects<T>`:

```csharp
// 4.x
var team = table.Rows[0].MapDataRow<Team>(serializerOptions);

// 5.0
using var reader = table.CreateDataReader();
var teams = reader.ReadObjects<Team>(serializerOptions);
```

`ReadObjects<T>` requires the serializer settings and applies their `PropertyNamingPolicy` to the column names, which `MapDataRow<T>` did not.

### A `Guid` query parameter is sent as `guid`

In 4.x it was sent as `dynamic`, so a parameter declared as `guid` failed. If you declared it as `dynamic` to work around that, declare it as `guid` now. Otherwise the query fails with `invalid query parameter type (expected 'dynamic')`.

### `QueryTimeout` is checked

In 4.x, the cluster lowered a longer timeout to 1 hour without an error, and used 1 hour for a negative one. Now a `QueryTimeout` that is zero, negative or above 1 hour throws `ArgumentOutOfRangeException` before the query is sent. Set it to 1 hour or less, or leave it `null` for the cluster's default.

### New members on `IKustoProcessor` and `IScriptHandlerFactory`

Both interfaces have new members, for command options and for commands that return rows. This only affects you when you implement one of these interfaces yourself; add the new `ExecuteCommand` or `Create` methods. Mocks keep working. A library that is compiled against 4.x and calls `IScriptHandlerFactory.Create` for a command must be recompiled.

---

## 🆕 New in 5.0

Not breaking, but worth knowing when you upgrade:

| Feature | Page |
| --- | --- |
| An empty Kusto `string` can map to `null` for nullable `string` properties (`ConvertEmptyNullableStringsToNull`) | [[Working with Configuration]] |
| The Kusto emulator works with the same configuration as a cluster in Azure, also for ingestion | [[Working with Configuration]] |
| `ExecuteCommand` takes options: a timeout, logging of query parameters, and retries when the cluster throttles the command (`AtcCommandOptions`) | [[Working with Commands]] |
| A command can return rows: `KustoCommand<T>` and `ExecuteCommand<T>` | [[Working with Commands]] |
| Several commands can run as one script: `KustoDatabaseScriptCommand` | [[Working with Commands]] |
| ATCK303 accepts collections, records and classes for a `dynamic` parameter | [[Analyzer Rules]] |
