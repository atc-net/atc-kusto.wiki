# ⬆️ Upgrading to v5

5.0 removes one extension method. Go through this page when you upgrade from 4.x. From 3.x, start with [[Upgrading to v4]].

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

---

## 🆕 New in 5.0

Not breaking, but worth knowing when you upgrade:

| Feature | Page |
| --- | --- |
| An empty Kusto `string` can map to `null` for nullable `string` properties (`ConvertEmptyNullableStringsToNull`) | [[Working with Configuration]] |
| The Kusto emulator works with the same configuration as a cluster in Azure, also for ingestion | [[Working with Configuration]] |
| `ExecuteCommand` takes options: a timeout, logging of query parameters, and retries when the cluster throttles the command (`AtcCommandOptions`) | [[Working with Query Options]] |
| ATCK303 accepts collections, records and classes for a `dynamic` parameter | [[Analyzer Rules]] |
