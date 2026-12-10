# ConnectionStore

> **File:** `src/Decho/Services/ConnectionStore.cs`  
> **Kind:** class

```csharp
internal sealed class ConnectionStore : IConnectionStore
```


ConnectionStore is a thin, in-memory repository that maps `string` server URLs to their corresponding [`ServerConnection`](ServerConnection.cs.md) instances. It implements [`IConnectionStore`](IConnectionStore.cs.md) by delegating storage to a provided `Dictionary<string, ServerConnection>` and exposing a `Get` method that returns the [`ServerConnection`](ServerConnection.cs.md) for a given `serverUrl` or `null` if the URL is not present.

## Remarks
ConnectionStore serves as a small abstraction over the backing dictionary to satisfy the [`IConnectionStore`](IConnectionStore.cs.md) contract and localize retrieval logic. This decouples callers from the concrete storage type and makes future storage strategies (for example, caching or lazy loading) easier to swap in without touching consumer code.

## Notes
- `Get` returns `null` when the requested `serverUrl` is not present in the store; callers should handle this possibility.