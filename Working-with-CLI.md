# 🖥️ Working with CLI

The `atc-kusto` tool runs Kusto queries, browses databases and tables, manages saved cluster connections, and exports database schemas as `.kql` files, with several output formats. New to the tool? Start with [[Getting Started with CLI]].

## 📑 Contents

- [📦 Installation](#-installation)
- [🔐 Authentication](#-authentication)
- [📁 Configuration](#-configuration)
- [🌱 Environment variables](#-environment-variables)
- [🔌 Connection options](#-connection-options)
- [🌐 Cluster commands](#-cluster-commands)
- [🔎 Query command](#-query-command)
- [🗃 Database commands](#-database-commands)
- [📋 Table commands](#-table-commands)
- [📤 Export commands](#-export-commands)

---

## 📦 Installation

The tool needs the **.NET 10 runtime** or later.

```bash
dotnet tool install --global atc-kusto
```

Or run it directly from a clone of the repository:

```bash
dotnet run --project src/Atc.Kusto.CLI
```

---

## 🔐 Authentication

The CLI uses `DefaultAzureCredential` from Azure Identity, scoped to the tenant specified via `--tenant-id`. This supports several authentication methods, including:

- Azure CLI (`az login --tenant <GUID>`)
- Visual Studio / VS Code credentials
- Managed Identity (when running in Azure)
- Environment variables

Make sure you are signed in before running commands, for example via `az login --tenant <GUID>`.

> 💡 `DefaultAzureCredential` uses the first source that has a signed-in account. If you have several accounts (e.g. a normal and an admin account) signed in through different tools, the CLI may use another account than you expect.

---

## 📁 Configuration

The CLI stores saved clusters and default databases at:

| Platform | Path |
| --- | --- |
| Default | `{LocalApplicationData}/atc-kusto/config.json` |
| Windows | `%LOCALAPPDATA%\atc-kusto\config.json` |
| Linux/macOS | `~/.local/share/atc-kusto/config.json` |

To use another file, set the `KUSTO_CLI_CONFIG_PATH` environment variable.

---

## 🌱 Environment variables

| Variable | Description |
|----------|-------------|
| `ATC_KUSTO_NO_UPDATE_CHECK=1` | Disable the NuGet update check on startup |
| `KUSTO_CLI_CONFIG_PATH` | Use another config file (see [Configuration](#-configuration)) |

In a terminal, the tool starts with the ATC banner and checks nuget.org for a newer version, for at most 2 seconds. When there is one, it shows the `dotnet tool update -g atc-kusto` command.

The banner and the update check are skipped when the output is redirected (a pipe, a file, a CI log, a coding agent), for `--format json`, `markdown` (`md`), `csv` and `tsv`, and for `-v` and `--version`. With those formats the log lines go to standard error, so standard output holds only the result. The update check is also skipped for `-h` and `--help`, and in CI environments (`CI` set to `true` or `1`).

---

## 🔌 Connection options

All commands that connect to a cluster accept these options:

| Option | Description |
|--------|-------------|
| `--tenant-id <GUID>` | **(Required)** Microsoft Entra (Azure AD) tenant ID |
| `--cluster-url <URL>` | Kusto cluster URL (e.g. `https://mycluster.kusto.windows.net`) |
| `--cluster <NAME>` | Saved cluster name (from `cluster add`) |
| `--database <NAME>` | Database name |

You must provide either `--cluster-url` or `--cluster`, or have a default cluster configured. Similarly, `--database` can be omitted if a default database is set for the cluster.

---

## 🌐 Cluster commands

Save cluster connections by name so you can reference them with `--cluster` instead of typing full URLs.

| Command | Description |
|---------|-------------|
| `cluster list` | List all saved clusters |
| `cluster show <name>` | Show details for a saved cluster |
| `cluster add <name> <url>` | Save a new cluster connection (`--use` to set as default) |
| `cluster remove <name>` | Remove a saved cluster |
| `cluster set-default <name>` | Set the default cluster |

```bash
# Add a cluster and set it as default
atc-kusto cluster add prod https://prod.kusto.windows.net --use

# List saved clusters
atc-kusto cluster list

# Switch default cluster
atc-kusto cluster set-default staging
```

The first cluster you add becomes the default automatically.

---

## 🔎 Query command

Execute KQL queries against a Kusto database with inline text, files, or stdin.

```bash
# Inline query
atc-kusto query "StormEvents | take 5" --tenant-id <GUID> --cluster prod --database Samples

# From a file
atc-kusto query --file myquery.kql --tenant-id <GUID> --cluster prod --database Samples

# From specific lines in a file (line range syntax: path:start-end)
atc-kusto query --file queries.kql:12-15 --tenant-id <GUID> --cluster prod --database Samples

# From stdin
echo "StormEvents | count" | atc-kusto query - --tenant-id <GUID> --cluster prod --database Samples
```

### Query options

| Option | Description |
|--------|-------------|
| `[QUERY]` | Inline KQL query text, or `-` to read from stdin |
| `--file\|-f <PATH>` | Read query from a file (supports `:start-end` line range) |
| `--format <FORMAT>` | Output format: `human`, `json`, `markdown` (or `md`), `csv`, `tsv` (default: `human`) |
| `--show-stats` | Include query execution statistics in output |

### Output formats

| Format | Description |
|--------|-------------|
| `human` | Spectre.Console table with ANSI colors and borders (default) |
| `json` | JSON array for scripting and automation |
| `markdown` | GitHub Flavored Markdown table (`md` is accepted as an alias) |
| `csv` | Comma-separated values (RFC 4180 quoting) |
| `tsv` | Tab-separated values |

```bash
# JSON output for scripting
atc-kusto query "StormEvents | take 5" --format json --tenant-id <GUID>

# Markdown output
atc-kusto query "StormEvents | take 5" --format markdown --tenant-id <GUID>

# CSV output redirected to file
atc-kusto query "StormEvents | take 5" --format csv --tenant-id <GUID> > results.csv

# TSV output redirected to file
atc-kusto query "StormEvents | take 5" --format tsv --tenant-id <GUID> > results.tsv
```

### Query validation

Queries are validated locally using the KQL parser before being sent to the server. Syntax errors are reported with line and column numbers without a network round-trip. Errors such as an unknown table or column are only found by the cluster.

### Query statistics

Use `--show-stats` to display execution statistics after query results. Statistics include CPU time, memory usage, cache hit/miss ratios, extents scanned, and result size.

```bash
atc-kusto query "StormEvents | count" --show-stats --tenant-id <GUID>
```

> ⚠️ `--show-stats` cannot be used with `--format csv` or `--format tsv`.

### Web Explorer link

For recognized Azure cloud clusters, query results include a deep-link URL to open the query in the Azure Data Explorer web UI. The query is GZip-compressed and Base64-encoded in the URL.

Supported clouds: Public (`.kusto.windows.net`, `.kusto.data.microsoft.com`, `.kusto.fabric.microsoft.com`), US Government (`.kusto.usgovcloudapi.net`), China (`.kusto.chinacloudapi.cn`).

---

## 🗃 Database commands

| Command | Description |
|---------|-------------|
| `database list` | List databases in a cluster |
| `database show <name>` | Show details for a database (accepts `--format`) |
| `database set-default <name>` | Set the default database for a cluster |

Options for `database list`:

| Option | Description |
|--------|-------------|
| `--format <FORMAT>` | Output format: `human`, `json`, `markdown` (`md` is accepted as an alias) (default: `human`) |
| `--filter <PATTERN>` | Filter databases by name. Supports `^prefix`, `suffix$`, `^exact$`, or plain substring match |
| `--take <N>` | Limit the number of results returned |

```bash
# List databases (with optional filter)
atc-kusto database list --tenant-id <GUID> --cluster prod
atc-kusto database list --filter "^prod" --tenant-id <GUID> --cluster prod

# Set default database for a cluster
atc-kusto database set-default Samples --tenant-id <GUID> --cluster help
```

---

## 📋 Table commands

| Command | Description |
|---------|-------------|
| `table list` | List tables in a database |
| `table show <name>` | Show table schema and column details (accepts `--format`) |

Options for `table list`:

| Option | Description |
|--------|-------------|
| `--format <FORMAT>` | Output format: `human`, `json`, `markdown` (`md` is accepted as an alias) (default: `human`) |
| `--filter <PATTERN>` | Filter tables by name. Supports `^prefix`, `suffix$`, `^exact$`, or plain substring match |
| `--take <N>` | Limit the number of results returned |

```bash
# List tables (with optional filter and limit)
atc-kusto table list --tenant-id <GUID> --cluster prod --database MyDb
atc-kusto table list --filter "Storm" --take 10 --tenant-id <GUID> --cluster prod --database MyDb

# Show table schema
atc-kusto table show StormEvents --tenant-id <GUID> --cluster prod --database Samples
```

---

## 📤 Export commands

Export Azure Data Explorer database schemas as `.kql` files for version control and review.

| Command | Description |
|---------|-------------|
| `export schema` | Export the full database schema (tables, functions, materialized views, external tables, and policies) |
| `export tables` | Export table schemas only |
| `export functions` | Export functions only |
| `export materialized-views` | Export materialized views only |
| `export external-tables` | Export external tables only |
| `export policies` | Export retention and caching policies only |

```bash
atc-kusto export schema \
  --tenant-id <GUID> \
  --cluster-url https://mycluster.kusto.windows.net \
  --database MyDatabase \
  --output-dir ./kusto-schema
```

This produces the following directory structure:

```text
kusto-schema/
├── Tables/
│   └── MyTable.kql
├── Functions/
│   └── MyFunction.kql
├── MaterializedViews/
│   └── DailySales.kql
├── ExternalTables/
│   └── ExternalLogs.kql
└── Policies/
    ├── Database_RetentionPolicy.kql
    ├── Database_CachingPolicy.kql
    ├── MyTable_RetentionPolicy.kql
    └── MyTable_CachingPolicy.kql
```

| Option | Description |
|--------|-------------|
| `--output-dir <PATH>` | Output directory (defaults to current directory) |

All export commands also accept the [connection options](#-connection-options) (`--tenant-id`, `--cluster-url`, `--cluster`, `--database`).

---

## 🧩 The CLI and the library

The CLI uses the Kusto SDK directly and runs any KQL you give it. It doesn't use the library's `IKustoProcessor` or `IKustoIngestor`, and it has no ingestion command. It is released as its own package, `atc-kusto`, with its own version.
