# Architecture — Stone-Red-Code/Decho

> *Auto-synthesized from 138 documented symbols across 62 files on `main`.*

## Topic Guides

Deep-dives into cross-cutting concerns synthesized from the per-symbol corpus.

- [Avatar handling](avatar-management.md) — Oversees user avatars, including retrieval, decoding, and rendering preparation. The modules coordinate data flow from service to UI.
- [Attachment handling](attachment-handling.md) — Manages attachments associated with messages, including clipboard-based input. The system wires storage, access, and clipboard ingestion of attachments.
- [Cryptography](cryptography.md) — Provides cryptographic services used for securing data and operations. Includes interfaces and concrete implementations.
- [Configuration persistence](configuration-persistence.md) — Abstracts and implements persistence of configuration and persistence data. Enables saving and loading settings.
- [Connection management](connection-management.md) — Coordinates low-level connection state and lifecycles for servers and channels. Includes services, stores, and server connections.
- [Domain models](domain-models.md) — Defines the core data structures for servers, channels, users, messages, and staged files. Used across UI and services.
- [MVVM architecture](mvvm-architecture.md) — Unifies the view models and base infrastructure to support reactive UI and data binding across the app.
- [Read-position persistence](read-position-persistence.md) — Keeps track of the last read positions per channel to enable resuming conversations.

## Architecture Diagram

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
flowchart TB
    n0["src/Decho/Services · App (10 files)"]
    n1["src/Decho/Services · ConnectionService (9 files)"]
    n2["src/Decho/ViewModels · ChannelViewModel (10 files)"]
    n3["src/Decho/Views (10 files)"]
    n4["src/Decho/Services · UserService (6 files)"]
    n5["src/Decho/ViewModels · MessageComposerViewModel (6 files)"]
    n6["src/Decho/Services · ChannelService (5 files)"]
    n7["src/Decho/Models (3 files)"]
    n8["src/Decho/Services · AvatarService (2 files)"]
    n0 -->|4| n1
    n0 -->|3| n3
    n0 -->|2| n4
    n0 -->|2| n6
    n0 -->|1| n7
    n0 -->|1| n8
    n1 -->|2| n0
    n1 -->|5| n6
    n1 -->|4| n7
    n2 -->|2| n3
    n2 -->|4| n6
    n2 -->|2| n7
    n3 -->|2| n0
    n3 -->|3| n1
    n3 -->|7| n2
    n3 -->|3| n4
    n3 -->|5| n6
    n3 -->|3| n7
    n4 -->|2| n1
    n5 -->|3| n2
    n6 -->|3| n1
    n7 -->|2| n6
    n8 -->|1| n0
    n8 -->|2| n1
