# 💓 Working with Health Checks

Atc.Kusto includes a health check for Azure Data Explorer clusters that plugs into ASP.NET Core's Health Checks API, and an injectable service to check a cluster from your own code.

## 🔧 Setup

Add the check with `AddKustoClusterDiagnosticsHealthCheck`. Every parameter is optional:

```csharp
builder.Services
    .AddHealthChecks()
    .AddKustoClusterDiagnosticsHealthCheck(
        name: "adx",                              // default "kusto"
        connectionName: null,                     // a named connection, or null for the default one
        databaseName: null,                       // null uses the connection's DatabaseName
        failureStatus: HealthStatus.Unhealthy,    // reported when the cluster is not healthy (default Unhealthy)
        tags: ["adx", "database"],
        timeout: TimeSpan.FromSeconds(30));
```

The check runs `.show diagnostics` on the cluster. It's an ordinary query, so it's [retried](Working-with-Retries) like any other: when the cluster can't be reached, the check reports after about 20 seconds of retries. Set `timeout` to report sooner.

---

## 🚦 Health statuses

| Cluster diagnostics | Health status |
| --- | --- |
| Healthy | `Healthy` |
| Healthy, but attention required | `Degraded` |
| Not healthy | `failureStatus` (default `Unhealthy`) |
| The check fails, e.g. the cluster can't be reached | `failureStatus`, with the error message and the exception |
| Healthy, but scale-out recommended | `Healthy` (see `isScaleOutRequired` below) |

When the health check service cancels the check (its `timeout`, or shutdown), the check throws `OperationCanceledException`, so it's reported as a timeout instead of an unhealthy cluster.

---

## 📋 Response data

The health check result's `Data` contains:

| Key | Value |
| --- | --- |
| `duration` | How long the check took. |
| `isAttentionRequired` | Whether the cluster requires attention. |
| `isScaleOutRequired` | Whether scaling out the cluster is recommended. |
| `notHealthyReason` | Why the cluster isn't healthy (only when there is a reason). |
| `attentionRequiredReason` | Why attention is required (only when there is a reason). |

`duration` is measured with the registered `TimeProvider` (see [The clock behind the retries](Working-with-Retries#-the-clock-behind-the-retries)).

---

## 💻 Checking a cluster from code

`IKustoClusterDiagnosticsHealthCheck` is registered by `ConfigureAzureDataExplorer(...)`, so you can also check a cluster from your own code:

```csharp
public sealed class ClusterStatusService(
    IKustoClusterDiagnosticsHealthCheck healthCheck)
{
    public async Task<bool> IsClusterHealthyAsync(
        CancellationToken cancellationToken)
    {
        var result = await healthCheck.CheckHealthAsync(
            connectionName: "Reporting",
            cancellationToken: cancellationToken);

        if (!result.IsHealthy)
        {
            Console.WriteLine($"Cluster unhealthy: {result.NotHealthyReason}");
        }

        return result.IsHealthy;
    }
}
```

`CheckHealthAsync` doesn't throw when the cluster is unhealthy or can't be reached: it returns a result with `IsHealthy = false` and the reason. It only throws `OperationCanceledException` when your token is cancelled.

For a complete example, see the [health check sample](https://github.com/atc-net/atc-kusto/tree/main/sample/Atc.Kusto.HealthCheck.Sample).
