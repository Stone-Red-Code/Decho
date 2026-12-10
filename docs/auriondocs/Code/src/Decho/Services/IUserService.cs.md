# IUserService

> **File:** `src/Decho/Services/IUserService.cs`  
> **Kind:** interface

*Figure: How IUserService works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
flowchart TB
Start["Start"] --> Choice["Select operation on IUserService"]
Choice --> UpdateStatus["Call IUserService.UpdateStatusAsync(serverUrl, status, statusMessage)"]
Choice --> UpdateProfile["Call IUserService.UpdateProfileAsync(serverUrl, displayName?, bio?, nickColor?)"]
Choice --> SetAvatar["Set avatar"]
SetAvatar --> File["Call IUserService.SetAvatarAsync(serverUrl, target) (local file path or HTTP(S) URL)"]
SetAvatar --> Prepared["Use AvatarImageProcessor to prepare image then call IUserService.SetAvatarAsync(serverUrl, preparedImage)"]
Choice --> FetchProfile["Call IUserService.GetUserProfileAsync(serverUrl, username)"]
Choice --> GetOnline["Call IUserService.GetOnlineUsersAsync(serverUrl, channelName)"]
Choice --> Admin["Admin actions via IUserService: KickUserAsync / BanUserAsync / UnbanUserAsync / MuteUserAsync / UnmuteUserAsync / AssignRoleAsync"]
Admin --> Choice
Choice --> Account["Account actions: DeleteMyAccountAsync / ExportMyDataAsync / GetCurrentUsername / GetRefreshToken"]
Account --> End["End"]
```

```csharp
public interface IUserService
```


````markdown
I`IUserService` provides a client-facing contract for performing user-related operations against a server backend. It defines asynchronous methods such as `UpdateStatusAsync`, `UpdateProfileAsync`, and avatar management through two overloads of `SetAvatarAsync` (one that uploads from a local path or HTTP(S) URL, and another that uploads a pre-processed image produced by [`AvatarImageProcessor`](AvatarImageProcessor.cs.md)). It also supports retrieving user information and presence via `GetUserProfileAsync` and `GetOnlineUsersAsync`, and administers users with `KickUserAsync`, `BanUserAsync`, `UnbanUserAsync`, `MuteUserAsync`, `UnmuteUserAsync`, and `AssignRoleAsync`. Self-service operations include `DeleteMyAccountAsync` and `ExportMyDataAsync`, along with credential lookups via `GetCurrentUsername` and `GetRefreshToken`. Each operation accepts a `serverUrl` to target a specific server and returns `Task` or `Task<T>`, allowing transport-agnostic implementations (HTTP, gRPC, etc.) while keeping callers insulated from lower-level HTTP details.
````

## Remarks

`IUserService` acts as the client-facing façade for the server's user-management API, decoupling higher-level application logic from transport specifics and endpoint wiring. It coordinates with data transfer types present in the codebase, such as `UserProfileDto` and `UserPresenceDto`, to shape payloads and responses; it also interacts with `ServerRole` and `UserStatus` to express roles and user state. By providing a test-friendly interface, it enables mocking and isolation of user-management concerns in unit tests, and supports swapping transport implementations without affecting consumer code.

## Notes
- `GetUserProfileAsync` returns `UserProfileDto?`; callers should handle possible nulls.
- `GetCurrentUsername` returns `string?`; it may be null if there is no authenticated user.
- The two overloads of `SetAvatarAsync` have different requirements: one consumes a `string target` path/URL; the other consumes a `byte[] preparedImage` and relies on the [`AvatarImageProcessor`](AvatarImageProcessor.cs.md).
- Operations such as `KickUserAsync`, `BanUserAsync`, `MuteUserAsync` require appropriate server-side permissions and may fail if the caller lacks privileges.
