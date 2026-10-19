# 📄 Working with Paged Queries

`ExecutePagedQuery` returns a large result one page at a time, without running the query again for every page.

## 📑 Contents

- [📖 How paging works](#-how-paging-works)
- [🔑 Continuation tokens](#-continuation-tokens)
- [⏳ When the stored result has expired](#-when-the-stored-result-has-expired)
- [🔢 Total count](#-total-count)
- [🚨 Errors](#-errors)

---

## 📖 How paging works

The first call runs the query once and saves the whole result in the cluster as a *stored query result*, then returns the first page and a `ContinuationToken`. Pass the token back to get the next page: it is read from the saved result, without running the query again. When `ContinuationToken` is `null`, there are no more pages.

A full page always gets a token, because there may be more items. So when the number of items is an exact multiple of the page size, the last call returns an empty page without a token. With the [total count](#-total-count), paging stops at the last full page instead.

```csharp
app.MapGet(
    "/customers",
    async static (
        [FromHeader(Name = "x-client-session-id")] string? sessionId,
        [FromHeader(Name = "x-pageSize")] int? pageSize,
        [FromHeader(Name = "x-continuation-token")] string? continuationToken,
        IKustoProcessor processor,
        CancellationToken cancellationToken)
        => await processor.ExecutePagedQuery(
            new CustomersQuery(),
            sessionId,
            pageSize ?? 100,
            continuationToken,
            cancellationToken))
    .WithName("GetCustomers");
```

| Parameter | Description |
| --- | --- |
| `query` | A `KustoQuery<T>` (any `IKustoQuery<IReadOnlyList<T>>`). |
| `sessionId` | Optional. Without it, every call for page 1 saves a new stored result, so two users never share one. With it, starting again from page 1 with the same query and parameter values replaces that session's stored result instead of adding another one. |
| `pageSize` | The number of items per page; must be at least 1 (otherwise `ArgumentOutOfRangeException`). `null` runs the query once and returns every item in one page. |
| `continuationToken` | `null` for page 1, then the `ContinuationToken` of the previous page. |
| `options` | Optional `AtcPagedQueryOptions`, see [Total count](#-total-count). |

The result is a `PagedResult<T>` with `Items`, `ContinuationToken` and `TotalCount`.

> 💡 Sort a paged query with an `order by` that includes a unique column. See [When the stored result has expired](#-when-the-stored-result-has-expired) for why.

---

## 🔑 Continuation tokens

A token looks like `v2;{nonce};{itemsReturned}`, followed by `;{totalCount}` when the [total count](#-total-count) was requested. The nonce is a random value created on page 1 when there is no session id.

The token doesn't contain the name of the stored result. The name is calculated on the server, on every page, from the query type, the query text, the parameter values, the session id and the nonce. So:

- a token only reads the stored result of the exact query it was created for. Used with other parameter values (for example another customer), it finds no stored result, so it is handled like an [expired one](#-when-the-stored-result-has-expired): the query runs again with the new values, and you get the rows at the token's position in that new result. Never the rows of the first query;
- a token that was edited can't point at another stored result. At most it makes the query run again.

---

## ⏳ When the stored result has expired

The cluster deletes a stored result after `AtcKustoOptions.PagedResultExpiration`: 1 hour by default, and anything from 1 second to 24 hours (whole seconds). A value outside that range makes every paged query on that connection throw `InvalidOperationException`. A page requested after that runs the query again, saves the new result under the same name, and returns the requested page.

The new run uses the data as it is now, so rows that were added or removed in the meantime can shift between pages: a page can repeat rows or skip some.

> ⚠️ **Sort a paged query with an `order by` that includes a unique column**, such as `| order by Name asc, Id asc`, so a new run numbers the rows the same way. The `order by` can come before the final `project`, which keeps the order. Without a sort order, the rows can come back in a completely different order. Sorting is cheap for lists that are paged through, and only page 1 (or a new run) runs the query.

A longer expiration means fewer new runs, while the cluster keeps each result for longer:

```csharp
services.ConfigureAzureDataExplorer(options =>
{
    options.HostAddress = new Uri("https://mycluster.westeurope.kusto.windows.net");
    options.DatabaseName = "MyDatabase";
    options.Credential = new DefaultAzureCredential();
    options.PagedResultExpiration = TimeSpan.FromHours(4);
});
```

---

## 🔢 Total count

To also get the total number of items across all pages, pass `AtcPagedQueryOptions`:

```csharp
var result = await processor.ExecutePagedQuery(
    new CustomersQuery(),
    sessionId,
    pageSize: 100,
    continuationToken,
    new AtcPagedQueryOptions
    {
        IncludeTotalCount = true,
    },
    cancellationToken);

long? total = result?.TotalCount;
```

The total count is opt-in: without it, `TotalCount` is `null` and nothing else changes. When it is requested:

- when page 1 isn't full, its item count is the total;
- when page 1 is full, the total is read once from the stored result's metadata (`.show stored_query_results`), which doesn't run the query again;
- the total travels in the continuation token, so later pages need no extra call, and paging stops as soon as the total is reached;
- after a new run of an expired result, the total is read again.

---

## 🚨 Errors

Temporary errors are retried on every page (see [[Working with Retries]]). An error that remains is thrown, on every page, just like [`ExecuteQuery`](Working-with-Queries#-when-a-query-fails). A client can then ask for the same page again with the same continuation token.

`ExecutePagedQuery` returns `null` only for a continuation token it can't read: one that isn't in the format above, such as a token from before 4.0.

Paged queries don't take [per-call query options](Working-with-Query-Options) and always use server-side cancellation for page 2 and later; page 1 is created with a control command, which can't be cancelled once it is sent (see [[Working with Cancellation]]).
