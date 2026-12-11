# AvatarService

> **File:** `src/Decho/Services/AvatarService.cs`  
> **Kind:** class

*Figure: How AvatarService works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
flowchart TB
Start["Start: GetAvatarAsync(serverUrl, username)"]
Start --> LockEntry["lock _entries and GetOrCreateEntry(serverUrl, username)"]
LockEntry --> PendingCheck["entry.Pending != null?"]
PendingCheck -->|"yes"| ReturnPending["return entry.Pending"]
PendingCheck -->|"no"| ExpiredCheck["DateTimeOffset.UtcNow < entry.ExpiresAt?"]
ExpiredCheck -->|"yes"| ReturnCached["return entry.Bitmap"]
ExpiredCheck -->|"no"| StartFetch["entry.Pending = Task.Run(FetchAsync) and return entry.Pending"]

StartFetch --> FetchWait["FetchAsync: await _requestLimiter.WaitAsync()"]
FetchWait --> GetConnection["IConnectionStore.Get(serverUrl) -> ServerConnection?"]
GetConnection -->|"null"| ThrowError["throw InvalidOperationException 'Not connected'"]
GetConnection -->|"not null"| GetProfile["await ServerConnection.ApiClient.GetUserProfileAsync(username)"]
GetProfile --> PublishCall["call Publish(serverUrl, username, profile?.AvatarAscii)"]
PublishCall --> ReleaseLimiter["release _requestLimiter and complete FetchAsync"]

ThrowError --> ExceptionHandler["catch: set entry.ExpiresAt = Now + FailureRetryDelay and keep existing picture"]
ExceptionHandler --> ReleaseLimiter

PublishCall --> Publish_Lock1["Publish: lock _entries; set entry.ExpiresAt = Now + CacheLifetime; if entry.Ascii == avatarAscii?"]
Publish_Lock1 -->|"yes"| Publish_Return["return (no change)"]
Publish_Lock1 -->|"no"| CreateBitmap["CreateBitmap(avatarAscii) using AvatarAsciiDecoder -> DecodedAvatar -> Bitmap"]
CreateBitmap --> Publish_Lock2["lock _entries: set entry.Ascii and entry.Bitmap"]
Publish_Lock2 --> Notify["AvatarChanged?.Invoke(serverUrl, username)"]
Publish_Return --> ReleaseLimiter
```

```csharp
internal sealed class AvatarService : IAvatarService
```


AvatarService provides cached, asynchronous retrieval of avatars for a given `serverUrl` and `username`. It returns a cached `Bitmap` when fresh, otherwise it fetches the avatar by querying the server's `ApiClient` and decodes the resulting `AvatarAscii` into a bitmap, updating the cache and firing `AvatarChanged` when a new avatar is published.

## Remarks
- This abstraction centralizes avatar retrieval, decoding, and cache management behind the [`IAvatarService`](IAvatarService.cs.md) interface so UI components can display avatars without dealing with token refresh, per-call synchronization, or ASCII decoding. It serializes avatar fetches with a dedicated semaphore to avoid race conditions around token refreshes performed by the `ApiClient`.
- Avatars are cached for a configurable lifetime (`CacheLifetime`) to reduce network usage and improve responsiveness. When a publish occurs via `Publish`, the in-memory entry is refreshed with the new ASCII data and bitmap, and `AvatarChanged` is raised to notify listeners.
- The cache is keyed per server and user in a case-insensitive manner to ensure consistent retrieval across varying input formats.

## Notes
- The in-memory cache is guarded with locks to provide thread-safety; concurrent reads and writes to `_entries` are serialized to avoid data races.
- If decoding the ASCII avatar fails, or if there is no avatar data yet, `CreateBitmap` returns `null`, and the corresponding `Bitmap` in the cache may become or remain `null` until a valid avatar is published.
- On fetch failure (e.g., server not connected or API error), the existing bitmap is preserved and a retry is scheduled after `FailureRetryDelay`, preventing a hard loss of the current avatar.
