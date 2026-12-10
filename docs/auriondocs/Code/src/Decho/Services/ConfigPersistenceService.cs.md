# ConfigPersistenceService

> **File:** `src/Decho/Services/ConfigPersistenceService.cs`  
> **Kind:** class

```csharp
internal sealed class ConfigPersistenceService : IConfigPersistenceService
```


ConfigPersistenceService is a concrete implementation of [`IConfigPersistenceService`](IConfigPersistenceService.cs.md) that persists per-server configuration in the client store via `ConfigManager`. Use it when you need to save a refresh token for a server, remove a saved server, or manage per-server left channels, rather than mutating the in-memory `ClientConfig` directly.

## Remarks
ConfigPersistenceService acts as the persistence boundary between in-memory saved server state and the persisted configuration, coordinating how server-specific data is stored and updated. The `ModifyConfig` helper centralizes load-modify-save behavior to reduce duplication and ensure updates are consistently persisted through `ConfigManager.Save`.

It derives the display name for a new server from the URL host using `Name = new Uri(serverUrl).Host`, marks new servers with `RememberMe = true`, and stamps `LastConnected` when tokens are saved. Per-server left-channel UX state is managed via `LeftChannels`, with additions guarded by a case-insensitive check and removals persisting only when a match is found.

## Notes
- Potential race conditions may arise if multiple callers modify the config concurrently since there is no explicit synchronization around `ConfigManager.Load`/`Save`.
- There is an inconsistency in channel name handling: `AddLeftChannel` uses a case-insensitive check, while `RemoveFromLeftChannels` performs a direct removal which is likely case-sensitive. This can lead to unexpected persistence states if channel name casing differs between operations.
