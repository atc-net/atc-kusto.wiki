# 🛠 Working with Commands

Management commands start with a dot, such as `.show tables`, `.create-merge table` or `.set-or-append`. You add them like a query (see [[Working with Queries]]) and run them with `ExecuteCommand`. Unlike a query, a command is not retried, except [when the cluster throttles it and you ask for it](#-retrying-throttled-commands), and it [can't be cancelled once it's sent](Working-with-Cancellation#-commands-cant-be-cancelled-once-sent).

## 📑 Contents

- [📤 Commands without a result](#-commands-without-a-result)
- [📥 Commands that return rows](#-commands-that-return-rows)
- [📜 Running several commands as a script](#-running-several-commands-as-a-script)
- [🧱 Building the command text in code](#-building-the-command-text-in-code)
- [🔧 Command options](#-command-options)
- [🔁 Retrying throttled commands](#-retrying-throttled-commands)

---

## 📤 Commands without a result

A `KustoCommand` is a `.kusto` file and a record, just like a query. It can declare query parameters too, for example in the query part of `.set-or-append`:

```csharp
// file: AppendDailyTotalsCommand.cs
public record AppendDailyTotalsCommand(
    DateTimeOffset FromUtc,
    DateTimeOffset ToUtc,
    IReadOnlyList<string> DeviceIds)
    : KustoCommand;
```

```kusto
// file: AppendDailyTotalsCommand.kusto
.set-or-append DailyTotals <|
    declare query_parameters (
        fromUtc:datetime,
        toUtc:datetime,
        deviceIds:dynamic)
    ;
    CalculateDailyTotals(fromUtc, toUtc, deviceIds)
```

```csharp
await processor.ExecuteCommand(
    new AppendDailyTotalsCommand(fromUtc, toUtc, deviceIds),
    cancellationToken);
```

When the command fails, `ExecuteCommand` throws the exception as it is, usually a `KustoException`.

---

## 📥 Commands that return rows

A `KustoCommand<T>` returns its rows as an array, `T[]`, like a `KustoQuery<T>`:

```csharp
// file: ShowTablesCommand.cs
public record TableInfo(string TableName, string Folder);

public record ShowTablesCommand
    : KustoCommand<TableInfo>;
```

```kusto
// file: ShowTablesCommand.kusto
.show tables
| project TableName, Folder
```

```csharp
TableInfo[]? tables = await processor.ExecuteCommand(
    new ShowTablesCommand(),
    cancellationToken);
```

The final `| project` is optional: columns that `T` doesn't have are ignored. When a `.show` command has one, the [analyzer](Analyzer-Rules) checks it against `T`. To return something other than an array, implement `IKustoCommand<T>` and its `ReadResult` method yourself.

---

## 📜 Running several commands as a script

`KustoDatabaseScriptCommand` runs several commands in one call, with [`.execute database script`](https://learn.microsoft.com/kusto/management/execute-database-script), for example to set up a test database. It needs no `.kusto` file:

```csharp
const string script = """
    .create-merge table Devices (DeviceId:guid, Name:string)

    .alter-merge table Devices policy retention softdelete = 365d
    """;

var results = await processor.ExecuteCommand(
    new KustoDatabaseScriptCommand(script),
    cancellationToken);
```

The result has a row for each command that ran, with `OperationId`, `CommandType`, `CommandText`, `Result` and `Reason`. The second argument chooses what happens when a command in the script fails:

| `KustoScriptErrorMode` | The rest of the script | How you see the failure |
| --- | --- | --- |
| `ThrowOnErrors` (default) | Not run | `ExecuteCommand` throws |
| `StopOnFirstError` | Not run | A row with `Result` = `Failed`. Check the rows: `ExecuteCommand` doesn't throw |
| `ContinueOnErrors` | Run | A row with `Result` = `Failed`. Check the rows: `ExecuteCommand` doesn't throw |

With the last two, the rows are the only sign that something went wrong:

```csharp
var results = await processor.ExecuteCommand(
    new KustoDatabaseScriptCommand(script, KustoScriptErrorMode.ContinueOnErrors),
    cancellationToken);

foreach (var failed in results!.Where(x => x.Result == "Failed"))
{
    logger.LogError("{Command} failed: {Reason}", failed.CommandText, failed.Reason);
}
```

- **Never put user input in the script.** It's sent to the cluster as it is.
- The commands that ran before the failed one are not rolled back. Use commands that can be run again, such as `.create-merge table`.
- `.show` commands in a script are not run. They are reported with `Result` = `Skipped`.
- The script needs database admin permissions.

---

## 🧱 Building the command text in code

A query parameter is a value, such as a date or an id. It can't be the name of the table that a command creates, changes or drops, because Kusto reads the name in the command literally:

```kusto
.drop table tableName ifexists
```

This drops a table that is called `tableName`, also when you send a parameter `tableName` with the value `Devices`.

So when the name is only known at run time, put it in the command text yourself. Override `GetQueryText()` instead of adding a `.kusto` file, and build the text from the record's properties:

```csharp
public sealed record DropTableCommand(string TableName)
    : KustoCommand
{
    public override string GetQueryText()
        => $".drop table ['{TableName}'] ifexists";
}
```

```csharp
await processor.ExecuteCommand(
    new DropTableCommand("Devices"),
    cancellationToken);
// Sends: .drop table ['Devices'] ifexists
```

The text is sent to the cluster as it is, so never build it from user input.

Reading from a table is different: the query part of a command, and a normal query, can use a parameter as the table name with `table()`:

```kusto
.set-or-append DevicesCopy <|
    declare query_parameters (tableName:string);
    table(tableName)
```

---

## 🔧 Command options

`ExecuteCommand` takes an `AtcCommandOptions`:

| Option | Kusto request property | What it does |
| --- | --- | --- |
| `CommandTimeout` | `servertimeout` | How long the cluster runs the command before it times out. Default: the Kusto default for management commands, 10 minutes. Must be more than zero and at most 1 hour, the longest timeout Kusto allows; any other value throws `ArgumentOutOfRangeException` before the command is sent. |
| `LogQueryParameters` | `query_log_query_parameters` | Logs the values of the command's query parameters. `.show commands` and `.show commands-and-queries` then show them under `Parameters` in the `ClientRequestProperties` column; without it they show `*****`. Default `false`. |
| `ThrottledRetryDelays` | | How long to wait before each retry when the cluster throttles the command. Default `null`: the command is sent once. See [Retrying throttled commands](#-retrying-throttled-commands). |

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

---

## 🔁 Retrying throttled commands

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
