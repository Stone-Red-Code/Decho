# MVVM architecture

> Unifies the view models and base infrastructure to support reactive UI and data binding across the app.

*Figure: How MVVM architecture works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
sequenceDiagram
participant MessageItemView
participant MainWindowViewModel
participant ChatViewModel
participant ChannelViewModel
participant MessageViewModel
participant MessageModel
participant MessageComposerViewModel
participant AutocompleteController
participant AutocompleteProvider
participant UserViewModel
participant SidebarViewModel
participant ServerViewModel
participant ServerModel
participant ChannelModel

MessageItemView->>MainWindowViewModel: "bind to MainWindowViewModel"
MainWindowViewModel->>ChatViewModel: "create ChatViewModel"
ChatViewModel->>ChannelViewModel: "request ChannelViewModel"
ChannelViewModel->>ChannelModel: "load ChannelModel"
ChannelViewModel->>MessageModel: "access MessageModel"
ChannelViewModel->>MessageViewModel: "create MessageViewModel(MessageModel)"
MessageViewModel->>MessageModel: "wrap MessageModel"
ChatViewModel->>MessageComposerViewModel: "create MessageComposerViewModel"
MessageComposerViewModel->>AutocompleteController: "initialize AutocompleteController"
AutocompleteController->>AutocompleteProvider: "load AutocompleteProvider(s)"
AutocompleteProvider-->>AutocompleteController: "provide items"
AutocompleteController-->>MessageComposerViewModel: "register providers"
MessageComposerViewModel->>UserViewModel: "resolve UserViewModel"
UserViewModel-->>MessageComposerViewModel: "user data"
MessageItemView->>ChannelViewModel: "query for message context"
ChannelViewModel-->>MessageItemView: "provide MessageViewModel"
MainWindowViewModel->>SidebarViewModel: "create SidebarViewModel"
SidebarViewModel->>ServerViewModel: "get ServerViewModel"
ServerViewModel->>ServerModel: "load ServerModel"
ServerModel->>ChannelModel: "contains ChannelModel"
ChannelModel-->>ServerModel: "channels collection"
MainWindowViewModel-->>MessageItemView: "bound"
```

This guide describes the view-model layer that implements MVVM for the chat UI: a single ReactiveObject-derived base class and a set of concrete view models that expose observable collections, commands, and events for the views to bind to. Read this to understand which view model owns which state, how input (composer + autocomplete) and message presentation are separated, and where cross-cutting behaviors (change notification, selection propagation, unread/read tracking) are centralized.

## ViewModelBase.cs
Base class for all view models in the MVVM pattern.

ViewModelBase is the single ReactiveObject-derived foundation every concrete view model in this topic inherits from; by exposing reactive change-notification behavior it removes boilerplate from derived types and makes properties, commands, and collections participate in ReactiveUI bindings. Because all other view models extend [ViewModelBase](../Code/src/Decho/ViewModels/ViewModelBase.cs.md), cross-cutting concerns like validation, error handling, or test hooks can be applied at one place and those behaviors automatically flow to the consumers: [AutocompleteController](../Code/src/Decho/ViewModels/AutocompleteController.cs.md), [ChannelViewModel](../Code/src/Decho/ViewModels/ChannelViewModel.cs.md), [ChatViewModel](../Code/src/Decho/ViewModels/ChatViewModel.cs.md), [MainWindowViewModel](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md), [MessageComposerViewModel](../Code/src/Decho/ViewModels/MessageComposerViewModel.cs.md), [MessageViewModel](../Code/src/Decho/ViewModels/MessageViewModel.cs.md), [ServerViewModel](../Code/src/Decho/ViewModels/ServerViewModel.cs.md), [SidebarViewModel](../Code/src/Decho/ViewModels/SidebarViewModel.cs.md), and [UserViewModel](../Code/src/Decho/ViewModels/UserViewModel.cs.md).

## MainWindowViewModel.cs
Main application window view model.

MainWindowViewModel is the application-level orchestrator: it exposes top-level commands (e.g. AddServerCommand), host-scoped services/properties (ChannelService, ConnectionService, InviteService, UserService), and child view-models such as the global [SidebarViewModel](../Code/src/Decho/ViewModels/SidebarViewModel.cs.md) and the active [ChatViewModel](../Code/src/Decho/ViewModels/ChatViewModel.cs.md). The class implements many lifecycle and interaction handlers (ConnectAndSaveAsync, AutoConnectSavedServer, HandleSendRequested, HandleServerConnectRequested, DeleteMessageAsync, RefreshOnlineUsersAsync, etc.) and wires command and connection events so UI-driven requests are converted into application actions. In practice MainWindowViewModel delegates per-channel presentation to [ChannelViewModel](../Code/src/Decho/ViewModels/ChannelViewModel.cs.md) and per-message presentation to [MessageViewModel](../Code/src/Decho/ViewModels/MessageViewModel.cs.md), and it is the VM that views such as [MessageItemView](../Code/src/Decho/Views/MessageItemView.axaml.cs.md) can reach back to when they need to invoke higher-level behavior.

## ChatViewModel.cs
ViewModel for chat interactions.

[ChatViewModel](../Code/src/Decho/ViewModels/ChatViewModel.cs.md) is the UI-facing controller for a single chat panel: it holds the current channel's message collection (`Messages`), the online roster (`OnlineUsers`), and derived metadata like `ChannelTitle`, `ChannelTopic`, and `HasTopic`. It coordinates the embedded [MessageComposerViewModel](../Code/src/Decho/ViewModels/MessageComposerViewModel.cs.md) via the `Composer` property, exposes UI commands (e.g. `ToggleUsersPanelCommand`), and provides methods to switch channels (`SetChannel`) and manage presence (`SetOnlineUsers`, `AddOnlineUser`, `RemoveOnlineUser`). The view model responds to collection changes (it listens to `OnlineUsers.CollectionChanged`) and raises property changes that the UI consumes; it is created and managed by [MainWindowViewModel](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md) when the user navigates between channels.

## ChannelViewModel.cs
ViewModel for a channel's UI.

[ChannelViewModel](../Code/src/Decho/ViewModels/ChannelViewModel.cs.md) adapts channel data into view-friendly properties and a `Messages` collection composed of [MessageViewModel](../Code/src/Decho/ViewModels/MessageViewModel.cs.md) instances. It watches its `Messages.CollectionChanged` to recompute grouping (`UpdateMessageGrouping`) so the UI can render compact message groups, and exposes channel metadata (`Name`, `Topic`) along with presentation flags (`IsPublic`, `IsProtected`, `IsSystem` and icon hints). It also encapsulates unread/mention handling (`UnreadCount`, `MentionCount`, `PlaceUnreadMarker`, `ClearUnreadMarker`, `MarkAllRead`, `LastReadMessageId`) so read position and badge rendering are consistently derived for the sidebar and the chat list. The type is consumed by [ChatViewModel](../Code/src/Decho/ViewModels/ChatViewModel.cs.md), [MainWindowViewModel](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md), [ServerViewModel](../Code/src/Decho/ViewModels/ServerViewModel.cs.md), [SidebarViewModel](../Code/src/Decho/ViewModels/SidebarViewModel.cs.md), and UI elements like [MessageItemView](../Code/src/Decho/Views/MessageItemView.axaml.cs.md).

## ServerViewModel.cs
ViewModel for server data and state.

[ServerViewModel](../Code/src/Decho/ViewModels/ServerViewModel.cs.md) is the UI adapter for a server: it exposes the server's `Channels` as `ChannelViewModel` instances and raises request events/commands for lifecycle operations (ConnectRequested, DisconnectRequested, CreateChannelRequested, DeleteChannelRequested, RemoveRequested, ProfileRequested). The view model surfaces connection-derived visuals (`ConnectionStatusText`, `ConnectionStatusColor`, `ShowConnectionControls`) and explicitly raises property change notifications for dependent visuals so bindings stay in sync. Consumers like [MainWindowViewModel](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md) and [SidebarViewModel](../Code/src/Decho/ViewModels/SidebarViewModel.cs.md) subscribe to its events/commands to perform long-running work; the writer notes that the add/remove pattern for request events uses Delegate.Combine/Remove, so callers should be careful about multi-threaded subscriptions.

## SidebarViewModel.cs
ViewModel for the sidebar navigation.

[SidebarViewModel](../Code/src/Decho/ViewModels/SidebarViewModel.cs.md) centralizes the left-hand navigation state: it exposes the `Servers` collection and a global `SelectedChannel` that represents the UI-wide choice. Setting `SelectedChannel` propagates that selection to each contained [ServerViewModel](../Code/src/Decho/ViewModels/ServerViewModel.cs.md) (a server that contains the channel will have its `SelectedChannel` set; other servers will be cleared), and `RemoveServer` ensures the global selection is cleared when the removed server owned it. The helper `GetServer` provides case-insensitive lookup by server URL. This VM simplifies synchronization so [MainWindowViewModel](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md) and views can bind to one selection source instead of reconciling per-server state manually.

## MessageComposerViewModel.cs
ViewModel for composing messages.

[MessageComposerViewModel](../Code/src/Decho/ViewModels/MessageComposerViewModel.cs.md) manages the draft text, staged attachments (`StagedFiles`), optional reply context (`ReplyTarget`/`ReplySummary`), and the `SendCommand` that performs message submission. It derives `IsEditable` from `IsConnected` and `IsReadOnly` so bindings can enable/disable editing appropriately, and its `SendCommand`'s can-execute logic depends on the presence of `Draft` or `StagedFiles` plus the editable state. For user convenience it wires an [AutocompleteController](../Code/src/Decho/ViewModels/AutocompleteController.cs.md) composed of two providers (for `@` and `#`) backed by online users and channel names; the composer therefore delegates suggestion generation to the controller rather than handling filters itself. The composer is embedded in [ChatViewModel](../Code/src/Decho/ViewModels/ChatViewModel.cs.md) so channel switches update server context and editing availability consistently.

