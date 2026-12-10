# Configuration persistence

> Abstracts and implements persistence of configuration and persistence data. Enables saving and loading settings.

*Figure: How Configuration persistence works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
sequenceDiagram
participant ConnectionService
participant IConfigPersistenceService
participant ConfigPersistenceService

ConnectionService->>IConfigPersistenceService: SaveSettings(settings)
activate IConfigPersistenceService
IConfigPersistenceService->>ConfigPersistenceService: Persist(settings)
activate ConfigPersistenceService
ConfigPersistenceService-->>IConfigPersistenceService: PersistResult(success)
deactivate ConfigPersistenceService
IConfigPersistenceService-->>ConnectionService: SaveResult(success)
deactivate IConfigPersistenceService

ConnectionService->>IConfigPersistenceService: LoadSettings()
activate IConfigPersistenceService
IConfigPersistenceService->>ConfigPersistenceService: Load()
activate ConfigPersistenceService
ConfigPersistenceService-->>IConfigPersistenceService: SettingsData
deactivate ConfigPersistenceService
IConfigPersistenceService-->>ConnectionService: SettingsData
deactivate IConfigPersistenceService
```

This topic explains how per-server configuration and persistence data are expressed, stored, and consumed. It describes the [IConfigPersistenceService](../Code/src/Decho/Services/IConfigPersistenceService.cs.md) abstraction, the concrete [ConfigPersistenceService](../Code/src/Decho/Services/ConfigPersistenceService.cs.md) implementation that uses the client-side ConfigManager, and how [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) interacts with that persistence boundary. It also highlights the [ChannelJoinResult](../Code/src/Decho/Services/ConnectionService.cs.md) DTO used by channel join flows to carry message history and optional encryption metadata.

## ConfigPersistenceService.cs
Persists and loads app configuration and persistence data.

The [ConfigPersistenceService](../Code/src/Decho/Services/ConfigPersistenceService.cs.md) class is the concrete implementation of the [IConfigPersistenceService](../Code/src/Decho/Services/IConfigPersistenceService.cs.md) abstraction. It centralizes load-modify-save semantics via a ModifyConfig helper that calls the underlying ConfigManager.Load and ConfigManager.Save so callers can persist per-server state (for example, storing a refresh token or marking a saved server). When adding a new server it derives a display name from the server URL host, sets RememberMe = true, and stamps LastConnected when saving tokens. It also exposes per-server UX state management for LeftChannels: AddLeftChannel performs a case-insensitive existence check before adding, while RemoveFromLeftChannels performs a direct removal, and callers should be aware these differing checks can lead to casing-related inconsistencies. The file depends on the [IConfigPersistenceService](../Code/src/Decho/Services/IConfigPersistenceService.cs.md) contract and is intended to be called by [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) to perform durable updates rather than mutating in-memory ClientConfig directly.

## IConfigPersistenceService.cs
Abstracts config persistence operations.

The [IConfigPersistenceService](../Code/src/Decho/Services/IConfigPersistenceService.cs.md) interface defines the client-side persistence surface for per-server configuration. Its methods include storing a refresh token for a given server and user, recording that a user has left a channel on a server, and removing a server or channel state from the persisted config (SaveRefreshToken, AddLeftChannel, RemoveServerFromConfig, RemoveFromLeftChannels). The interface purposefully hides storage details so business logic can interact with tokens and left-channel state without knowing how data is stored. Consumers should note these methods are synchronous and do not define an explicit error contract; implementations (such as [ConfigPersistenceService](../Code/src/Decho/Services/ConfigPersistenceService.cs.md)) may throw from underlying IO operations and callers need to handle that.

## ConnectionService.cs
`ConnectionService` collaborates directly with `ConfigPersistenceService` and other members of this topic (2 dependency links).

This file declares two things you need to know: the [ChannelJoinResult](../Code/src/Decho/Services/ConnectionService.cs.md) DTO and the [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) class. ChannelJoinResult is an immutable container type that packages the retrieved History (a List<MessageModel>) together with optional encryption metadata (IsEncrypted, EncryptionSalt, WrappedRoomKey) so a join flow keeps message content and decryption information adjacent. ConnectionService itself is described as the central orchestrator that manages connections to multiple servers, keeping an in-memory map of active connections and exposing events to surface server- and channel-level state; within that runtime orchestration it depends on the persistence abstraction for durable operations. In practice, ConnectionService uses the [IConfigPersistenceService](../Code/src/Decho/Services/IConfigPersistenceService.cs.md) API (and therefore the [ConfigPersistenceService](../Code/src/Decho/Services/ConfigPersistenceService.cs.md) implementation) to save refresh tokens, remove servers, and update left-channel UX state rather than persisting its own in-memory structures directly.

How the pieces fit

At runtime, ConnectionService orchestrates live connections and join flows and produces or consumes ChannelJoinResult instances when a channel is joined. Durable, per-server settings and UX state are delegated to the [IConfigPersistenceService](../Code/src/Decho/Services/IConfigPersistenceService.cs.md) abstraction; the shipped implementation is [ConfigPersistenceService](../Code/src/Decho/Services/ConfigPersistenceService.cs.md), which coordinates reading and writing the client store via ConfigManager. This keeps in-memory connection state and persisted configuration separated: ConnectionService drives behavior, ConfigPersistenceService implements the persistence boundary, and ChannelJoinResult carries join outcome data back to callers.

---
*Covers 3 of 3 source files identified for this topic.*

*Synthesised by AurionDocs on 2026-12-07 23:19:19 UTC*
