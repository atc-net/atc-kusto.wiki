# 📊 Analyzer Rules

A Roslyn analyzer is **bundled with the `Atc.Kusto` NuGet package**. It checks your Kusto scripts at compile time, so a missing `.kusto` file or a mismatched parameter fails the build instead of the query at runtime. No separate package is needed: the analyzer is active as soon as you reference `Atc.Kusto`.

## 📑 Contents

- [📋 Requirements](#-requirements)
- [📋 Rule overview](#-rule-overview)
- [📁 Script file rules](#-script-file-rules)
- [🔢 Parameter rules](#-parameter-rules)
- [🧾 Projection rules](#-projection-rules)
- [🔇 Suppressing a rule](#-suppressing-a-rule)

---

## 📋 Requirements

The analyzer reads the `.kusto` files through `AdditionalFiles`. Include them as both embedded resources and additional files:

```xml
<ItemGroup>
  <EmbeddedResource Include="**/*.kusto" />
  <AdditionalFiles Include="**/*.kusto" />
</ItemGroup>
```

Without `<AdditionalFiles>`, the build reports ATCK301 even when the `.kusto` files exist.

The analyzer is built against Roslyn 4.14, so it loads in any compiler from that version on, which includes every .NET 10 SDK.

---

## 📋 Rule overview

| Rule | Severity | Description | Code fix |
|------|----------|-------------|----------|
| [ATCK301](#atck301-missing-kusto-file) | ❌ Error | Missing `.kusto` embedded resource file | ✅ Creates a stub `.kusto` file |
| [ATCK302](#atck302-parameter-count-mismatch) | ❌ Error | Parameter count mismatch between C# and Kusto | |
| [ATCK303](#atck303-parameter-type-mismatch) | ❌ Error | Parameter type mismatch between C# and Kusto | |
| [ATCK304](#atck304-parameter-order-mismatch) | ❌ Error | Parameter order mismatch between C# and Kusto | |
| [ATCK305](#atck305-empty-kusto-file) | ⚠️ Warning | Empty `.kusto` script file | |
| [ATCK306](#atck306-projected-field-not-in-result-type) | ❌ Error | Projection field not found in result type | |
| [ATCK307](#atck307-result-property-not-projected) | ℹ️ Info | Result type property not projected | |
| [ATCK308](#atck308-missing-final-project) | ℹ️ Info | Missing final `\| project` statement | |
| [ATCK309](#atck309-snake_case-projection-name) | ⚠️ Warning | Projection field naming mismatch (snake_case vs PascalCase) | |

Each rule has a full description with more examples in the repository: [`docs/rules`](https://github.com/atc-net/atc-kusto/tree/main/docs/rules).

---

## 📁 Script file rules

### ATCK301: Missing .kusto file

A class or record that inherits from `KustoScript` has no `.kusto` file with the same name marked as an embedded resource, or the analyzer can't find it in the project's `AdditionalFiles`. Loading the script would fail at runtime.

- **Fix:** add the `.kusto` file next to the record (same name, same folder/namespace), or use the code fix, which creates a stub with an example query.
- **Base classes:** a class that inherits from `KustoScript` but shouldn't have its own `.kusto` file (a base for other queries) must be `abstract`.
- **Text from code:** a class that overrides `GetQueryText()` needs no `.kusto` file and isn't reported, unless the override calls `base.GetQueryText()` to read the file (see [Building the command text in code](Working-with-Commands#-building-the-command-text-in-code)).

📄 [Full description](https://github.com/atc-net/atc-kusto/blob/main/docs/rules/ATCK301.md)

### ATCK305: Empty .kusto file

The `.kusto` file exists but is empty, or contains only comments and parameter declarations without an actual query or command. It will fail at runtime. Suppress it only temporarily, while you are still writing the query.

📄 [Full description](https://github.com/atc-net/atc-kusto/blob/main/docs/rules/ATCK305.md)

---

## 🔢 Parameter rules

The record's properties are passed as the parameters declared with `declare query_parameters` (camelCase names). These rules check that both sides agree.

### ATCK302: Parameter count mismatch

The record has a different number of parameters than the `.kusto` file declares.

```csharp
// ❌ C# has 2 parameters, Kusto declares 1
public record CustomersQuery(long CustomerId, string Name)
    : KustoScript, IKustoQuery<Customer>;
```

```kusto
declare query_parameters (
    customerId:long
);
Customers
| where customerId == CustomerKey
```

**Fix:** add `name:string` to `declare query_parameters`, or remove `Name` from the record.

📄 [Full description](https://github.com/atc-net/atc-kusto/blob/main/docs/rules/ATCK302.md)

### ATCK303: Parameter type mismatch

A parameter's C# type doesn't match its Kusto type, e.g. a `string` property for a `long` parameter. This causes runtime errors or wrong results.

A `dynamic` parameter accepts every type that is sent as JSON: collections, arrays, dictionaries, records, classes and `object`. A scalar, such as a `string`, `long`, `Guid` or enum, is reported. For a `string` that holds JSON, declare the parameter as `string` and call `parse_json()` on it.

📄 [Full description](https://github.com/atc-net/atc-kusto/blob/main/docs/rules/ATCK303.md)

### ATCK304: Parameter order mismatch

The parameters are declared in a different order in C# and Kusto, so values could be assigned to the wrong parameter.

📄 [Full description](https://github.com/atc-net/atc-kusto/blob/main/docs/rules/ATCK304.md)

---

## 🧾 Projection rules

For a `KustoQuery<T>` or `KustoStreamingQuery<T>`, the analyzer compares the final `| project` of the query with the properties of `T`.

### ATCK306: Projected field not in result type

A field in `| project` doesn't match any property of `T`, so its value would be dropped. Suppress it only when a custom `ReadResult` handles the field.

📄 [Full description](https://github.com/atc-net/atc-kusto/blob/main/docs/rules/ATCK306.md)

### ATCK307: Result property not projected

A property of `T` isn't in `| project`, so it always gets its default value. Suppress it when that is intended.

📄 [Full description](https://github.com/atc-net/atc-kusto/blob/main/docs/rules/ATCK307.md)

### ATCK308: Missing final project

The query doesn't end with an explicit `| project`, so the analyzer can't compare its columns with `T`. Suppress it when, for example, a final `| summarize` defines the output columns.

A `KustoCommand<T>` isn't reported, because many commands return fixed columns. When a `.show` command does end with a `| project`, the other projection rules check it. In other commands, such as `.set-or-append X <| ...`, the `| project` belongs to the query inside the command, so it isn't checked.

📄 [Full description](https://github.com/atc-net/atc-kusto/blob/main/docs/rules/ATCK308.md)

### ATCK309: snake_case projection name

A projected field uses snake_case (e.g. `customer_key`) for what looks like a PascalCase property of `T` (e.g. `CustomerKey`). The default JSON settings don't match these names, so the property would stay empty.

```kusto
| project customer_key = CustomerKey   // ⚠️ ATCK309
| project CustomerKey                  // ✅
```

**Fix:** project the PascalCase (or camelCase) name. Names are matched case-insensitively, so `customerKey` works too.

📄 [Full description](https://github.com/atc-net/atc-kusto/blob/main/docs/rules/ATCK309.md)

---

## 🔇 Suppressing a rule

ATCK301 to ATCK304 (a missing `.kusto` file, and parameter mismatches) guard against runtime errors and should not be suppressed. The projection rules can be suppressed where the mismatch is intended, with an `.editorconfig` entry or a `#pragma`:

```ini
[*.cs]
dotnet_diagnostic.ATCK307.severity = none
```

The [analyzer sample](https://github.com/atc-net/atc-kusto/tree/main/sample/Atc.Kusto.Analyzer.Sample) has one example per rule.