## MessageViewModel.cs
ViewModel for a single message.

[MessageViewModel](../Code/src/Decho/ViewModels/MessageViewModel.cs.md) wraps a message DTO and exposes all UI-facing presentation: author info, formatted content (`DisplayContent`), attachment/embedding data, and localized timestamp strings (`ShortTimeText`, `TimeText`). It contains the grouping and unread-marker logic used by the message list (properties such as `ShowUnreadMarker`, `FollowsPreviousMessage`, `IsGroupContinuation`) and implements a windowed grouping rule (7-minute threshold via `CanFollow`) so consecutive messages from the same author are visually compacted. Consumers like [ChannelViewModel](../Code/src/Decho/ViewModels/ChannelViewModel.cs.md), [ChatViewModel](../Code/src/Decho/ViewModels/ChatViewModel.cs.md), [MainWindowViewModel](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md), [MessageComposerViewModel](../Code/src/Decho/ViewModels/MessageComposerViewModel.cs.md), and the view [MessageItemView](../Code/src/Decho/Views/MessageItemView.axaml.cs.md) bind to the view model for rendering and interaction decisions; note that `AuthorColor` may be null and callers should handle that.

## AutocompleteController.cs
Orchestrates autocomplete providers for user input.

[AutocompleteController](../Code/src/Decho/ViewModels/AutocompleteController.cs.md) is the reactive controller that manages the autocomplete popup state for editors: constructed with a sequence of [AutocompleteProvider](../Code/src/Decho/ViewModels/AutocompleteProvider.cs.md) instances, it uses a `TriggerPattern` to detect trigger characters and exposes an `Update` entrypoint that, given the current text and caret position, selects the active provider, computes the filter term, applies the provider's `ItemsSource`, `Filter`, and `MaxResults` to populate `FilteredItems`, and toggles `ShowPopup`. If no provider applies or no trigger is present it calls `Reset` to clear the popup. The [MessageComposerViewModel](../Code/src/Decho/ViewModels/MessageComposerViewModel.cs.md) delegates suggestion decisions and popup state to this controller rather than implementing filtering itself.

