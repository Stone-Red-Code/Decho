# IConnectionStore

> **File:** `src/Decho/Services/IConnectionStore.cs`  
> **Kind:** interface

```csharp
internal interface IConnectionStore
```


IConnectionStore is an internal contract that exposes a single method for retrieving a [`ServerConnection`](ServerConnection.cs.md) associated with a given server URL. It abstracts the storage, caching, or creation policy behind server connections, so callers can obtain a connection without depending on a concrete implementation. The method returns a `ServerConnection?` to indicate that no connection exists for the provided URL, requiring callers to handle the null case.

## Remarks

By abstracting the retrieval logic behind `IConnectionStore`, the codebase decouples usage from storage details (in-memory caches, databases, or pools) and enables swapping implementations without touching call sites. It also makes testing easier by allowing mock or in-memory stores. This pattern centralizes connection lifecycle decisions in a single abstraction, so changes to caching, invalidation, or connection creation policies happen in one place rather than across multiple clients.

## Notes

- The return value is nullable; always guard against `null` before using the result.
- The interface is internal; implementations may differ in when and how a connection is created or reused, so don't rely on a specific lifecycle.