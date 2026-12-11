# UserService

> **File:** `src/Decho/Services/UserService.cs`  
> **Kind:** class

*Figure: How UserService works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
flowchart TB
Start --> UserService["UserService: public method invoked"]
UserService --> StoreGet["IConnectionStore.Get(serverUrl)"]
StoreGet --> CheckEntry{"entry is null?"}
CheckEntry -- Yes --> End["Return (void / null / empty list)"]
CheckEntry -- No --> ServerConn["ServerConnection (ApiClient / Manager / User)"]
ServerConn --> DoOp{"Operation type"}
DoOp -- "Status / Online" --> ManagerOps["Call Manager methods\n(UpdateStatusAsync / GetOnlineUsersAsync)\nUpdate user state or return list"]
DoOp -- "Profile / Kick / Upload / GetProfile" --> ApiOps["Call ApiClient methods\n(UpdateProfileAsync / GetUserProfileAsync / UploadAvatarAsync)\nApply updates if non-null"]
DoOp -- "SetAvatar from file/uri" --> Prep["If target is http/https download bytes via static HttpClient\nelse read file\nPrepareForUpload via AvatarImageProcessor"]
Prep --> ApiOps
ApiOps --> PublishAvatar
PublishAvatar["If avatar/profile present call IAvatarService.Publish(serverUrl, user, avatarAscii)"] --> End
ManagerOps --> End
```

```csharp
internal sealed class UserService : IUserService
```


UserService is a central orchestrator for per-server user operations. It coordinates status updates, profile changes, avatar management, and general user queries by obtaining a [`ServerConnection`](ServerConnection.cs.md) from `_store`, delegating work to the connection's `Manager` or `ApiClient`, and publishing avatar state through `_avatarService`.

## Remarks
By encapsulating common user workflows behind a single service, it hides the details of connection lookup, server API calls, and avatar publication from callers. It centralizes sequences like updating a status, mutating local `User` state, and publishing avatar ASCII, so all servers behave consistently. The design relies on a shared, long-lived `HttpClient` for avatar fetches (`AvatarDownloadClient`) and on [`AvatarImageProcessor`](AvatarImageProcessor.cs.md) to normalize images before upload, promoting reuse and predictable behavior across servers.

## Notes
- Silent no-op when a server connection cannot be found: methods return early if `_store.Get(serverUrl)` yields `null`, which can be surprising if callers expect failures for unknown servers.
- Potential exceptions from IO or network calls: calls such as file reads, HTTP fetches, and API client operations propagate exceptions to callers since there is no internal try/catch wrapping these operations.
- Avatar handling path diversity: `SetAvatarAsync(string serverUrl, string target)` supports both remote HTTP(S) targets and local file paths; ensure the path or URL is valid to avoid runtime errors, as no additional validation is performed inside these methods.