## AutocompleteProvider.cs
Defines a provider for autocomplete items.

[AutocompleteProvider](../Code/src/Decho/ViewModels/AutocompleteProvider.cs.md) is an immutable descriptor: it declares the `Trigger` character, an `ItemsSource` function that yields candidates, an `insertPrefix` used when inserting a chosen item, and `MaxResults`. It exposes a built-in `Filter` (case-insensitive starts-with) and a `FormatInsertion` that combines the prefix, the item, and a trailing space. The type is intentionally immutable and UI-agnostic so the same provider instances can be shared by [AutocompleteController](../Code/src/Decho/ViewModels/AutocompleteController.cs.md) and composed into the [MessageComposerViewModel](../Code/src/Decho/ViewModels/MessageComposerViewModel.cs.md) autocomplete stack.

## UserViewModel.cs
`UserViewModel` collaborates directly with `ChatViewModel` and other members of this topic (4 dependency links).

[UserViewModel](../Code/src/Decho/ViewModels/UserViewModel.cs.md) adapts a presence DTO into UI-facing properties: identity, `FullName`/`DisplayName`, `Status`, and color information (`DisplayColor`, `StatusColor`, `StatusText`). When `Status` changes it raises property-change notifications for `Status`, `StatusColor`, and `StatusText` so bound visuals update atomically. The view model is used by [ChatViewModel](../Code/src/Decho/ViewModels/ChatViewModel.cs.md), [MainWindowViewModel](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md), and [MessageComposerViewModel](../Code/src/Decho/ViewModels/MessageComposerViewModel.cs.md) to render online rosters, presence indicators, and autocomplete entries.

