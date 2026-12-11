# Domain models

> Defines the core data structures for servers, channels, users, messages, and staged files. Used across UI and services.

*Figure: How Domain models works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
sequenceDiagram
participant MainWindowViewModel
participant ConnectionService
participant ChannelService
participant ServerModel
participant ChannelModel
participant MessageModel
participant UserModel

MainWindowViewModel->>ConnectionService: RequestConnect serverUrl
activate ConnectionService

ConnectionService->>ServerModel: CreateOrUpdate ServerModel
activate ServerModel
ServerModel-->>ConnectionService: ServerModel instance
deactivate ServerModel

ConnectionService->>ChannelService: EnsureChannels for server
activate ChannelService

ChannelService->>ChannelModel: Create ChannelModel
activate ChannelModel
ChannelModel-->>ChannelService: ChannelModel
deactivate ChannelModel

ChannelService->>ConnectionService: Request channel join
ConnectionService->>MessageModel: Deserialize incoming messages
activate MessageModel
MessageModel->>UserModel: Resolve sender
activate UserModel
UserModel-->>MessageModel: UserModel
deactivate UserModel
MessageModel-->>ConnectionService: MessageModel
deactivate MessageModel

ConnectionService-->>ChannelService: DeliverMessage
ChannelService-->>MainWindowViewModel: ChannelJoinResult / MessageUpdated
deactivate ChannelService
deactivate ConnectionService

MainWindowViewModel->>ChannelService: SendMessage channelId text
activate ChannelService
ChannelService->>MessageModel: Create MessageModel
activate MessageModel
MessageModel->>UserModel: Attach current user
activate UserModel
UserModel-->>MessageModel: UserModel
deactivate UserModel
MessageModel-->>ChannelService: MessageModel
deactivate MessageModel

