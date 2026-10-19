# 🛑 Working with Cancellation

Atc.Kusto supports cooperative cancellation via `CancellationToken` for all query types. In addition to local cancellation, the library can also send a server-side cancel command, so the running Kusto query is aborted in the cluster.

## 📑 Contents

- [📖 What happens when you cancel](#-what-happens-when-you-cancel)
- [📬 Commands can't be cancelled once sent](#-commands-cant-be-cancelled-once-sent)
- [🌐 Server-side cancellation](#-server-side-cancellation)
- [💡 Examples](#-examples)

---

## 📖 What happens when you cancel

When **your** `CancellationToken` is cancelled, the query methods of `IKustoProcessor` end with an `OperationCanceledException`, never with `null`, an error result or an error log (commands are the exception, see [below](#-commands-cant-be-cancelled-once-sent)):

- The Kusto SDK often reports a cancelled request with its own exceptions, such as `KustoClientRequestCanceledByUserException`, or with a service error once the server-side cancel has stopped the query. These are translated into an `OperationCanceledException` that carries your token and keeps the SDK's exception as `InnerException`.
- An `OperationCanceledException` that was already thrown is rethrown unchanged. That's also the case when your token was not cancelled, for example when the SDK reports an HTTP timeout as a `TaskCanceledException`.
- Hosts like ASP.NET Core recognise `OperationCanceledException` as cancellation, so a client that disconnects mid-query doesn't produce an error log or a 500 response.

This applies to queries, paged queries, streaming and buffered streaming queries, and commands. For a streaming query it also covers the token you pass through `.WithCancellation(token)`, which is how ASP.NET Core passes `RequestAborted` when an endpoint returns the stream.

The SDK's exceptions are only translated when your token was cancelled. A `KustoClientRequestCanceledByUserException` raised for another reason, for example someone running `.cancel query` against your request, is handled like any other failure.

The built-in health check follows the same rule: when its token is cancelled it throws, so the health check service reports a timeout as a timeout and stops quietly on shutdown, instead of reporting the cluster as unhealthy. Ingestion throws `OperationCanceledException` too, with the original exception, if any, as `InnerException`.

---

## 📬 Commands can't be cancelled once sent

**Commands** (`ExecuteCommand`, and creating the first page of a paged query) cannot be cancelled once they are sent: the Kusto SDK has no cancellation for control commands.

- If your token is already cancelled, the command is not sent.
- If it is cancelled while the command runs, the command completes and its outcome is reported as usual.

So the result you see always matches what happened on the cluster.

---

## 🌐 Server-side cancellation

Server-side cancel is **enabled by default** and can be turned off per call:

- for queries: `AtcQueryOptions.EnableServerSideCancellation`;
- for streaming queries: `AtcStreamingQueryOptions.EnableServerSideCancellation`.

Paged queries always use it for page 2 and later; page 1 is a command, which can't be cancelled once it is sent.

### Performance implications

Server-side cancel costs nothing until your token is cancelled: Atc.Kusto only registers a callback on the token. When the token is cancelled, it sends one `.cancel query` command in the background, which doesn't delay the `OperationCanceledException` you get.

| Setting | What the cluster does |
| --- | --- |
| **On (default)** | Stops the query, which frees its CPU and memory for other queries. |
| **Off** | Keeps running the query until it completes or times out, although nobody reads the result. |

When the cancel command fails, that's logged as an error, and you still get the `OperationCanceledException` as usual. There is rarely a reason to turn it off.

---

## 💡 Examples

Direct streaming with cancellation enabled (default):

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(1));
await foreach (var row in processor.ExecuteStreamingQuery(new CustomersStreamingQuery(), cts.Token))
{
    // consume rows
}
```

Opt out of server-side cancellation:

```csharp
var options = new AtcStreamingQueryOptions { EnableServerSideCancellation = false };
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(1));
await foreach (var row in processor.ExecuteStreamingQuery(new CustomersStreamingQuery(), options, cts.Token))
{
    // consume rows
}
```

The [API sample](https://github.com/atc-net/atc-kusto/tree/main/sample/Atc.Kusto.Api.Sample) has two endpoints that demonstrate the difference:

- `GET /customers/stream-cancel-demo`
- `GET /customers/stream-cancel-demo-no-server`