## MessageItemView.axaml.cs
`MessageItemView` collaborates directly with `ChannelViewModel` and other members of this topic (4 dependency links).

[MessageItemView](../Code/src/Decho/Views/MessageItemView.axaml.cs.md) is the view control that renders a single message in the list: it parses content using compiled regexes (`MentionRegex`, `ChannelRegex`, `UrlRegex`) to build inlines for mentions, channel links, and URLs, coordinates media loading and attachment download handlers, and surfaces interactions (copying text, opening profiles, jumping to replies, context-menu actions). The control binds its DataContext to a message view model and calls back into higher-level VMs as needed (it depends on [MessageViewModel](../Code/src/Decho/ViewModels/MessageViewModel.cs.md), and interacts with [ChannelViewModel](../Code/src/Decho/ViewModels/ChannelViewModel.cs.md), [MainWindowViewModel](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md), and [ServerViewModel](../Code/src/Decho/ViewModels/ServerViewModel.cs.md) to resolve server context, navigate, or perform message-level operations).

How the pieces fit

ViewModelBase provides the ReactiveUI plumbing that every other view model relies on. Concrete VMs split responsibilities: [ServerViewModel] and [SidebarViewModel] manage navigation and server lifecycle; [ChannelViewModel] holds per-channel presentation and unread/read state; [MessageViewModel] encapsulates single-message presentation and grouping; [ChatViewModel] composes messages, online users, and the embedded [MessageComposerViewModel] which in turn delegates autocomplete behavior to [AutocompleteController] and immutable [AutocompleteProvider]s. Views like [MessageItemView] consume the message VMs and call back into [MainWindowViewModel] for app-level operations, so runtime flow is a clear top-down delegation of heavy work with reactive upward notification for UI updates.

---
*Covers 12 of 15 source files identified for this topic.*

*Synthesised by AurionDocs on 2026-12-07 23:22:22 UTC*
