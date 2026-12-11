# IConfigPersistenceService

> **File:** `src/Decho/Services/IConfigPersistenceService.cs`  
> **Kind:** interface

```csharp
public interface IConfigPersistenceService
```


IConfigPersistenceService is a persistence abstraction for per-server configuration used by the client. It exposes methods to store a refresh token for a specific server and user, and to manage the collection of servers and channels the user has left. Use `SaveRefreshToken` when you obtain a refresh token for a user on a given `serverUrl`; use `AddLeftChannel` to record a channel the user has left on a server; and use `RemoveServerFromConfig` or `RemoveFromLeftChannels` when cleaning up a server or its state.

## Remarks
By isolating persistence behind this interface, the design keeps concerns separate: business logic can operate on tokens and server-left-channel state without knowing how or where that data is stored. Implementations may persist to disk, a database, or in-memory stores, enabling easy testing and future storage changes. The `LeftChannels` APIs indicate the client tracks per-server UX choices in a centralized way, so other components can rely on a single source of truth about which channels to suppress or ignore for a given server.

## Notes
- The methods are synchronous (return void) and do not specify an error contract; callers should be prepared for exceptions from the underlying storage during calls.
- There are no asynchronous signatures in this interface; if the storage layer is IO-bound, consider how the implementation handles long-running operations or provide asynchronous variants in a separate abstraction.