# CryptoService

> **File:** `src/Decho/Services/CryptoService.cs`  
> **Kind:** class

```csharp
internal sealed class CryptoService : ICryptoService
```


CryptoService is a thin [`ICryptoService`](ICryptoService.cs.md) implementation that coordinates per-server encryption state and per-channel keys. It uses the injected [`IConnectionStore`](IConnectionStore.cs.md) to resolve a [`ServerConnection`](ServerConnection.cs.md) by `serverUrl` and delegates to `entry.Manager.RoomKeys` to call `MarkChannelEncrypted`, `HasKey`, or `TryGetKey` for the given `channelName`. If the server entry isn't found, the operation is safely skipped or returns a failure, avoiding exceptions and simplifying consumer code.

## Remarks
- It acts as a small facade that hides [`ServerConnection`](ServerConnection.cs.md) and `RoomKeys` from callers, unifying crypto-related operations behind a single [`ICryptoService`](ICryptoService.cs.md) surface.
- It centralizes crypto-related decisions, ensuring consistent behavior and reducing duplication when querying or updating encryption state across multiple servers.

## Notes
- When `serverUrl` is unknown, `MarkChannelEncrypted` performs a no-op, while `HasChannelKey` returns false and `TryGetRoomKey` returns false with `key` set to null; callers should handle these outcomes instead of assuming a key exists.
- There is no server-entry creation within these methods; callers should ensure the server is present in the [`IConnectionStore`](IConnectionStore.cs.md) before attempting encryption-related operations.
