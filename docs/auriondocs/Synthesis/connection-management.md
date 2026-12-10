# Connection management

> Coordinates low-level connection state and lifecycles for servers and channels. Includes services, stores, and server connections.

*Figure: How Connection management works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
sequenceDiagram
participant App as App.axaml.cs
participant IConnectionService_cs as IConnectionService.cs
participant ConnectionService_cs as ConnectionService.cs
participant ConnectionStore_cs as ConnectionStore.cs
participant IConnectionStore_cs as IConnectionStore.cs
participant ServerConnection_cs as ServerConnection.cs
participant ChannelService_cs as ChannelService.cs
participant MessageModel_cs as MessageModel.cs

App->>IConnectionService_cs: Get IConnectionService
IConnectionService_cs->>ConnectionService_cs: Create and initialize ConnectionService
ConnectionService_cs->>ConnectionStore_cs: Ensure ServerConnection exists
ConnectionStore_cs->>IConnectionStore_cs: Lookup or create ServerConnection
IConnectionStore_cs->>ServerConnection_cs: Instantiate ServerConnection
ServerConnection_cs->>MessageModel_cs: Initialize MessageModel
ServerConnection_cs-->>IConnectionStore_cs: return ServerConnection
IConnectionStore_cs-->>ConnectionStore_cs: return ServerConnection
ConnectionStore_cs-->>ConnectionService_cs: ServerConnection ready
ConnectionService_cs->>ChannelService_cs: Register/Expose connection
App->>ChannelService_cs: Request join channel
ChannelService_cs->>ConnectionService_cs: Request channel join
ConnectionService_cs->>ServerConnection_cs: Open channel and send join
ServerConnection_cs->>MessageModel_cs: Send/receive messages
ServerConnection_cs-->>ConnectionService_cs: Channel joined and message stream
ConnectionService_cs-->>ChannelService_cs: Join result
ChannelService_cs-->>App: Join success
```

This guide explains how the connection-management pieces coordinate server and channel lifecycles: who owns connection objects, where per-server state is kept, and how channel joins (including encrypted rooms) produce message history for the UI. Read it to understand the runtime responsibilities of the [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md), the per-server container that groups collaborators, the in-memory store that reuses connections, and how channel operations produce [MessageModel](../Code/src/Decho/Models/MessageModel.cs.md) instances and optional encryption metadata.

## ConnectionService.cs
Manages the high-level lifecycle of connections.

The [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) is the application's central orchestrator for live server connections: it keeps an in-memory map of active connections and exposes events and operations that surface server-, channel-, message-, and user-level activity to consumers. The same source file also declares [ChannelJoinResult](../Code/src/Decho/Services/ConnectionService.cs.md), the DTO returned from join operations that bundles a retrieved history (a List of [MessageModel](../Code/src/Decho/Models/MessageModel.cs.md)) together with optional encryption metadata (EncryptionSalt and WrappedRoomKey). Within the topic, ConnectionService depends on the [ConnectionStore](../Code/src/Decho/Services/ConnectionStore.cs.md) and on per-server containers like [ServerConnection](../Code/src/Decho/Services/ServerConnection.cs.md), and it delegates channel-specific work to [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md); it is consumed by the UI bootstrap in [App](../Code/src/Decho/App.axaml.cs.md) and by channel-level callers that need a centralized view of connections.

## ServerConnection.cs
Represents a concrete connection to a server.

The [ServerConnection](../Code/src/Decho/Services/ServerConnection.cs.md) type is an internal, immutable-like container that binds together the collaborators for one server-user session: an ApiClient, the server and user models, and the ConnectionManager. Callers receive a single ServerConnection instance so they don't have to thread separate dependencies through every call site; its read-only properties provide the consistent context needed to execute API calls and manage per-server lifecycles. Within this topic, ServerConnection instances are stored and retrieved by the [ConnectionStore](../Code/src/Decho/Services/ConnectionStore.cs.md) and are consumed by both [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md) when performing channel operations and by [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) when orchestrating higher-level connection state.

## ConnectionStore.cs
Stores connection state for reuse.

The [ConnectionStore](../Code/src/Decho/Services/ConnectionStore.cs.md) is a thin in-memory repository that implements the internal [IConnectionStore](../Code/src/Decho/Services/IConnectionStore.cs.md) contract by delegating to a Dictionary<string, ServerConnection>. Its primary surface is a Get(serverUrl) method that returns the associated [ServerConnection](../Code/src/Decho/Services/ServerConnection.cs.md) or null if none exists, providing a single place to centralize retrieval logic. Callers within the topic — notably [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) and [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md) — rely on ConnectionStore to obtain the per-server context required to make API calls or to manage a connection's lifecycle.

## IConnectionService.cs
Public interface for connection-related behavior.

The [IConnectionService](../Code/src/Decho/Services/IConnectionService.cs.md) interface defines the observable and operational surface for connection management. It extends IDisposable and exposes a broad set of events (for example, server-, channel-, message-, and error-related notifications) so UI and higher-level services can react to state changes without coupling to a concrete transport. The interface also surfaces convenience operations that implementations may provide (token refresh, attachment/image downloads) and notes that several members can return null, so consumers should guard results; in the application composition, [App](../Code/src/Decho/App.axaml.cs.md) and other UI components use this abstraction rather than depending directly on an implementation.

## IConnectionStore.cs
Internal contract for connection state storage.

The [IConnectionStore](../Code/src/Decho/Services/IConnectionStore.cs.md) interface describes a single responsibility: retrieve a [ServerConnection](../Code/src/Decho/Services/ServerConnection.cs.md) by server URL and return null when no connection exists. It keeps storage, caching, or creation policy behind an internal abstraction so callers such as [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md) and [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) don't depend on a specific backing store and so tests can substitute a mock or in-memory implementation.

## App.axaml.cs
`App` collaborates directly with `ConnectionService` and other members of this topic (4 dependency links).

The [App](../Code/src/Decho/App.axaml.cs.md) class is the application's composition root: it boots the Avalonia framework, registers services in a Locator, wires singletons like [IConnectionService](../Code/src/Decho/Services/IConnectionService.cs.md) and channel/user services, and constructs the main window with its view model DataContext. Because App creates and exposes the service graph, it supplies the instance of the connection service and the connection-store abstraction that downstream components consume, and it also ensures resources (the connection service and others) are disposed when the application exits.

## ChannelService.cs
`ChannelService` collaborates directly with `ChannelJoinResult` and other members of this topic (4 dependency links).

The [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md) is an internal coordinator for channel-level operations for a connected user. It implements IChannelService and composes an [IConnectionStore](../Code/src/Decho/Services/IConnectionStore.cs.md) (labeled _store in the implementation) and an ICryptoService (labeled _crypto) to perform end-to-end flows: creating channels, joining channels, and handling encrypted rooms. For encrypted channels it drives the full sequence of marking a channel encrypted, deriving a room key from a password, wrapping and transporting that key to the server, storing the wrapped key locally, and optionally unlocking the room on join to produce a [ChannelJoinResult](../Code/src/Decho/Services/ConnectionService.cs.md) that contains a history of [MessageModel](../Code/src/Decho/Models/MessageModel.cs.md) objects alongside encryption metadata. In practice ChannelService calls into the per-server context supplied by the store (a [ServerConnection](../Code/src/Decho/Services/ServerConnection.cs.md)) to perform API operations, and its higher-level results are surfaced to callers like [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) and the UI via App.

## MessageModel.cs
`MessageModel` collaborates directly with `ChannelJoinResult` and other members of this topic (3 dependency links).

The [MessageModel](../Code/src/Decho/Models/MessageModel.cs.md) is the client-side value object that represents chat messages across the UI, transport, and storage layers. Its constructor binds required values (id, author, sentAt, content, channelName) and allows optional metadata (serverUrl, attachments, replyTo, embeds); collections default to non-null lists and there is an IsLocal flag to mark client-only messages. MessageModel instances are the items returned inside a [ChannelJoinResult](../Code/src/Decho/Services/ConnectionService.cs.md) history and are emitted or consumed by the [IConnectionService](../Code/src/Decho/Services/IConnectionService.cs.md) event surface and by channel operations in [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md).

How the pieces fit

Connection management follows an oriented, event-driven composition: the application bootstrap in [App](../Code/src/Decho/App.axaml.cs.md) wires an implementation of [IConnectionService](../Code/src/Decho/Services/IConnectionService.cs.md) and an [IConnectionStore](../Code/src/Decho/Services/IConnectionStore.cs.md) into the Locator; the concrete [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) orchestrates active connections and raises events for servers, channels, and messages. Per-server state is encapsulated in [ServerConnection](../Code/src/Decho/Services/ServerConnection.cs.md) instances that the [ConnectionStore](../Code/src/Decho/Services/ConnectionStore.cs.md) holds for reuse; when channel operations are required, [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md) retrieves the appropriate ServerConnection from the store, performs API and crypto steps, and returns a [ChannelJoinResult](../Code/src/Decho/Services/ConnectionService.cs.md) whose History is a list of [MessageModel](../Code/src/Decho/Models/MessageModel.cs.md). This split keeps connection lifecycle and eventing in ConnectionService, per-server collaborators together in ServerConnection, and channel/crypto flows in ChannelService, while App composes and disposes the whole graph.

---
*Covers 8 of 8 source files identified for this topic.*

*Synthesised by AurionDocs on 2026-12-07 23:20:12 UTC*
