# OsNotificationService

> **File:** `src/Decho/Services/OsNotificationService.cs`  
> **Kind:** class

```csharp
public sealed class OsNotificationService
```


OsNotificationService is a small, focused wrapper around the OS notification APIs. It ensures notifications are only shown after initialization and centralizes error handling by logging warnings instead of throwing, so the rest of the application remains resilient to platform limitations or failures. Use it when you want a simple, platform-aware way to present notifications without scattering GUI-specific code across the codebase.

## Remarks
This abstraction hides OS-specific notification details behind a minimal API, reducing boilerplate and risk of platform quirks leaking into the business logic. It also consolidates failure scenarios (unsupported platforms and runtime errors) into a single, predictable logging path. The `Initialize` method guards against repeated setup, and `Show` becomes a no-op until initialization succeeds, which helps callers avoid null-like checks scattered through the codebase.

## Example
```csharp
var notifier = new OsNotificationService();
notifier.Initialize();
notifier.Show("Backup complete", "The backup finished successfully.");
```

## Notes
- Not thread-safe: `_initialized` is mutated without synchronization; concurrent calls to `Initialize` could race to set the flag or configure the GUI state.
- `Show` is a no-op if `Initialize` has not succeeded; platform not supported scenarios are caught as `PlatformNotSupportedException` and logged, which means callers should not rely on exceptions propagating to indicate failure.