```

## System Overview
This repository implements a client application that presents UI Views and ViewModels (MVVM-style) which coordinate with a set of services to manage channels, users, invites, attachments, avatars, cryptography, and connection lifecycle. The runtime collaboration pattern is ViewModels driving UI behavior while relying on a service layer (connection, channel, user, etc.) to provide state and operations; state is held in those service components and persisted via the configuration persistence service. Connection and channel-related activity is centralized in the ConnectionService and ChannelService, while user and profile data are managed by UserService and AvatarService. Auxiliary responsibilities such as attachments, invites, OS notifications, and crypto are encapsulated in dedicated services.

## Key Components
**Controllers** — UI controller(s) that coordinate autocomplete behavior for the UI. Implemented by [`AutocompleteController`](../Code/src/Decho/ViewModels/AutocompleteController.cs.md).

**Providers** — Autocomplete data providers supplying items and insertion behavior used by controllers. Implemented by [`AutocompleteProvider`](../Code/src/Decho/ViewModels/AutocompleteProvider.cs.md).

**Views / View helpers** — View-related helpers and extensions used by the UI layer. Implemented by [`ViewExtensions`](../Code/src/Decho/Views/ViewExtensions.cs.md).

**Services** — Core application services that encapsulate business logic, state, connectivity, persistence, and integrations. Implementations and service interfaces include [`AttachmentService`](../Code/src/Decho/Services/AttachmentService.cs.md), [`IAttachmentService`](../Code/src/Decho/Services/IAttachmentService.cs.md), [`AvatarService`](../Code/src/Decho/Services/AvatarService.cs.md), [`IAvatarService`](../Code/src/Decho/Services/IAvatarService.cs.md), [`ChannelService`](../Code/src/Decho/Services/ChannelService.cs.md), [`IChannelService`](../Code/src/Decho/Services/IChannelService.cs.md), [`ConfigPersistenceService`](../Code/src/Decho/Services/ConfigPersistenceService.cs.md), [`IConfigPersistenceService`](../Code/src/Decho/Services/IConfigPersistenceService.cs.md), [`ConnectionService`](../Code/src/Decho/Services/ConnectionService.cs.md), [`IConnectionService`](../Code/src/Decho/Services/IConnectionService.cs.md), [`CryptoService`](../Code/src/Decho/Services/CryptoService.cs.md), [`ICryptoService`](../Code/src/Decho/Services/ICryptoService.cs.md), [`InviteService`](../Code/src/Decho/Services/InviteService.cs.md), [`IInviteService`](../Code/src/Decho/Services/IInviteService.cs.md), [`OsNotificationService`](../Code/src/Decho/Services/OsNotificationService.cs.md), and [`UserService`](../Code/src/Decho/Services/UserService.cs.md), [`IUserService`](../Code/src/Decho/Services/IUserService.cs.md).

## Component Map

*Subsystems below are structural clusters detected from the dependency graph — groups of symbols more densely wired to each other than to the rest of the codebase.*

- **src/Decho/Services · App** — 10 documented files
- **src/Decho/ViewModels · ChannelViewModel** — 10 documented files
- **src/Decho/Views** — 10 documented files
- **src/Decho/Services · ConnectionService** — 9 documented files
- **src/Decho/Services · UserService** — 6 documented files
- **src/Decho/ViewModels · MessageComposerViewModel** — 6 documented files
- **src/Decho/Services · ChannelService** — 5 documented files
- **src/Decho/Models** — 3 documented files
- **src/Decho/Services · AvatarService** — 2 documented files
- **src/Decho/Converters** — 1 documented file

### Components by Role

**Controllers**
- `AutocompleteController` — `src/Decho/ViewModels/AutocompleteController.cs`

**Extensions**
- `ViewExtensions` — `src/Decho/Views/ViewExtensions.cs`

**Providers**
- `AutocompleteProvider` — `src/Decho/ViewModels/AutocompleteProvider.cs`

**Services**
- `AttachmentService` — `src/Decho/Services/AttachmentService.cs`
- `AvatarService` — `src/Decho/Services/AvatarService.cs`
- `ChannelService` — `src/Decho/Services/ChannelService.cs`
- `ConfigPersistenceService` — `src/Decho/Services/ConfigPersistenceService.cs`
- `ConnectionService` — `src/Decho/Services/ConnectionService.cs`
- `CryptoService` — `src/Decho/Services/CryptoService.cs`
- `IAttachmentService` — `src/Decho/Services/IAttachmentService.cs`
- `IAvatarService` — `src/Decho/Services/IAvatarService.cs`
- `IChannelService` — `src/Decho/Services/IChannelService.cs`
- `IConfigPersistenceService` — `src/Decho/Services/IConfigPersistenceService.cs`
- `IConnectionService` — `src/Decho/Services/IConnectionService.cs`
- `ICryptoService` — `src/Decho/Services/ICryptoService.cs`
- `IInviteService` — `src/Decho/Services/IInviteService.cs`
- `IUserService` — `src/Decho/Services/IUserService.cs`
- `InviteService` — `src/Decho/Services/InviteService.cs`
- `OsNotificationService` — `src/Decho/Services/OsNotificationService.cs`
- `UserService` — `src/Decho/Services/UserService.cs`

---
*Generated by AurionDocs on 2026-12-07 23:24:20 UTC*
