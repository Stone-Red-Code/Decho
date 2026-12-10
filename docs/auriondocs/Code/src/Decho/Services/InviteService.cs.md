# InviteService

> **File:** `src/Decho/Services/InviteService.cs`  
> **Kind:** class

```csharp
internal sealed class InviteService : IInviteService
```


InviteService is an internal sealed implementation of [`IInviteService`](IInviteService.cs.md) that coordinates invite-related operations for a specific server by delegating to the per-server `ApiClient` retrieved from `_store`. It locates the server by `serverUrl` and forwards `CreateInviteAsync`, `GetInvitesAsync`, and `RevokeInviteAsync` calls to the underlying API client, returning domain data or performing no-ops when the server entry is missing.

## Remarks
InviteService acts as a thin adapter between higher-level code and the underlying per-server API client. It centralizes server resolution via `_store` and encapsulates null-checks and short-circuit behavior, so callers don't need to manage server presence. This design makes the class easy to test by substituting a mock implementation of [`IInviteService`](IInviteService.cs.md).

## Example
```csharp
// Assuming you have an existing IConnectionStore store in scope
var inviteService = new InviteService(store);
InviteDto? invite = await inviteService.CreateInviteAsync("https://server.example", maxUses: 5, expiresInHours: 24);
List<InviteDto> invites = await inviteService.GetInvitesAsync("https://server.example");
await inviteService.RevokeInviteAsync("https://server.example", "INVITE_CODE_123");
```

## Notes
- If the server entry does not exist for the provided `serverUrl`, `CreateInviteAsync` may return `null`, and `GetInvitesAsync` returns an empty list. `RevokeInviteAsync` is a no-op in this case.
- This class is `internal` and `sealed`, so external assemblies cannot derive from it or instantiate it directly. External callers should depend on [`IInviteService`](IInviteService.cs.md) rather than the concrete type.
- All API interactions occur through the per-server `ApiClient` on [`ServerConnection`](ServerConnection.cs.md); changes to the server API should be localized to that client.