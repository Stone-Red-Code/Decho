# ICryptoService

> **File:** `src/Decho/Services/ICryptoService.cs`  
> **Kind:** interface

```csharp
public interface ICryptoService
```


ICryptoService defines a contract for managing per-channel cryptographic state in a server/channel context. Callers rely on this interface to mark a channel as encrypted, check for the presence of a key, and attempt to retrieve the room key, without depending on a concrete cryptography implementation.

## Remarks

By abstracting encryption state behind `ICryptoService`, higher-level messaging or transport components can remain agnostic to the details of key storage or key retrieval. Implementations may vary from in-memory mocks to persistent or remote key stores, and can be swapped through dependency injection. This design supports testability, isolation, and flexible substitution while keeping channel-specific crypto behavior encapsulated behind the `serverUrl` and `channelName` keys.

## Notes

- The `out` parameter `key` is nullable. If `TryGetRoomKey` returns false, do not use `key`; if it returns true, the value is expected to be a valid room key.
- Keys are scoped per-channel per-server; always use the combination of `serverUrl` and `channelName` when calling these methods to access the correct crypto state.