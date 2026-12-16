# 🔧 Development Notes

Notes for contributors to the [atc-kusto](https://github.com/atc-net/atc-kusto) repository: the solution layout, how to build and test, how releases work, and the things that are easy to get wrong.

## 📑 Contents

- [📁 Solution structure](#-solution-structure)
- [🧩 Architecture](#-architecture)
- [🔨 Building and testing](#-building-and-testing)
- [📥 Ingestion and the Ingest V2 SDK](#-ingestion-and-the-ingest-v2-sdk)
- [🔍 The analyzer](#-the-analyzer)
- [🚀 Releases](#-releases)
- [📏 Conventions](#-conventions)

---

## 📁 Solution structure

| Path | Description |
| --- | --- |
| `src/Atc.Kusto/` | The library |
| `src/Atc.Kusto.Analyzer/` | Roslyn analyzer (rules ATCK301–ATCK309), bundled in the `Atc.Kusto` package |
| `src/Atc.Kusto.Analyzer.CodeFixes/` | Code fixes for the analyzer |
| `src/Atc.Kusto.CLI/` | The `atc-kusto` dotnet tool, released separately. It uses the Kusto SDK directly, not the library |
| `test/Atc.Kusto.Tests/` | Library unit tests |
| `test/Atc.Kusto.Analyzer.Tests/` | Analyzer unit tests |
| `test/Atc.Kusto.Analyzer.CodeFixes.Tests/` | Code fix unit tests |
| `test/Atc.Kusto.CLI.Tests/` | CLI unit tests |
| `sample/` | Runnable samples, see [[Samples]] |
| `docs/rules/` | One page per analyzer rule |

The solution targets .NET 10 (`net10.0`, set in `Directory.Build.props`); the analyzer projects target `netstandard2.0`.

---

## 🧩 Architecture

- **Scripts:** queries and commands are embedded `.kusto` resources paired with C# records (`KustoCommand`, `KustoCommand<T>`, `KustoQuery<T>`, `KustoStreamingQuery<T>`). Record properties become camelCase Kusto parameters.
- **Handlers:** `src/Atc.Kusto/Handlers/Internal/` has one handler per execution style: `SimpleQueryHandler`, `SimpleCommandHandler`, `SimpleCommandHandler<T>`, `StreamingQueryHandler`, `BufferedStreamingQueryHandler`, and `ExistingPagedStoredQueryHandler` / `NewPagedStoredQueryHandler` for paging.
- **Factories:** `ScriptHandlerFactory` creates handlers, `KustoProcessorFactory` creates processors, and `KustoClientProvider` caches the SDK clients per connection.
- **Registration:** `ConfigureAzureDataExplorer` registers everything with `TryAdd`, so calling it once per connection is safe.
- **Retries:** a Polly resilience pipeline for queries, using the registered `TimeProvider`.
- **Ingestion:** `src/Atc.Kusto/Ingestion/Internal/`, see [below](#-ingestion-and-the-ingest-v2-sdk).

---

## 🔨 Building and testing

```bash
# Build all projects
dotnet build

# Run all tests
dotnet test

# Run the tests of one project
dotnet test --project test/Atc.Kusto.Tests/Atc.Kusto.Tests.csproj

# Run specific tests - pass --project
dotnet test --project test/Atc.Kusto.Tests/Atc.Kusto.Tests.csproj --filter "FullyQualifiedName~SimpleQueryHandler"
```

- The tests use **xUnit v3** on **Microsoft.Testing.Platform**, selected in `global.json` (`"test": { "runner": "Microsoft.Testing.Platform" }`).
- A filtered `dotnet test` over the whole solution exits with **code 8** when one of the test projects runs no tests, even though every test passed. Pass `--project` when you filter.
- CI runs `dotnet test -c Release --no-build --filter-query "/[category!=integration]"`, the xUnit v3 query syntax.
- Analyzer tests use `Microsoft.CodeAnalysis.CSharp.Testing` (`CSharpAnalyzerTest<TAnalyzer, DefaultVerifier>`) and compile the test code against `ReferenceAssemblies.Net.Net100`.
- `Directory.Build.props` sets `TreatWarningsAsErrors`, `EnforceCodeStyleInBuild` and `AnalysisLevel` `latest-All`, so analyzer warnings fail the build. For example, xUnit1051 requires passing `TestContext.Current.CancellationToken` to methods that take a token.

---

## 📥 Ingestion and the Ingest V2 SDK

- `KustoIngestor` validates the request, serializes rows, logs, and turns SDK errors into a `KustoIngestionResult` (failures are returned, not thrown).
- `KustoIngestClient` is the **only** file that uses Kusto Ingest V2 types (`Microsoft.Azure.Kusto.Ingest.V2`, pinned to an exact pre-1.0 version). A test checks that no `Kusto.Ingest` types appear in the public API.
- `KustoIngestClient`'s class remarks list the SDK behaviours it works around. **Re-check each one when upgrading the SDK:**
  1. operation handles are (de)serialized with the invariant culture, because the SDK's own format depends on the machine's time separator;
  2. managed streaming is told to fall back to queued when streaming is unavailable;
  3. the client owns and disposes the uploader;
  4. the user-containers uploader fetches a token synchronously when it is built;
  5. the ingestion status is read from `IngestionMethod`;
  6. the caller's stream is passed wrapped in `NonClosingStream`, because the queued path closes it despite `leaveOpen: true`.
- **Unit tests replace the SDK with a fake**, so SDK behaviour is only verified by running the [ingestion sample](Samples) against a writable cluster. Run it after changing ingestion code or upgrading the SDK.

---

## 🔍 The analyzer

- The analyzer and code fixes reference **Roslyn 4.14.0** (`Microsoft.CodeAnalysis.CSharp` / `.Workspaces`), not the latest. A compiler can't load an analyzer built against a newer Roslyn than its own: it reports CS9057 and skips it. Keep the version low so the ATCK rules work with older SDKs and Visual Studio versions. `Microsoft.CodeAnalysis.Analyzers` and the test projects can use the latest version.
- New rules go in `AnalyzerReleases.Unshipped.md`, and each rule has a page in `docs/rules/`.
- `.kusto` files need both `<EmbeddedResource>` and `<AdditionalFiles>` in the project, or the analyzer can't see them.

---

## 🚀 Releases

Releases are made by [release-please](https://github.com/googleapis/release-please), from the conventional commits on `main`.

| Package | release-please path | Tag | Publish workflow |
| --- | --- | --- | --- |
| `Atc.Kusto` (library and analyzer) | `src` | `Atc.Kusto@vX.Y.Z` | `publish-atc-kusto.yml` |
| `atc-kusto` (CLI) | `src/Atc.Kusto.CLI` | `atc-kusto-cli@vX.Y.Z` | `publish-atc-kusto-cli.yml` |

- The packages are released independently, each with its own release PR and changelog.
- release-please creates the tag with a personal access token, so the tag push starts the matching publish workflow (tags created with the default `GITHUB_TOKEN` don't start workflows).
- The publish workflows push to NuGet with **Trusted Publishing** (OIDC, `NuGet/login`). nuget.org has one Trusted Publishing policy per workflow file.
- The tag pattern in each publish workflow must match the `component` name in `release-please-config.json`.
- Commits of the types in `changelog-sections` (`feat`, `fix`, `perf`, `revert`) end up in the changelog and trigger a release; `!` or a `BREAKING CHANGE:` footer makes it a major one. `chore`, `build`, `ci`, `docs` and `test` commits don't trigger a release.
- A commit belongs to every package whose files it touches. A `feat` or `fix` that also touches `src/Atc.Kusto.CLI` releases the CLI too.
- Merge pull requests with **rebase**, not squash, so release-please sees every conventional commit.

---

## 📏 Conventions

- Conventional commits (`type(scope): description`).
- GitHub Actions are pinned to commit SHAs, with the version in a comment.
- Coding rules come from [atc-coding-rules](https://github.com/atc-net/atc-coding-rules) (`.editorconfig` files, updated with `atc-coding-rules-updater`).
- C# files don't end with a newline (StyleCop SA1518), and parameters of multi-parameter methods go on separate lines (ATC202).