ChannelService->>ConnectionService: Transmit message
activate ConnectionService
ConnectionService->>ServerModel: Send message
activate ServerModel
ServerModel-->>ConnectionService: Ack
deactivate ServerModel
ConnectionService-->>ChannelService: Sent Ack
ChannelService-->>MainWindowViewModel: MessageSentAck
deactivate ConnectionService
deactivate ChannelService
```

This guide describes the domain model types used across the client UI and services: the lightweight, UI-friendly representations of servers, channels, users, messages, and staged files, and how the connection- and channel-related services and the main view model consume and update those models. The models are intentionally small, value-oriented objects and observable collections so the UI can bind to them, while the services coordinate network, storage, and cryptographic work and surface results back to the UI layer.

## ChannelModel.cs
Represents a chat channel with metadata and messages.
ChannelModel is a sealed, single-object holder for a channel's identity and runtime state: the constructor wires Id and Name (immutable), flags for access and semantics (IsPublic, IsProtected, IsEncrypted, IsSystem — all immutable), an optional Topic (mutable), and an ObservableCollection of [MessageModel](../Code/src/Decho/Models/MessageModel.cs.md) called Messages. Because Messages is an ObservableCollection, the class expects consumers (UI bindings and services) to add/remove message instances on that collection rather than replacing the ChannelModel; the doc explicitly calls out threading and binding concerns. In this codebase ChannelModel hands message collections to higher layers — it depends on [MessageModel](../Code/src/Decho/Models/MessageModel.cs.md) and is consumed by [ServerModel](../Code/src/Decho/Models/ServerModel.cs.md), [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md), [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md), and [MainWindowViewModel](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md).

## MessageModel.cs
Represents a chat message payload.
MessageModel is a sealed, value-like container that gathers everything the UI, transport, and storage layers need for one message: Id, an [UserModel](../Code/src/Decho/Models/UserModel.cs.md) Author, SentAt (DateTimeOffset), Content, ChannelName, and optional ServerUrl, Attachments (List<AttachmentDto>), ReplyTo (ReplyRefDto), and Embeds (List<EmbedDto>). The type is designed so scalar properties are read-only after construction and optional collections default to safe values to avoid null checks; however, the Attachments and Embeds lists are mutable List<T> instances and consumers should copy them if they need immutability. MessageModel also exposes an IsLocal flag to mark client-only messages (system notices or drafts) so callers can avoid persisting or sending them. The model is depended on by higher-level services and UI: it is used by [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md), included in [ChannelModel](../Code/src/Decho/Models/ChannelModel.cs.md).Messages, passed through [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md) flows, and rendered by [MainWindowViewModel](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md).

## ServerModel.cs
Represents a server and its channels.
ServerModel is a sealed container for server identity (Id, Name — immutable) and runtime state: it holds an ObservableCollection of [ChannelModel](../Code/src/Decho/Models/ChannelModel.cs.md) called Channels and optional/mutable runtime properties ServerUrl, IsConnected, IsConnecting, and ConnectedUser. The observable Channels collection lets the UI react when channels are added or removed. In this system ServerModel is the aggregate that the connection layer and UI work against: it depends on [ChannelModel](../Code/src/Decho/Models/ChannelModel.cs.md) and is used by [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) and [MainWindowViewModel](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md) to reflect and drive connection and navigation state.

## StagedFile.cs
Represents a file staged for transfer.
StagedFile is a small, sealed C# record that carries two values: FilePath and FileName. It is immutable, supports value equality and deconstruction, and is intended to represent the identity of a file during staging/validation/dispatch steps without holding or mutating file content. The type performs no validation itself; callers validate file paths and names before use.

## UserModel.cs
Represents a user and presence information.
UserModel is a sealed, lightweight user carrier that contains an immutable Id, a DisplayName, a NicknameColor defaulting to "#ffffff", a presence Status (defaulting to UserStatus.Online), and an optional StatusMessage. The design keeps identity stable (Id immutable) while allowing presentation and presence fields to change at runtime so the UI can update displays; it is consumed by [MessageModel](../Code/src/Decho/Models/MessageModel.cs.md) as the Author and by services and UI components such as [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md), [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md), and [MainWindowViewModel](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md).

## ConnectionService.cs
`ConnectionService` collaborates directly with `ChannelModel` and other members of this topic (5 dependency links).
This file defines two things of interest: the DTO-like [ChannelJoinResult](../Code/src/Decho/Services/ConnectionService.cs.md) and the [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) implementation. ChannelJoinResult is a sealed container that pairs a retrieved History (a List of [MessageModel](../Code/src/Decho/Models/MessageModel.cs.md)) with optional decryption metadata (EncryptionSalt, WrappedRoomKey) and an IsEncrypted marker; its properties are get-only but the History list itself is mutable. ConnectionService is described as the central orchestrator for managing connections to multiple servers: it keeps an in-memory map of active connections and exposes events that surface server- and channel-level state to callers. Within the topic it depends on [MessageModel](../Code/src/Decho/Models/MessageModel.cs.md), [ChannelModel](../Code/src/Decho/Models/ChannelModel.cs.md), [ServerModel](../Code/src/Decho/Models/ServerModel.cs.md), [UserModel](../Code/src/Decho/Models/UserModel.cs.md), and [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md); consumers include [MainWindowViewModel](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md) and [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md). The file positions ConnectionService as the glue that maintains connection state and raises events the UI and channel logic listen to, and it surfaces join results that include both message history and any encryption metadata.

## MainWindowViewModel.cs
`MainWindowViewModel` collaborates directly with `ChannelModel` and other members of this topic (4 dependency links).
MainWindowViewModel is the UI-facing coordinator that wires services to view state: the file exposes a constructor and numerous commands and handlers (for example AddServerCommand, ConnectAndSaveAsync, HandleSendRequested, HandleChannelSelected, HandleLoadMoreRequested, CreateSystemMessage, DeleteMessageAsync, RefreshOnlineUsersAsync, and WireConnectionServiceEvents). It depends on [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) and [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md) and manipulates the model objects [ChannelModel](../Code/src/Decho/Models/ChannelModel.cs.md), [MessageModel](../Code/src/Decho/Models/MessageModel.cs.md), [ServerModel](../Code/src/Decho/Models/ServerModel.cs.md), and [UserModel](../Code/src/Decho/Models/UserModel.cs.md). The ViewModel exposes flows for connecting, adding servers, selecting channels, sending messages, and reacting to connection events; it relies on the services to perform network, join, and crypto operations and then updates the observable collections on ServerModel/ChannelModel so the UI reflects incoming history and presence changes.

How the pieces fit
The models are concise, UI-friendly carriers: [MessageModel](../Code/src/Decho/Models/MessageModel.cs.md) and [UserModel](../Code/src/Decho/Models/UserModel.cs.md) describe message and user data, [ChannelModel](../Code/src/Decho/Models/ChannelModel.cs.md) groups messages and channel metadata, and [ServerModel](../Code/src/Decho/Models/ServerModel.cs.md) aggregates channels; [StagedFile](../Code/src/Decho/Models/StagedFile.cs.md) is a small, immutable file identity used in staging flows. Services orchestrate behavior around these carriers: [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md) coordinates create/join flows (including crypto and room-key handling) and composes [ChannelJoinResult](../Code/src/Decho/Services/ConnectionService.cs.md)-compatible results, while [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) maintains connections, raises events, and exposes join/historical data to the UI layer. [MainWindowViewModel](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md) wires those services to the observable model collections so the UI can react to new messages, connection state, and presence updates.

---
*Covers 8 of 8 source files identified for this topic.*

*Synthesised by AurionDocs on 2026-12-07 23:21:00 UTC*
