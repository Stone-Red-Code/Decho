# Adding a new service

> *Workflow template auto-derived from 8 existing exemplar(s).*

When you need to add a new service to this codebase — a cohesive unit of behavior exposed by an interface and consumed elsewhere — follow the existing service pattern so callers can depend on an interface and swap implementations. The short workflow below points you to the real interface to model, the folder and naming you should follow, and the files that show how services are referenced in the app.

## Reference implementation

Real code from src/Decho/Services/IInviteService.cs that a new instance can be modelled on:

```csharp
public interface IInviteService
{
    Task<InviteDto?> CreateInviteAsync(string serverUrl, int? maxUses, int? expiresInHours);

    Task<List<InviteDto>> GetInvitesAsync(string serverUrl);

    Task RevokeInviteAsync(string serverUrl, string code);
}
```

## Where it lives

Service code is located in the src/Decho/Services folder. Existing files show a paired interface + implementation naming: for example, AttachmentService.cs is paired with IAttachmentService.cs, and AvatarService.cs is paired with IAvatarService.cs; see those files in src/Decho/Services for concrete examples of how an interface and its implementation are named and placed.

## Wiring

Inspect the following files to see how services are referenced or composed at runtime: src/Decho/App.axaml.cs, src/Decho/ViewModels/MainWindowViewModel.cs, src/Decho/Views/MessageItemView.axaml.cs. These wiring sites are the places the codebase already touches multiple services; follow their patterns when connecting your new service (look for how the exemplars are used inside those files).

## Existing examples

- [`AttachmentService`](../../Code/src/Decho/Services/AttachmentService.cs.md)
- [`AvatarService`](../../Code/src/Decho/Services/AvatarService.cs.md)
- [`ChannelService`](../../Code/src/Decho/Services/ChannelService.cs.md)
- [`ConfigPersistenceService`](../../Code/src/Decho/Services/ConfigPersistenceService.cs.md)
- [`ConnectionService`](../../Code/src/Decho/Services/ConnectionService.cs.md)
- [`CryptoService`](../../Code/src/Decho/Services/CryptoService.cs.md)
- [`IAttachmentService`](../../Code/src/Decho/Services/IAttachmentService.cs.md)
- [`IAvatarService`](../../Code/src/Decho/Services/IAvatarService.cs.md)

---
*Synthesised by AurionDocs on 2026-12-07 23:23:59 UTC*
