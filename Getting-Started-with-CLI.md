# 🖥️ Getting Started with CLI

The `atc-kusto` tool runs Kusto queries from the command line, browses databases and tables, and exports database schemas as `.kql` files. This guide gets you from installation to your first query.

For every command and option, see [[Working with CLI]].

## 📋 Prerequisites

- The **.NET 10 runtime** or later
- The tenant id (GUID) of the cluster's Microsoft Entra tenant
- An identity that `DefaultAzureCredential` can find, for example after `az login --tenant <GUID>`

---

## 1️⃣ Install the tool

```bash
dotnet tool install --global atc-kusto
```

Or run it from a clone of the repository:

```bash
dotnet run --project src/Atc.Kusto.CLI
```

## 2️⃣ Sign in

The CLI uses `DefaultAzureCredential`, scoped to the tenant you pass with `--tenant-id`. The simplest way is the Azure CLI:

```bash
az login --tenant <GUID>
```

> 💡 `DefaultAzureCredential` tries several sources in turn (environment variables, managed identity, Visual Studio, Azure CLI, …). If you have more than one account signed in, the tool may use a different one than you expect.

## 3️⃣ Save a cluster and a default database

Saving a cluster lets you use `--cluster <name>` instead of the full URL. The first cluster you add becomes the default:

```bash
atc-kusto cluster add help https://help.kusto.windows.net --use
atc-kusto database set-default Samples --tenant-id <GUID> --cluster help
```

## 4️⃣ Run a query

With a default cluster and database, only the query and the tenant are needed:

```bash
atc-kusto query "StormEvents | take 5" --tenant-id <GUID>
```

The query is checked locally with the KQL parser first, so a syntax error is reported with its line and column without a call to the cluster.

## 5️⃣ Choose an output format

```bash
# Top 10 states as CSV, written to a file
atc-kusto query "StormEvents | summarize Count=count() by State | top 10 by Count desc" \
  --tenant-id <GUID> --format csv > top-states.csv

# JSON for scripting
atc-kusto query "StormEvents | take 5" --format json --tenant-id <GUID>
```

Formats: `human` (default), `json`, `markdown` (or `md`), `csv` and `tsv`.

## 6️⃣ Run a query from a file

```bash
# The whole file
atc-kusto query --file myquery.kql --tenant-id <GUID>

# Only lines 5 to 10
atc-kusto query --file queries.kql:5-10 --tenant-id <GUID>
```

---

## 🔜 Next steps

- 🗂️ Browse databases and tables, and export a schema: [[Working with CLI]]
- ⚙️ Where the CLI stores saved clusters: [Configuration](Working-with-CLI#-configuration)
