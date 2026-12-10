# MainWindowViewModel.cs

> **Source:** `src/Decho/ViewModels/MainWindowViewModel.cs`

## Contents

- [MainWindowViewModel](#mainwindowviewmodel)
  - [MainWindowViewModel (constructor)](#mainwindowviewmodel-constructor)
  - [AddServerCommand](#addservercommand)
  - [ChannelService](#channelservice)
  - [Chat](#chat)
  - [ConnectionService](#connectionservice)
  - [InviteService](#inviteservice)
  - [Sidebar](#sidebar)
  - [Title](#title)
  - [UserService](#userservice)
  - [AddServer](#addserver)
  - [AutoConnectSavedServer](#autoconnectsavedserver)
  - [CanDeleteMessage](#candeletemessage)
  - [ConnectAndSaveAsync](#connectandsaveasync)
  - [CreateSystemMessage](#createsystemmessage)
  - [DeleteMessageAsync](#deletemessageasync)
  - [Dispose](#dispose)
  - [EnsureChannelInList](#ensurechannelinlist)
  - [FindChannel](#findchannel)
  - [FindChannelViewModel](#findchannelviewmodel)
  - [FindServerUrlForChannel](#findserverurlforchannel)
  - [GetCurrentServerUrl](#getcurrentserverurl)
  - [HandleChannelSelected](#handlechannelselected)
  - [HandleCommandAsync](#handlecommandasync)
  - [HandleCreateChannelRequested](#handlecreatechannelrequested)
  - [HandleDeleteChannelRequested](#handledeletechannelrequested)
  - [HandleLoadMoreRequested](#handleloadmorerequested)
  - [HandleProfileRequested](#handleprofilerequested)
  - [HandleSendRequested](#handlesendrequested)
  - [HandleSendTextAsync](#handlesendtextasync)
  - [HandleServerConnectRequested](#handleserverconnectrequested)
  - [HandleServerDisconnectRequested](#handleserverdisconnectrequested)
  - [HandleServerRemoveRequested](#handleserverremoverequested)
  - [InitializeSavedServersAsync](#initializesavedserversasync)
  - [IsCurrentUser](#iscurrentuser)
  - [RefreshCurrentChannelAsync](#refreshcurrentchannelasync)
  - [RefreshOnlineUsersAsync](#refreshonlineusersasync)
  - [RemoveMessage](#removemessage)
  - [SaveOpenChannelReadPosition](#saveopenchannelreadposition)
  - [SetMainWindow](#setmainwindow)
  - [ShowConnectDialogAsync](#showconnectdialogasync)
  - [ShowErrorAsync](#showerrorasync)
  - [ShowProfileAsync](#showprofileasync)
  - [ShowPromptWindowAsync](#showpromptwindowasync)
  - [ShowSystemMessage](#showsystemmessage)
  - [WireCommandHandlerEvents](#wirecommandhandlerevents)
  - [WireConnectionServiceEvents](#wireconnectionserviceevents)

---

## MainWindowViewModel
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** class

```csharp
public sealed class MainWindowViewModel : ViewModelBase
```


Sealed class `MainWindowViewModel` is the primary ViewModel for the application's main window. It acts as the central orchestrator, wiring together the UI composition (notably the [`SidebarViewModel`](SidebarViewModel.cs.md) and [`ChatViewModel`](ChatViewModel.cs.md)) with the application's services for connections, channels, users, and invites, as well as cross-cutting concerns like notifications and read-position persistence. When you need to drive top-level window behavior, coordinate server and channel lifecycles, or respond to user actions that span multiple subsystems, you reach for this symbol rather than mutating UI or domain services directly.

### Remarks
In the MVVM structure, this symbol serves as a façade and workflow conductor for the main window. It encapsulates cross-cutting concerns and coordinates collaboration among [`IConnectionService`](../Services/IConnectionService.cs.md), [`IChannelService`](../Services/IChannelService.cs.md), [`IUserService`](../Services/IUserService.cs.md), [`IInviteService`](../Services/IInviteService.cs.md), the [`SidebarViewModel`](SidebarViewModel.cs.md), and the [`ChatViewModel`](ChatViewModel.cs.md), while exposing high-level state such as the window title (`Title`) and the current open channel. By centralizing lifecycle management and command wiring (for example, `AddServerCommand`), it keeps individual views lean and keeps tests focused on end-to-end UI flows. It also coordinates OS-level prompts and user notifications through the injected `NotificationSoundService` and [`OsNotificationService`](../Services/OsNotificationService.cs.md).

### Notes
- Async void methods such as `AddServer()` introduce potential exception handling pitfalls; prefer returning `Task` or ensuring exceptions are observed at the call site.
- The class holds UI-related state (e.g. `_mainWindow`, `_openChannel`) and coordinates with OS/dialog prompts; improper disposal or reentrancy can lead to leaks or race conditions.
- Sensitive data paths (e.g. password prompts referenced via `WireCommandHandlerEvents`) require careful handling to avoid exposing credentials in logs or UI error messages.

---

### MainWindowViewModel (constructor)
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** constructor

```csharp
public MainWindowViewModel(IConnectionService connectionService, IChannelService channelService, IUserService userService, IInviteService inviteService, CommandHandler commandHandler, NotificationSoundService notificationService, OsNotificationService osNotificationService, IReadPositionStore readPositions)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `connectionService` | [`IConnectionService`](../Services/IConnectionService.cs.md) | — |
| `channelService` | [`IChannelService`](../Services/IChannelService.cs.md) | — |
| `userService` | [`IUserService`](../Services/IUserService.cs.md) | — |
| `inviteService` | [`IInviteService`](../Services/IInviteService.cs.md) | — |
| `commandHandler` | `CommandHandler` | — |
| `notificationService` | `NotificationSoundService` | — |
| `osNotificationService` | [`OsNotificationService`](../Services/OsNotificationService.cs.md) | — |
| `readPositions` | [`IReadPositionStore`](../Services/IReadPositionStore.cs.md) | — |


The `MainWindowViewModel` constructor wires together the core services and UI components needed for the main window, storing the injected dependencies and initializing the top-level view models `Sidebar` and `Chat` so the UI is ready to operate. It then creates `AddServerCommand` via `ReactiveCommand.Create(AddServer)`, wires up chat-related actions (`Chat.Composer.SendRequested`, `Chat.Composer.CommandRequested`, `Chat.LoadMoreRequested`), applies the command/connection wiring via `WireCommandHandlerEvents()` and `WireConnectionServiceEvents()`, subscribes to changes in `Sidebar.SelectedChannel` with `_ = Sidebar.WhenAnyValue(x => x.SelectedChannel).Subscribe(HandleChannelSelected)`, and kicks off the startup sequence with `_ = InitializeSavedServersAsync()`.

---

### AddServerCommand
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** property

```csharp
public ReactiveCommand<Unit, Unit> AddServerCommand
```


The `AddServerCommand` is a `ReactiveCommand<Unit, Unit>` exposed by the view model to initiate the add-server flow from the UI. With both input and result typed as `Unit`, it represents a parameterless, fire-and-forget action that UI controls can bind to (for example, a button) to trigger server-adding logic.

#### Remarks
Using a `ReactiveCommand` provides automatic enablement through its internal can-execute handling and supports asynchronous execution without blocking the UI. It also serves as a clean abstraction boundary between the view and its logic, allowing the view model to coordinate the add-server workflow without the view needing to know implementation details.

#### Notes
- Because the property is get-only, it must be initialized in the constructor and cannot be reassigned at runtime. If you ever need to replace the command, consider making it settable or exposing a different API to swap its behavior.

---

### ChannelService
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** property

```csharp
public IChannelService ChannelService
```


This public read-only property exposes the [`IChannelService`](../Services/IChannelService.cs.md) used by the `MainWindowViewModel` to perform channel-related operations. Being a read-only accessor, the service is supplied (typically via constructor) and remains stable for the lifetime of the view model, enabling decoupling from concrete implementations and easier unit testing.

#### Remarks
By depending on the [`IChannelService`](../Services/IChannelService.cs.md) abstraction, the `MainWindowViewModel` delegates channel-related operations to a dedicated service, improving testability and allowing different implementations to be swapped without altering the view model. The read-only nature of `ChannelService` signals a fixed dependency contract for the UI layer.

---

### Chat
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** property

```csharp
public ChatViewModel Chat
```


The `Chat` property exposes the [`ChatViewModel`](ChatViewModel.cs.md) instance used by the main window, providing a single, read-only entry point for chat state and commands that the UI binds to. Use this property when wiring chat controls or triggering chat actions from the view, rather than creating or wiring a separate [`ChatViewModel`](ChatViewModel.cs.md) instance.

#### Remarks
This property acts as a deliberate boundary between chat UI concerns and the rest of the view model, ensuring chat state and commands live in a cohesive [`ChatViewModel`](ChatViewModel.cs.md) while being exposed through a stable, read-only accessor. By presenting a single entry point, it supports clean data bindings and encapsulates the chat domain, reducing the risk of duplicating chat state across the UI. This arrangement helps coordinate chat behavior with other UI concerns without exposing mutable internals.

#### Notes
- Ensure initialization to avoid null bindings; `Chat` should be set during construction or initialization, as it is a read-only property.
- Because it is a read-only property, consumers should not attempt to assign to `Chat`; any updates should be made through the [`ChatViewModel`](ChatViewModel.cs.md) properties and commands.


---

### ConnectionService
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** property

```csharp
public IConnectionService ConnectionService
```


The `ConnectionService` property is a read-only accessor on `MainWindowViewModel` that exposes the underlying [`IConnectionService`](../Services/IConnectionService.cs.md). Use it to access connection-related operations from the view model without creating or managing the service yourself.

---

### InviteService
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** property

```csharp
public IInviteService InviteService
```


This read-only property `InviteService` exposes the [`IInviteService`](../Services/IInviteService.cs.md) to the `MainWindowViewModel`, allowing the view model to delegate invite-related functionality to the service layer. It should be used whenever the UI needs to perform or coordinate invites without embedding the invitation logic in the view model.

---

### Sidebar
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** property

```csharp
public SidebarViewModel Sidebar
```


Exposes the current [`SidebarViewModel`](SidebarViewModel.cs.md) instance from the main window as a read-only property. It provides a stable binding anchor for the UI to observe and interact with the sidebar's state and commands without allowing callers to replace the view model.

#### Remarks

By centralizing access to the sidebar through `MainWindowViewModel.Sidebar`, the UI remains decoupled from the concrete sidebar implementation and the main view model retains control over lifecycle. Consumers can bind to the sidebar, trigger its commands, and react to its state changes via this single point, without mutating the property itself.

---

### Title
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** property

```csharp
public string Title
```


The `Title` property is a read-only auto-property in the `MainWindowViewModel` that exposes the window title for data binding in the UI. It is initialized inline to the string `Decho`, guaranteeing a fixed title for the lifetime of the view model instance.

#### Remarks

The `Title` property is read-only by design, centralizing the window title and preventing accidental changes from the view layer. If dynamic title updates are required, replace it with a mutable property and raise `PropertyChanged` notifications to keep the UI in sync.

#### Notes

- The `Title` property has no setter, so its value is fixed after construction.
- To support runtime changes, introduce a mutable property (with a `set`) and notify the UI via `INotifyPropertyChanged`.

---

### UserService
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** property

```csharp
public IUserService UserService
```


Represents a read-only access point to user-related operations through the [`IUserService`](../Services/IUserService.cs.md) abstraction. The `UserService` property allows the view model to delegate user workflows to a service implementation without depending on a concrete type, typically provided via constructor injection. Use this property when the view model needs to perform user-related actions while staying loosely coupled to business logic.

#### Remarks
This property encodes the view model’s dependency on [`IUserService`](../Services/IUserService.cs.md), keeping UI logic decoupled from business logic and concrete implementations. It supports testability and environment-driven configurability by allowing different [`IUserService`](../Services/IUserService.cs.md) implementations to be supplied without changing the view model.

---

### AddServer
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async void AddServer()
```

**Returns:** `void`


`AddServer` orchestrates the user-driven flow to add a server by first presenting a connect dialog via `ShowConnectDialogAsync` and, if a non-null `ConnectDialogResult` is returned, delegating to `ConnectAndSaveAsync` to perform the connection and persistence. If an exception occurs during the connection attempt, the user is presented with a friendly error dialog via `ShowErrorAsync`.

#### Remarks
This method acts as the UI-facing coordinator for the server-adding workflow, delegating the actual work to `ConnectAndSaveAsync` and centralizing error presentation with `ShowErrorAsync`. By encapsulating the dialog presentation, the connection attempt, and error reporting here, the rest of the view model remains focused on state management and command wiring rather than operational sequencing.

#### Notes
- The initial call to `ShowConnectDialogAsync` is not enclosed in the `try` block, so exceptions there would escape this method.
- Because this method is declared `async void`, callers cannot await its completion, and exceptions may be unobserved unless the UI dispatches exceptions appropriately.

---

### AutoConnectSavedServer
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task AutoConnectSavedServer(ServerViewModel serverVm, SavedServer saved)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `serverVm` | [`ServerViewModel`](ServerViewModel.cs.md) | — |
| `saved` | `SavedServer` | — |

**Returns:** `Task`


AutoConnectSavedServer is a private helper that participates in the auto-connect flow by initiating a connection to a saved server using stored credentials via `ConnectionService.ConnectWithSavedTokenAsync` when both `saved.Username` and `saved.RefreshToken` are present; if either credential is missing it returns early. It sets `serverVm.IsConnecting` to true before attempting the connection and, if an exception occurs, resets the flag to false and logs the error via `Debug.WriteLine`.

#### Remarks
This symbol centralizes the UI-facing connection initiation from saved credentials, keeping the auto-connect logic separate from the actual connection mechanics implemented by `ConnectionService`. By toggling the `serverVm.IsConnecting` flag on the [`ServerViewModel`](ServerViewModel.cs.md), it provides immediate feedback to the user that a connection attempt is in progress. The catch path ensures failures are surfaced via `Debug.WriteLine`, which helps diagnose issues without crashing the UI during automated reconnect scenarios.

#### Notes
- The only code path that resets `serverVm.IsConnecting` is the catch block; a successful connection leaves the flag set, so the caller may need to clear it or rely on downstream state changes.
- If `saved.Username` or `saved.RefreshToken` are missing, the method returns without attempting a connection or altering UI state.

---

### CanDeleteMessage
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
public bool CanDeleteMessage(MessageViewModel message)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `message` | [`MessageViewModel`](MessageViewModel.cs.md) | — |

**Returns:** `bool`


CanDeleteMessage determines whether the current user is permitted to delete a given message in the chat UI. It hides the delete action when deletion is guaranteed to fail (for local messages or when the server is not connected), so users are not presented with an option they cannot perform. The decision is anchored in server authority: the server has final say, and a moderator must have a higher role than the message author. The method first checks for local messages or disconnected servers and returns false in those cases. If the current user is the author, deletion is allowed. Otherwise, it looks up the current online user on the same server; if there is no online entry for the user or the entry indicates a role of at least `ServerRole.Mod`, deletion is permitted. If none of these conditions apply, deletion is not allowed.

---

### ConnectAndSaveAsync
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task ConnectAndSaveAsync(ConnectDialogResult result)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `result` | `ConnectDialogResult` | — |

**Returns:** `Task`


ConnectAndSaveAsync coordinates the finalization of a user-initiated connection by authenticating with either a saved refresh token (when RememberMe is enabled) or fresh credentials, and then persisting the server details for future sessions. It constructs a `SavedServer` record from the current connection, populates identity and metadata (including the host name derived from the URL, last connected time, and the optional `RefreshToken` when `RememberMe` is true), and saves it via `ConfigManager.SaveServer`.

#### Remarks
ConnectAndSaveAsync serves as a small orchestration helper that bridges `ConnectionService` and `ConfigManager` during login. By centralizing this post-connection persistence, it ensures that the last-connected server and user credentials are stored consistently across launches, and that the refresh token is saved only when the user opted into RememberMe. The host name displayed in the saved entry is derived from the provided server URL, and the last connection timestamp is captured with `DateTimeOffset.Now` for ordering and display purposes.

#### Notes
- Assumes `result.ServerUrl` is a well-formed URI; a malformed URL will throw when constructing `new Uri(result.ServerUrl)`.
- When `RememberMe` is false, the saved entry will not store the `RefreshToken` (it will be `null`).
- If an existing server is found, `LeftChannels` and `LastReadMessages` are carried over; otherwise they default to empty collections.

---

### CreateSystemMessage
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private static MessageModel CreateSystemMessage(string text, string channelName, string serverUrl)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `text` | `string` | — |
| `channelName` | `string` | — |
| `serverUrl` | `string` | — |

**Returns:** [`MessageModel`](../Models/MessageModel.cs.md)


Creates a system-generated [`MessageModel`](../Models/MessageModel.cs.md) that represents an internal notification or informational entry. It generates a unique Id with `Guid.NewGuid().ToString("N")`, uses a dedicated system author via `new UserModel("system", "System")`, timestamps the message with `DateTimeOffset.Now`, and populates the content and context from the provided arguments: `text`, `channelName`, and `serverUrl`. The returned object marks `IsLocal` as `true`, distinguishing it from messages received from a server.

#### Remarks

Centralizes the creation of system messages to guarantee a uniform system identity and metadata across the UI. By using the dedicated [`UserModel`](../Models/UserModel.cs.md) with Id `system` and DisplayName `System`, system messages are easily recognizable and filterable. The `IsLocal = true` flag communicates that this message originated from the client rather than the server, guiding rendering and syncing behavior.

#### Notes

- `DateTimeOffset.Now` uses local time; for UTC consistency, consider `DateTimeOffset.UtcNow`.

---

### DeleteMessageAsync
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
public async Task DeleteMessageAsync(MessageViewModel message)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `message` | [`MessageViewModel`](MessageViewModel.cs.md) | — |

**Returns:** `Task`


Prompts the user to confirm deletion of a message and, if confirmed, deletes it on the server and updates the UI accordingly. It resolves the target server URL from `message.ServerUrl` (falling back to `Chat.CurrentServerUrl`), calls `ChannelService.DeleteMessageAsync` with that URL and the message's `Model.Id`, and then updates the UI by invoking `RemoveMessage` with the server URL, channel name, and message id. If any exception occurs, it surfaces a user-visible error via `ShowErrorAsync`.

---

### Dispose
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
public void Dispose()
```

**Returns:** `void`


Implements the disposal logic for the main window view model, invoked when the view model is being cleaned up. It saves the current open-channel read position by calling `SaveOpenChannelReadPosition()`, clears staged chat files with `Chat.Composer.ClearStagedFiles()`, and disposes the `ConnectionService` via `ConnectionService.Dispose()` to release resources and terminate network connections.

#### Remarks
Acts as the canonical cleanup point for the main window view model, coordinating three concerns: state persistence (`SaveOpenChannelReadPosition()`), UI hygiene (`Chat.Composer.ClearStagedFiles()`), and resource teardown (`ConnectionService.Dispose()`). It saves user state before tearing down the chat UI and the network layer, ensuring a clean shutdown and enabling a fresh start on next use. By centralizing cleanup in this method, callers can dispose the view model without needing to track each collaborator individually.

#### Notes
- This method assumes non-null collaborators; if `Chat`, `Composer`, or `ConnectionService` are null, a `NullReferenceException` could be thrown.

---

### EnsureChannelInList
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private void EnsureChannelInList(string serverUrl, string channelName)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `serverUrl` | `string` | — |
| `channelName` | `string` | — |

**Returns:** `void`


The private helper in `MainWindowViewModel` fetches the [`ServerModel`](../Models/ServerModel.cs.md) for the given `serverUrl` via `Sidebar.GetServer` and ensures a channel named `channelName` exists on that server. If the server is found and does not already contain a channel with that name, it constructs a new [`ChannelModel`](../Models/ChannelModel.cs.md) with a generated `Id` and default attributes (public, not protected, not encrypted, not system) and an empty `Messages` collection, wraps it in a [`ChannelViewModel`](ChannelViewModel.cs.md), and adds it to the server's `Channels` collection. This centralizes the channel provisioning logic so callers can guarantee a channel's presence without duplicating creation logic.

---

### FindChannel
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private ChannelModel? FindChannel(string serverUrl, string channelName)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `serverUrl` | `string` | — |
| `channelName` | `string` | — |

**Returns:** `ChannelModel?`


FindChannel locates the [`ChannelModel`](../Models/ChannelModel.cs.md) for a given `serverUrl` and `channelName` by querying the UI-level `Sidebar` for the corresponding [`ServerViewModel`](ServerViewModel.cs.md) and then looking in that server’s `Channels` collection for a channel whose `Name` matches `channelName`, returning the channel’s `Model` or null if nothing matches. Use this helper when you need the underlying channel data model to perform channel-specific UI actions without duplicating the lookup logic.

#### Remarks
FindChannel centralizes the UI-layer lookup logic in a single private helper, reducing duplication and keeping the path from the UI surface to the [`ChannelModel`](../Models/ChannelModel.cs.md) consistent. It relies on the in-memory UI state provided by `Sidebar` and the server’s `Channels`; if the server isn’t loaded or the channel name isn’t present, the method returns null rather than throwing, which callers must handle gracefully. This pattern helps prevent scattered null checks at call sites and makes future tweaks to how channels are resolved isolated to this method.

#### Notes
- Return value is nullable; callers must handle `null`.
- If multiple channels share the same `Name`, this implementation returns the first match due to `FirstOrDefault`.
- No side effects; does not mutate state or perform I/O.

---

### FindChannelViewModel
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private ChannelViewModel? FindChannelViewModel(string serverUrl, string channelName)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `serverUrl` | `string` | — |
| `channelName` | `string` | — |

**Returns:** `ChannelViewModel?`


FindChannelViewModel is a private helper that resolves a [`ServerViewModel`](ServerViewModel.cs.md) for a given `serverUrl` via the global `Sidebar` and then returns the first [`ChannelViewModel`](ChannelViewModel.cs.md) whose `Name` matches the supplied `channelName`, or null if no such channel exists. Use this when you need a specific channel view-model to drive UI logic for a particular server, without re-implementing the server/channel lookup in multiple places.

#### Remarks
This abstraction hides the boilerplate of locating a server instance and then selecting a channel by name. It expresses the intent that channel identity is determined by its `Name` and makes callers rely on a single lookup path, improving consistency and testability.

#### Notes
- Be mindful of nullability: if the server cannot be found, the method returns null; if a non-null server has a null `Channels` collection, calling `FirstOrDefault` could throw a `NullReferenceException`.
- The channel name comparison is case-sensitive (`c.Name == channelName`); ensure the input matches exactly.

---

### FindServerUrlForChannel
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private string FindServerUrlForChannel(ChannelViewModel channel)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `channel` | [`ChannelViewModel`](ChannelViewModel.cs.md) | — |

**Returns:** `string`


FindServerUrlForChannel takes a [`ChannelViewModel`](ChannelViewModel.cs.md) and scans the in-memory `Sidebar.Servers` collection to locate the [`ServerViewModel`](ServerViewModel.cs.md) whose `Channels` contain that channel, returning that server's `ServerUrl`. If no hosting server is found, it returns `string.Empty`.

#### Remarks
FindServerUrlForChannel centralizes the mapping from a channel to its hosting server within `MainWindowViewModel` and is intentionally private, so UI code can obtain the server URL without duplicating lookup logic. The method performs a straightforward linear search over the servers and their channels, which is sufficient for typical UI usage; if the server set or channel count grows large, consider caching or indexing the relationship. It also assumes a channel belongs to at most one server in the current in-memory model; in the unlikely case of duplicates, the first match is returned.

#### Notes
- Returns `string.Empty` when no matching server is found; callers should handle this as a not-found case rather than treating it as a valid URL.

---

### GetCurrentServerUrl
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private string GetCurrentServerUrl()
```

**Returns:** `string`


Returns the active server URL by forwarding the call to `Chat.CurrentServerUrl`. This private helper centralizes access to the chat's server address within the `MainWindowViewModel`, keeping call sites focused on behavior rather than on direct interactions with `Chat`.

#### Remarks
This private wrapper insulates the `MainWindowViewModel` from direct access to `Chat`, so changes to how the URL is sourced can be confined here. It preserves a single point of truth for the server URL and provides a hook for future enhancements (e.g., fallback handling or formatting) without touching call sites.

---

### HandleChannelSelected
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private void HandleChannelSelected(ChannelViewModel? channel)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `channel` | `ChannelViewModel?` | — |

**Returns:** `void`


When a channel is selected, `HandleChannelSelected` orchestrates the switch by saving the current open channel's read position via `SaveOpenChannelReadPosition`, clearing the unread marker on the previous channel (`_openChannel`), and assigning the new channel as the open one. It then updates the chat context with `Chat.SetChannel`, clears the channel's unread messages, and configures the `Chat.Composer` state (read-only or unlocked) based on whether the channel is a system channel, is protected, or is a normal channel, before starting an asynchronous flow to join the channel (including encrypted channels that require a passphrase) and merging its history into the channel. If the channel remains the active one, it may reveal the next unread message marker. 

#### Remarks
This method centralizes the channel-switching semantics across the UI and data layers: read-state preservation, server-context propagation to `Chat` and the composer, and the encryption-aware join sequence. By coordinating immediate UI updates with a background join flow, it reduces duplication and helps ensure consistent behavior when users navigate between channels, including proper handling of locked or protected channels during the transition.

#### Notes
- Be mindful of potential race conditions if users switch channels rapidly since a long-running background join task may still be in progress while another channel is selected. The code relies on the current `_openChannel` reference to decide whether to reveal the unread marker, which can be affected by quick switches.
- The asynchronous path may prompt for a passphrase from a background context; UI prompts are marshalled to the UI thread, but rapid interactions can still lead to overlapping prompts or state changes if not coordinated carefully.

---

### HandleCommandAsync
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task<string?> HandleCommandAsync(string commandText)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `commandText` | `string` | — |

**Returns:** `Task<string?>`


HandleCommandAsync forwards the provided `commandText` to `_commandHandler.HandleAsync`, shows any produced `CommandResult.Message` to the user through `ShowSystemMessage` when present, and returns that message (which may be null). This small private helper centralizes the pattern of executing a command and surfacing feedback in an asynchronous workflow.

#### Remarks
By keeping this logic private and isolated, the view model can consistently reflect command feedback without duplicating UI notification code. It also preserves asynchrony and makes the return value available to callers who need the raw `CommandResult.Message` for further handling.

#### Notes
- Returns `null` when there is no message to return, so callers must handle a possible null value.
- The method is `private`, and thus intended for internal use within its containing type.


---

### HandleCreateChannelRequested
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task HandleCreateChannelRequested(ServerViewModel server)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `server` | [`ServerViewModel`](ServerViewModel.cs.md) | — |

**Returns:** `Task`


Orchestrates the end-to-end flow for creating a new channel from the main window: it opens a [`CreateChannelWindow`](../Views/CreateChannelWindow.axaml.cs.md) dialog to collect details, creates the channel with `ChannelService.CreateChannelAsync`, then joins the channel with `ChannelService.JoinChannelAsync`, and finally updates the UI by adding a [`ChannelViewModel`](ChannelViewModel.cs.md) to the server's `Channels`, selecting it, replaying the join history as messages, and showing a system message confirming creation. If any step fails, it surfaces an error dialog.

#### Remarks

This method centralizes the cross-cutting concerns of channel creation: UI collection, backend creation, and UI state synchronization. By marshaling updates to the UI thread and mutating the server's channel collection in one place, it ensures the new channel is consistently represented and immediately ready for interaction. It tightly couples the user action, service-layer outcome, and view-model updates, making it the canonical entry point for channel creation from the main window.

#### Notes

- Be mindful that `dialog.ResultName` is passed with a non-null assertion (`dialog.ResultName!`) when calling `ChannelService.CreateChannelAsync`; if the dialog allows a null name, this could throw. Validate inputs or remove the bang in production.

---

### HandleDeleteChannelRequested
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task HandleDeleteChannelRequested(ServerViewModel server)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `server` | [`ServerViewModel`](ServerViewModel.cs.md) | — |

**Returns:** `Task`


HandleDeleteChannelRequested is the UI-bound handler that coordinates the deletion of a chat channel for a specific server. It validates that a channel is currently selected on the server, prevents deletion of the default channel, prompts the user for confirmation, invokes `ChannelService.DeleteChannelAsync` to perform the deletion, and, on success, updates the in-memory channel list and UI (removing the channel, selecting a default channel, and posting a system message) or shows an error if deletion fails.

#### Remarks
By centralizing the delete-channel flow, this method ensures consistent UX and state mutation across the chat server UI. It bridges the user interaction (confirmations and warnings) with the domain operation (`ChannelService.DeleteChannelAsync`) and then synchronizes `server.Channels` and the current selection via the UI thread (`Avalonia.Threading.Dispatcher.UIThread.Post`). This separation helps keep business logic isolated in `ChannelService` while the view model handles user experience.

#### Notes
- If `_mainWindow` is null at invocation, the method returns early without user feedback.
- If there are no remaining channels after deletion, `server.SelectedChannel` may become `null`; ensure the UI handles an empty channel list.

---

### HandleLoadMoreRequested
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async void HandleLoadMoreRequested()
```

**Returns:** `void`


This private handler responds to a user action to load older messages for the active channel. It validates the server and channel context, locates the [`ChannelViewModel`](ChannelViewModel.cs.md), marks `Chat.IsLoadingMore` as true, computes the offset as the number of non-local messages, calls `ChannelService.GetHistoryAsync(serverUrl, channelName, HubConstants.DefaultHistoryCount, offset)` to fetch older messages, and inserts them into the channel with `channel.InsertMessages` when any are returned; exceptions are logged and the loading state is cleared in the `finally` block.

#### Remarks
This method acts as a bridge between the UI layer and the history service, orchestrating incremental history retrieval and ensuring the UI state remains consistent even in partial failure. By using the `IsLocal` flag to compute the offset, it avoids duplicating locally echoed messages. The `try`/`finally` pattern guarantees the UI's loading indicator is reset even if the fetch fails, preventing the interface from getting stuck in a loading state.

#### Notes
- This is an `async void` event-style handler; it is fire-and-forget by design, and exceptions are caught inside, but rapid consecutive invocations could lead to reentrancy issues.
- If the current server or channel context is missing, or the channel cannot be found, the method returns silently without user-facing feedback.
- The batch size used for history retrieval is governed by `HubConstants.DefaultHistoryCount`; changing it affects how much history is fetched per request.

---

### HandleProfileRequested
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task HandleProfileRequested(ServerViewModel server)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `server` | [`ServerViewModel`](ServerViewModel.cs.md) | — |

**Returns:** `Task`


The method `HandleProfileRequested` resolves the current user for the given `server` via `UserService.GetCurrentUsername` and, if a username is found, forwards to `ShowProfileAsync` to display that user's profile. If no username is available, it completes without presenting a profile.

#### Remarks
This private helper is a small orchestration point in the profile-view flow. It delegates identity resolution to `UserService.GetCurrentUsername` and defers to `ShowProfileAsync` for the actual UI rendering, keeping the view model focused on coordinating actions rather than implementing presentation logic.

#### Notes
- No action is taken when `username` is null or empty; this is a silent no-op that can surface as a missing-profile prompt if not guarded by higher-level flow.

---

### HandleSendRequested
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private void HandleSendRequested(string serverUrl, string text, IReadOnlyList<string> filePaths, Guid? replyToMessageId)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `serverUrl` | `string` | — |
| `text` | `string` | — |
| `filePaths` | `IReadOnlyList<string>` | — |
| `replyToMessageId` | `Guid?` | — |

**Returns:** `void`


HandleSendRequested orchestrates sending a message to the current channel on the provided server, choosing between attachments, commands, or a plain message. It returns early when there is no active channel (`Chat.CurrentChannelName`). If attachments are supplied (`filePaths.Count > 0`), it launches a background task to post the message with attachments via `ChannelService.SendMessageWithAttachmentsAsync`, and always cleans up the temporary files with `PastedImageStore.Delete` in a finally block. If the text is a recognized command (`_commandHandler.IsCommand(text)`), it delegates to `HandleCommandAsync` in a background task; otherwise it posts a normal message via `ChannelService.SendMessageAsync`, including the optional `replyToMessageId`.

---

### HandleSendTextAsync
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task HandleSendTextAsync(string text)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `text` | `string` | — |

**Returns:** `Task`


This private async helper forwards the given `text` to the currently selected chat channel on the active server. It fetches the server URL via `GetCurrentServerUrl()` and the channel via `Chat.CurrentChannelName`; if either is null or empty, it returns without sending. When both are present, it awaits `ChannelService.SendMessageAsync(serverUrl, channelName, text)` and, if any exception occurs, logs the error with `Debug.WriteLine`.

#### Remarks
`HandleSendTextAsync` acts as the bridge between the UI action of sending a message and the messaging service. It centralizes the send-path, guarding against missing server or channel context to prevent invalid calls. The try-catch preserves UI responsiveness by swallowing failures and only logging to `Debug`, which means user-visible error handling would need to be added at a higher layer if required.

#### Notes
- It swallows exceptions and logs only to `Debug.WriteLine`; in release builds this may hide failures from users.

---

### HandleServerConnectRequested
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task HandleServerConnectRequested(ServerViewModel serverVm)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `serverVm` | [`ServerViewModel`](ServerViewModel.cs.md) | — |

**Returns:** `Task`


`HandleServerConnectRequested` orchestrates the user-driven connection flow for a selected server. It locates a saved server entry from `ConfigManager.Load().SavedServers` whose `Url` matches `serverVm.ServerUrl` using `StringComparison.OrdinalIgnoreCase` to prefill the connect dialog via `ShowConnectDialogAsync(prefill)`. If the user cancels (the dialog result is `null`), it returns immediately. Otherwise it sets `serverVm.IsConnecting` to true and awaits `ConnectAndSaveAsync(result)`; if an exception occurs, it resets `serverVm.IsConnecting` to false and shows a user-facing error via `ShowErrorAsync("Connection Failed", $"Could not connect to server:
{ex.Message}")`.

---

### HandleServerDisconnectRequested
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task HandleServerDisconnectRequested(ServerViewModel serverVm)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `serverVm` | [`ServerViewModel`](ServerViewModel.cs.md) | — |

**Returns:** `Task`


Handles the user-initiated disconnect for a server represented by [`ServerViewModel`](ServerViewModel.cs.md). It saves the current channel read positions by calling `SaveOpenChannelReadPosition()`, then calls `DisconnectAsync` on `ConnectionService` using the server URL from `serverVm.ServerUrl`. Any exception during disconnect is caught and logged via `Debug.WriteLine` without rethrowing.

#### Remarks
This method acts as the UI-level orchestrator for server disconnections, ensuring per-channel read positions are saved before termination and delegating the network operation to `ConnectionService`. The silent catch-and-log approach keeps the UI responsive, but it means disconnection failures are not surfaced to the user — consider surfacing errors if user feedback is required.

#### Notes
- Errors during disconnect are only logged via `Debug.WriteLine` and not surfaced to the user; consider adding user-visible feedback or a retry mechanism if needed.

---

### HandleServerRemoveRequested
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task HandleServerRemoveRequested(ServerViewModel serverVm)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `serverVm` | [`ServerViewModel`](ServerViewModel.cs.md) | — |

**Returns:** `Task`


Handles a user-initiated request to remove a server by delegating to `ConnectionService.RemoveServerAsync` with the server URL from the provided [`ServerViewModel`](ServerViewModel.cs.md), and it catches and logs any exceptions via `Debug.WriteLine` to avoid propagating errors to the caller.

#### Remarks
Acts as a small adaptor in the UI layer, isolating the removal operation from the rest of the view model and ensuring the call does not leak exceptions to the caller. It defers to `ConnectionService` for the actual removal and only logs failures with `Debug.WriteLine`, keeping error handling out of the immediate control flow.

#### Notes
- This implementation swallows exceptions by logging to `Debug.WriteLine` rather than surfacing them to the UI; consider propagating an error or signaling a failure to callers if user feedback is required.

---

### InitializeSavedServersAsync
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task InitializeSavedServersAsync()
```

**Returns:** `Task`


Initializes the saved servers by loading configuration, creating a placeholder [`ServerModel`](../Models/ServerModel.cs.md) for each entry, wrapping it in a [`ServerViewModel`](ServerViewModel.cs.md), attaching lifecycle event handlers (`ConnectRequested`, `DisconnectRequested`, `RemoveRequested`), and adding the view model to the `Sidebar.Servers` on the UI thread. If a saved entry includes a refresh token and `RememberMe` is true, it starts an auto-connect task for that server and awaits all such tasks, effectively restoring the user's saved sessions during startup.

#### Remarks
By translating persisted data into UI-facing view models, this method decouples storage from presentation and ensures the sidebar can render its items immediately while connections are established in the background. Wiring `ConnectRequested`, `DisconnectRequested`, and `RemoveRequested` events on the [`ServerViewModel`](ServerViewModel.cs.md) centralizes server lifecycle handling, promoting consistent behavior across the application. Dispatching UI updates via `Dispatcher.UIThread.Post` guarantees thread safety when mutating the `Sidebar.Servers` collection.

#### Notes
- Startup latency is driven by the number of saved servers and the parallel auto-connect tasks; `InitializeSavedServersAsync` completes when all auto-connections finish via `Task.WhenAll`.
- UI updates occur on the Avalonia UI thread; any code depending on the server entries being present must rely on the posted action or await subsequent UI mutations.

---

### IsCurrentUser
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private bool IsCurrentUser(string serverUrl, string username)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `serverUrl` | `string` | — |
| `username` | `string` | — |

**Returns:** `bool`


IsCurrentUser returns true when the provided `username` equals the current user for the given `serverUrl`, by comparing it to the value returned by `UserService.GetCurrentUsername(serverUrl)` in a case-insensitive manner using `StringComparison.OrdinalIgnoreCase`.

As a private helper in `MainWindowViewModel`, it is used to branch UI logic for actions that involve the current user, without duplicating the retrieval and comparison logic elsewhere.

#### Remarks

Centralizes the "current user" check within the view model so changes to how the username is retrieved or compared are localized to this helper. Using `StringComparison.OrdinalIgnoreCase` guarantees a culture-insensitive match, preventing locale-specific differences from affecting the comparison.

---

### RefreshCurrentChannelAsync
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task RefreshCurrentChannelAsync(string serverUrl)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `serverUrl` | `string` | — |

**Returns:** `Task`


RefreshCurrentChannelAsync fetches the latest messages for the currently selected channel when the provided `serverUrl` matches the application's current server and a channel is selected, then merges any new messages into the channel’s in-memory view on the UI thread. It obtains history via `ChannelService.GetHistoryAsync` using `HubConstants.DefaultHistoryCount` and a starting index of 0, deduplicates by `MessageModel.Id` against the existing messages, and appends unseen messages by invoking `channel.AddMessage` inside `Avalonia.Threading.Dispatcher.UIThread.Post`. Any exceptions are caught and logged to the debug output.

#### Remarks
This helper encapsulates the cross-cutting concern of refreshing the actively viewed channel without reloading the entire UI state. It enforces safeguards against applying history to a non-current server or absent channel, and it centralizes the deduplication and UI-thread marshalling to keep the channel view consistent and responsive.

#### Notes
- Failures are not surfaced to the UI; errors are only logged via `Debug.WriteLine`, so callers should not rely on user-visible failure signals.
- The refresh is guarded by server/channel checks; if the user switches channels or servers during the operation, the update will not be applied, avoiding incorrect UI state.

---

### RefreshOnlineUsersAsync
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task RefreshOnlineUsersAsync(string serverUrl, string channelName)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `serverUrl` | `string` | — |
| `channelName` | `string` | — |

**Returns:** `Task`


RefreshOnlineUsersAsync retrieves the current online user list for a given `serverUrl` and `channelName` by calling `UserService.GetOnlineUsersAsync`, then marshals an update to the Avalonia UI thread to present those users in the chat via `Chat.SetOnlineUsers(users)`. If an error occurs, it logs a diagnostic message to `Debug.WriteLine` and prevents the exception from propagating, preserving UI responsiveness.

#### Remarks
Because the UI update must occur on the UI thread, the method uses `Dispatcher.UIThread.Post` to marshal the call to `Chat.SetOnlineUsers(...)`. This keeps data retrieval responsibilities decoupled from rendering, with the view model orchestrating the refresh of the online user list and the chat UI reflecting that state. The method encapsulates online-user refresh logic in the view model, promoting a clean separation between service interaction and UI presentation.

#### Notes
- The catch block logs exceptions to `Debug.WriteLine` but does not surface errors to the user, which may hide failures from end users; consider surfacing an in-app notification for critical cases.
- The UI update assumes `Chat` is available when the UI thread runs; if the `Chat` reference is disposed or not yet initialized, the update could fail at runtime. Ensure the `Chat` component lifecycle aligns with refresh invocations.


---

### RemoveMessage
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private void RemoveMessage(string serverUrl, string channelName, string messageId)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `serverUrl` | `string` | — |
| `channelName` | `string` | — |
| `messageId` | `string` | — |

**Returns:** `void`


Removes a message identified by `messageId` from the channel located at `serverUrl`/`channelName`; if that message is currently the composer’s reply target, it clears the reply target to avoid pointing at a deleted message. It then delegates the removal to the channel view model through `FindChannelViewModel(serverUrl, channelName)?.RemoveMessage(messageId)`.

#### Remarks
Acts as UI-layer glue that keeps the composer state in sync with channel content. By clearing the reply target before removal, it prevents stale references from surfacing in the UI after deletion. The null-conditional on the channel finder ensures the call is a no-op if the channel cannot be located, avoiding exceptions in edge cases.

#### Notes
- Be aware that if `Chat.Composer.ReplyTarget` is non-null but `ReplyTarget.Model` is null, evaluating `ReplyTarget?.Model.Id` could throw; the code relies on a non-null Model in typical flows.

---

### SaveOpenChannelReadPosition
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private void SaveOpenChannelReadPosition()
```

**Returns:** `void`


Marks the currently open channel as fully read and persists the last-read message id as the user's read position, but only if there is an active open channel, the mark-all-read operation succeeds, and a last-read id is available (captured as `messageId`). Use this instead of updating read state manually after each action, because it centralizes the checks and prevents saving incomplete positions when a channel isn't open or the read-mark fails.

#### Remarks

This method acts as a thin bridge between the in-memory channel state (`_openChannel`) and the persistent read position store (`_readPositions`). It saves a durable resume point by persisting the last-read message identifier (`LastReadMessageId`, captured as `messageId`) keyed by `_openChannelServerUrl` and `_openChannel.Name` via a single guarded call to `_readPositions.Save(_openChannelServerUrl, _openChannel.Name, messageId)`, but only when the channel can be marked as fully read. This ensures that a user returning to the channel resumes at the correct point, even if the application restarts.

#### Notes

- If `_openChannel` is null or `MarkAllRead()` returns false, no persistence occurs. The method gracefully avoids writing an incomplete read position. 
- No exception handling is visible here; IO errors from `_readPositions.Save` will propagate to the caller.


---

### SetMainWindow
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
public void SetMainWindow(Window window)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `window` | `Window` | — |

**Returns:** `void`


Sets the internal `_mainWindow` field to the supplied `Window` instance, providing the `MainWindowViewModel` with a handle to the application's main window for UI coordination. Call this method to inject the main window after the view model's creation rather than tying the view model to a newly created `Window` or accessing UI elements directly.

#### Remarks
This setter acts as a lightweight dependency bridge between the view and view model. It allows the view to furnish the main window to the view model without the view model taking responsibility for window creation, improving testability by isolating window-host concerns from construction.

#### Notes
- No null-check is performed; passing `null` will assign `null` to `_mainWindow`, which may lead to null-reference exceptions later if the view model assumes a non-null window.

---

### ShowConnectDialogAsync
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task<ConnectDialogResult?> ShowConnectDialogAsync(SavedServer? prefill)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `prefill` | `SavedServer?` | — |

**Returns:** `Task<ConnectDialogResult?>`


ShowConnectDialogAsync encapsulates the process of creating and displaying the connect dialog anchored to the application's main window, returning the user's `ConnectDialogResult?`. If `_mainWindow` is not available, it returns `null` immediately. It loads saved server configurations via `ConfigManager.Load`, selects the appropriate [`ConnectDialogWindow`](../Views/ConnectDialogWindow.axaml.cs.md) constructor depending on whether a `prefill` is provided, and then awaits the dialog's result via `dialog.ShowDialog<ConnectDialogResult?>(_mainWindow)`.

#### Remarks
This method centralizes the UI flow for presenting a connect dialog from the `MainWindowViewModel`, guaranteeing a consistent owner window (`_mainWindow`) and the correct constructor path for prefilled scenarios. By isolating the dialog-launch logic here, the ViewModel remains focused on orchestration and state rather than view-creation details.

#### Notes
- The method may return `null` either because `_mainWindow` is `null` or because the user cancels the dialog, so callers should handle both cases gracefully.

---

### ShowErrorAsync
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task ShowErrorAsync(string title, string message)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `title` | `string` | — |
| `message` | `string` | — |

**Returns:** `Task`


Displays a modal error dialog using the UI framework's standard message box, with the provided `title` and `message`, owned by `_mainWindow`, and awaited via `ShowWindowDialogAsync`. It centralizes error notification in `MainWindowViewModel` so callers surface errors without duplicating dialog-creation code.

#### Remarks
By encapsulating the dialog creation and display, this method ensures a uniform user experience for error reporting while keeping the `MainWindowViewModel` focused on business logic. The dialog is owned by `_mainWindow`, guaranteeing modality relative to the main window, and the `await` ensures the flow halts until the user acknowledges the error. The use of `IMsBox<ButtonResult>` and `ButtonEnum.Ok` ties the behavior to the UI framework's standard dialog, making it straightforward to adjust globally if needed.

#### Notes
- The caller must ensure the field `_mainWindow` is valid and not disposed when invoking this method; otherwise the dialog cannot be shown.
- The result of the dialog is intentionally ignored (`_ = await ...`); if you need to react to the user's choice, return the `ButtonResult` or expose a callback.

---

### ShowProfileAsync
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
public async Task ShowProfileAsync(string serverUrl, string username)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `serverUrl` | `string` | — |
| `username` | `string` | — |

**Returns:** `Task`


Asynchronously loads a `UserProfileDto` for the given `serverUrl` and `username` via `UserService.GetUserProfileAsync`, then, if a non-null profile is returned, marshals UI work to the `Dispatcher.UIThread` to display it in a [`ProfileWindow`](../Views/ProfileWindow.axaml.cs.md). If loading fails, it surfaces a system message using `ShowSystemMessage` and returns; if the profile is `null`, it exits without showing UI. It also computes whether the loaded profile belongs to the current user and passes that context as `isOwnProfile` when constructing the [`ProfileWindow`](../Views/ProfileWindow.axaml.cs.md).

#### Remarks
Encapsulates the end-to-end flow of fetching and presenting a user profile, centralizing error handling and UI-thread marshaling while keeping presentation details within [`ProfileWindow`](../Views/ProfileWindow.axaml.cs.md). It coordinates between `UserService` and the profile window to ensure the dialog reflects ownership context (own profile vs. others) and is only shown when a valid `_mainWindow` is available. The use of `Dispatcher.UIThread` ensures all UI interactions occur on the correct thread.

#### Notes
- If `_mainWindow` is null, the dialog is not shown, even if a profile is successfully loaded.
- Exceptions during the profile fetch are surfaced to the user via `ShowSystemMessage` and do not crash the UI.
- The ownership check uses a case-insensitive comparison to determine if the loaded profile belongs to the current user; this relies on normalization consistent with `UserService.GetCurrentUsername`.

---

### ShowPromptWindowAsync
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private async Task<string?> ShowPromptWindowAsync(string title, string message, string buttonText = "OK", bool isPassword = true)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `title` | `string` | — |
| `message` | `string` | — |
| `buttonText` | `string` | `"OK"` |
| `isPassword` | `bool` | `true` |

**Returns:** `Task<string?>`


Displays a small, modal password-entry prompt and returns the user-entered text as a `string?`, or `null` if the user cancels. It runs on the UI thread via `Dispatcher.UIThread` and encapsulates the window creation, layout, and event wiring so a caller can prompt for a password or passphrase with a single call, customizing the dialog title, message, and OK button text as needed.

#### Remarks

`ShowPromptWindowAsync` acts as a centralized UI helper that avoids duplicating the boilerplate needed to present a password/prompt dialog across the view model. It constructs a minimal dialog with a masked input and standard actions, ensuring consistent modality by owning the window over `_mainWindow` and invoking on the UI thread via `Dispatcher.UIThread`.

#### Notes

- The input is masked via `PasswordChar` regardless of the `isPassword` flag, so the watermark text may not reflect the actual input visibility.

---

### ShowSystemMessage
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private void ShowSystemMessage(string text)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `text` | `string` | — |

**Returns:** `void`


ShowSystemMessage takes a string text and posts a system message into the chat UI by marshaling the operation to the UI thread via `Avalonia.Threading.Dispatcher.UIThread.Post`. It builds the message with `CreateSystemMessage(text, Chat.CurrentChannelName, Chat.CurrentServerUrl)`, wraps it in a [`MessageViewModel`](MessageViewModel.cs.md), and adds it to `Chat.Messages`, ensuring thread-safe display of contextual system notifications in the current channel.

#### Remarks
- Encapsulates the UI-thread marshaling and the standard system-message construction in a single helper, so callers need not repeat boilerplate or risk updating `Chat.Messages` from a non-UI thread.
- By using `Chat.CurrentChannelName` and `Chat.CurrentServerUrl`, it guarantees system messages reflect the active channel and server context, centralizing the convention for system messages.

#### Notes
- The update is asynchronous; `Dispatcher.UIThread.Post` schedules the work on the UI thread, so the message may appear after the current UI work item.

---

### WireCommandHandlerEvents
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private void WireCommandHandlerEvents()
```

**Returns:** `void`


Subscribes to the command dispatcher exposed by `_commandHandler` and translates user commands into server actions. It guards each operation with the current server context (via `GetCurrentServerUrl()`), returning early when there is no valid server URL, and delegates work to the appropriate services: `UserService` for status/profile updates and `ChannelService` for channel actions like joining, leaving, and topic changes. In the join flow, it handles optional channel encryption by inspecting `ChannelCryptoDto` and prompting for a passphrase when needed, then applies the resulting history to the corresponding channel view in the UI via the `Sidebar` and `Chat` structures. The method wires handlers for `OnSetStatus`, `OnJoinChannel`, `OnLeaveChannel`, `OnListUsers`, and `OnSetTopic` to ensure user commands mutate server state and reflect updates in the UI.

#### Remarks
This function centralizes all command-to-server orchestration in one place, decoupling the UI (command surface) from the services that mutate server state. By encapsulating the event wiring here, it keeps the lifecycle and side effects of user commands consistent across status updates, channel management, and topic changes, while ensuring the UI layer (`Sidebar`/`Chat`) stays in sync with server state.

#### Notes
- Wrong passphrase handling: when a channel is encrypted and the provided passphrase is incorrect, the code resets the password and updates the prompt message to ask the user to retry, looping until success or cancellation.
- User flow with encryption prompts: if the channel requires a key and the user does not provide one, the code presents a unlock prompt and aborts the join if no password is supplied, preventing an incomplete or insecure join.

---

### WireConnectionServiceEvents
> **File:** `src/Decho/ViewModels/MainWindowViewModel.cs`  
> **Kind:** method

```csharp
private void WireConnectionServiceEvents()
```

**Returns:** `void`


Wires the event flow from `ConnectionService` to the UI by constructing a [`ServerViewModel`](ServerViewModel.cs.md) for each added server, wiring up per-server actions (e.g., `ConnectRequested`, `DisconnectRequested`, `RemoveRequested`, `CreateChannelRequested`, `DeleteChannelRequested`, `ProfileRequested`), and inserting the server into the `Sidebar`. It also handles server removals, state changes, and incoming messages by dispatching updates to the Avalonia UI thread and updating the chat state accordingly. Default channel selection is applied when a server is added by preferring the channel named `HubConstants.DefaultChannel`, then a public channel, and finally the first available channel, after which the new server's `SelectedChannel` is set accordingly. This method centralizes the bridging logic between the connection layer and the view-model layer, ensuring UI consistency as servers come and go and messages arrive.

#### Remarks
Centralizes the glue between server lifecycle events and the view-model layer, so `MainWindowViewModel` remains focused on high-level orchestration. It ensures that server additions render immediately in the `Sidebar`, per-server actions are wired to the correct [`ServerViewModel`](ServerViewModel.cs.md), and message delivery updates the active channel and unread counts as needed. All UI updates are marshaled to the UI thread via `Dispatcher.UIThread.Post`, guarding against cross-thread access and preserving responsiveness during server churn.

---