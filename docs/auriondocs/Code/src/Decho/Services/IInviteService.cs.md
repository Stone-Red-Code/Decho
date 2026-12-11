# IInviteService

> **File:** `src/Decho/Services/IInviteService.cs`  
> **Kind:** interface

```csharp
public interface IInviteService
```


IInviteService defines a contract for asynchronously managing server invites. It exposes three operations: `CreateInviteAsync` to generate a new invite with optional constraints, `GetInvitesAsync` to fetch all invites for a given `serverUrl`, and `RevokeInviteAsync` to invalidate an invite by its `code`. Callers depend on this interface rather than on transport details, enabling easier testing and the ability to swap implementations (for example, an HTTP-based service versus an in-memory stub). The `InviteDto` type represents the data transferred for an invite and is returned by the creation and retrieval methods; the creation method returns a nullable `InviteDto` to signal success or failure.

## Remarks
The interface serves as a boundary around invite lifecycle logic, encapsulating remote interactions behind a simple, test-friendly API. It decouples domain code from transport concerns and authentication strategies, allowing alternate implementations (e.g., mocked services for tests or alternative backends) without changing callers. This abstraction also centralizes the invite semantics (when an invite is created, what constraints apply, and how it is revoked) in one place, improving consistency across the codebase.

## Example
```csharp
// Common usage pattern
IInviteService inviteService = /* obtain from DI or factory */;
string serverUrl = "https://example.com/api";

var currentInvites = await inviteService.GetInvitesAsync(serverUrl);
var newInvite = await inviteService.CreateInviteAsync(serverUrl, maxUses: 5, expiresInHours: 24);

await inviteService.RevokeInviteAsync(serverUrl, "sample-code");
```

## Notes
- The `serverUrl` parameter identifies the remote backend; ensure it points to a trusted and reachable service.
- The `CreateInviteAsync` method returns `InviteDto?`; handle a possible `null` result to account for failures or backend refusals.
- All methods are asynchronous; callers should await them and avoid blocking calls.
