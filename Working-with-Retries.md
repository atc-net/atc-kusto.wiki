# 🔄 Working with Retries

Atc.Kusto retries queries that hit a temporary error, and fails at once when retrying can't help.

## 📖 Overview

Queries (`ExecuteQuery`, and every page of `ExecutePagedQuery`) are retried automatically: up to **3 retries**, waiting 3, 6 and 12 seconds. Each retry is logged as a warning. Page 1 of a paged query is created with a control command, which is safe to retry because it replaces the stored result.

| What | Retried by Atc.Kusto |
| --- | --- |
| `ExecuteQuery` | ✅ Yes |
| `ExecutePagedQuery` (every page) | ✅ Yes |
| The cluster health check (an ordinary query) | ✅ Yes |
| `ExecuteCommand` | ❌ No, unless the cluster throttles it and you set the waits (see [Retrying throttled commands](Working-with-Query-Options#retrying-throttled-commands)) |
| `ExecuteStreamingQuery` / `ExecuteBufferedStreamingQuery` | ❌ No |
| Ingestion | ❌ No: the Ingest V2 SDK retries on its own |

---

## 🎯 What is retried

Only failures that can succeed on a later attempt are retried:

| Retried | Not retried |
|---|---|
| Throttling, service timeouts, service unavailable, connection and network failures | Syntax and semantic errors (e.g. a misspelled column), database or table not found, access denied by the cluster |
| Sign-in failures (getting a token), e.g. a managed identity that is not ready yet right after a deploy | Errors in your own code, such as a result that cannot be mapped to your type |
| Any other Kusto error the SDK marks as transient (`KustoException.IsPermanent == false`) | Anything after **your** `CancellationToken` was cancelled |

So a broken query fails at once instead of after ~20 seconds of retries.

Sign-in failures are always retried because a temporary one cannot be told apart from a misconfigured credential, so a wrong credential still takes ~20 seconds to fail.

When the retries don't help, the last error is thrown (see [When a query fails](Working-with-Queries#-when-a-query-fails)).

---

## ⏰ The clock behind the retries

The waits between retries, and the durations that the health check and ingestion report, use the `TimeProvider` registered in dependency injection. Atc.Kusto registers `TimeProvider.System` unless your app already registers one, and uses your app's `TimeProvider` when you register one, before or after `ConfigureAzureDataExplorer`.

So if your tests register a fake clock, such as `FakeTimeProvider`, a query that hits a temporary error waits until the test moves the clock forward (3, 6 and 12 seconds), and the health check reports a duration of 0. Tests that replace `IKustoProcessor` with a mock are not affected.

```csharp
var timeProvider = new FakeTimeProvider();

services.AddSingleton<TimeProvider>(timeProvider);
services.ConfigureAzureDataExplorer(options => { /* ... */ });

// A query that hits a temporary error now waits until the test advances the clock:
timeProvider.Advance(TimeSpan.FromSeconds(3));
```

---

## 🔁 Ingestion

Ingestion isn't retried by Atc.Kusto. The Ingest V2 SDK already retries transient failures, and a second retry layer would only add duplicates. Kusto ingestion is at-least-once, so read [Retries and duplicates](Working-with-Ingestion#-retries-and-duplicates) before you retry a `Failed` ingestion yourself.
