# IAvatarService

> **File:** `src/Decho/Services/IAvatarService.cs`  
> **Kind:** interface

```csharp
public interface IAvatarService
```


IAvatarService provides a contract for avatar management. It exposes an `AvatarChanged` event that fires whenever a known avatar changes (the event handler may run on the UI thread), a `GetAvatarAsync(string serverUrl, string username)` method that returns a `Task<Bitmap?>` representing the user’s avatar, or `null` if none is available or loading failed, and a `Publish(string serverUrl, string username, string? avatarAscii)` method to persist avatar data received from the server. Implementations can power avatar caching, asynchronous retrieval, and UI updates without callers needing to know where avatars are stored or how they’re fetched.

## Remarks
`IAvatarService` serves as a decoupling boundary between avatar retrieval/storage and the UI or higher-level services. It centralizes avatar concerns so different components can react to avatar changes and fetch avatars without duplicating server or storage logic, enabling testable, swap-in implementations.

## Example
```csharp
IAvatarService avatarService = /* injected or constructed */;
avatarService.AvatarChanged += (serverUrl, username) => {
    Console.WriteLine($"Avatar updated for {username} on {serverUrl}");
};
Bitmap? avatar = await avatarService.GetAvatarAsync("https://server.example", "alice");
if (avatar != null)
{
    // render or cache the bitmap
}
avatarService.Publish("https://server.example", "alice", "BASE64_OR_ASCII_REPRESENTATION");
```

## Notes
- AvatarChanged may be raised on the UI thread; subscribe accordingly and marshal to the appropriate thread if needed.
- GetAvatarAsync may return `null` if no avatar is available or loading failed; callers must handle `null`.
- Publish persists avatar data that was received from the server; ensure `serverUrl` and `username` pair correctly identifies the target avatar.