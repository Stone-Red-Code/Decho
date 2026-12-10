# Repo Map — Stone-Red-Code/Decho

> Deterministic structural map generated for AI agents. Read this file for
> orientation, query [`symbol-graph.json`](symbol-graph.json) for exact
> dependencies, and open the linked per-file docs for behaviour — instead of
> scanning the source tree.

Commit `931bb385483cdec1ad7c1838867c050f8fad1628` · 65 symbols · 62 files · 164 dependency edges

## Subsystems

*Structural clusters detected from the dependency graph — groups of symbols more densely wired to each other than to the rest of the codebase.*

### src/Decho/Services · App

10 symbols across 10 files. Key symbols (by connectivity):

- [`App`](../Code/src/Decho/App.axaml.cs.md) (class) — `src/Decho/App.axaml.cs`
- [`IAvatarService`](../Code/src/Decho/Services/IAvatarService.cs.md) (interface) — `src/Decho/Services/IAvatarService.cs`
- [`IClipboardAttachmentReader`](../Code/src/Decho/Services/IClipboardAttachmentReader.cs.md) (interface) — `src/Decho/Services/IClipboardAttachmentReader.cs`
- [`IReadPositionStore`](../Code/src/Decho/Services/IReadPositionStore.cs.md) (interface) — `src/Decho/Services/IReadPositionStore.cs`
- [`ClipboardAttachmentReader`](../Code/src/Decho/Services/ClipboardAttachmentReader.cs.md) (class) — `src/Decho/Services/ClipboardAttachmentReader.cs`
- [`OsNotificationService`](../Code/src/Decho/Services/OsNotificationService.cs.md) (class) — `src/Decho/Services/OsNotificationService.cs`
- [`ReadPositionStore`](../Code/src/Decho/Services/ReadPositionStore.cs.md) (class) — `src/Decho/Services/ReadPositionStore.cs`
- [`MainWindow`](../Code/src/Decho/Views/MainWindow.axaml.cs.md) (class) — `src/Decho/Views/MainWindow.axaml.cs`
- *…and 2 more (see symbol-graph.json)*

### src/Decho/Services · ConnectionService

10 symbols across 10 files. Key symbols (by connectivity):

- [`ConnectionService`](../Code/src/Decho/Services/ConnectionService.cs.md) (class) — `src/Decho/Services/ConnectionService.cs`
- [`ServerConnection`](../Code/src/Decho/Services/ServerConnection.cs.md) (class) — `src/Decho/Services/ServerConnection.cs`
- [`IConnectionStore`](../Code/src/Decho/Services/IConnectionStore.cs.md) (interface) — `src/Decho/Services/IConnectionStore.cs`
- [`CryptoService`](../Code/src/Decho/Services/CryptoService.cs.md) (class) — `src/Decho/Services/CryptoService.cs`
- [`AttachmentService`](../Code/src/Decho/Services/AttachmentService.cs.md) (class) — `src/Decho/Services/AttachmentService.cs`
- [`ICryptoService`](../Code/src/Decho/Services/ICryptoService.cs.md) (interface) — `src/Decho/Services/ICryptoService.cs`
- [`ConnectionStore`](../Code/src/Decho/Services/ConnectionStore.cs.md) (class) — `src/Decho/Services/ConnectionStore.cs`
- [`ConfigPersistenceService`](../Code/src/Decho/Services/ConfigPersistenceService.cs.md) (class) — `src/Decho/Services/ConfigPersistenceService.cs`
- *…and 2 more (see symbol-graph.json)*

### src/Decho/ViewModels · ChannelViewModel

10 symbols across 10 files. Key symbols (by connectivity):

- [`ChannelViewModel`](../Code/src/Decho/ViewModels/ChannelViewModel.cs.md) (class) — `src/Decho/ViewModels/ChannelViewModel.cs`
- [`ViewModelBase`](../Code/src/Decho/ViewModels/ViewModelBase.cs.md) (class) — `src/Decho/ViewModels/ViewModelBase.cs`
- [`MessageViewModel`](../Code/src/Decho/ViewModels/MessageViewModel.cs.md) (class) — `src/Decho/ViewModels/MessageViewModel.cs`
- [`MessageItemView`](../Code/src/Decho/Views/MessageItemView.axaml.cs.md) (class) — `src/Decho/Views/MessageItemView.axaml.cs`
- [`ChatViewModel`](../Code/src/Decho/ViewModels/ChatViewModel.cs.md) (class) — `src/Decho/ViewModels/ChatViewModel.cs`
- [`ServerViewModel`](../Code/src/Decho/ViewModels/ServerViewModel.cs.md) (class) — `src/Decho/ViewModels/ServerViewModel.cs`
- [`SidebarViewModel`](../Code/src/Decho/ViewModels/SidebarViewModel.cs.md) (class) — `src/Decho/ViewModels/SidebarViewModel.cs`
- [`MessageListView`](../Code/src/Decho/Views/MessageListView.axaml.cs.md) (class) — `src/Decho/Views/MessageListView.axaml.cs`
- *…and 2 more (see symbol-graph.json)*

### src/Decho/Views

10 symbols across 10 files. Key symbols (by connectivity):

- [`MainWindowViewModel`](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md) (class) — `src/Decho/ViewModels/MainWindowViewModel.cs`
- [`InviteService`](../Code/src/Decho/Services/InviteService.cs.md) (class) — `src/Decho/Services/InviteService.cs`
- [`UserViewModel`](../Code/src/Decho/ViewModels/UserViewModel.cs.md) (class) — `src/Decho/ViewModels/UserViewModel.cs`
- [`IInviteService`](../Code/src/Decho/Services/IInviteService.cs.md) (interface) — `src/Decho/Services/IInviteService.cs`
- [`OnlineUsersView`](../Code/src/Decho/Views/OnlineUsersView.axaml.cs.md) (class) — `src/Decho/Views/OnlineUsersView.axaml.cs`
- [`ConnectDialogWindow`](../Code/src/Decho/Views/ConnectDialogWindow.axaml.cs.md) (class) — `src/Decho/Views/ConnectDialogWindow.axaml.cs`
- [`CreateChannelWindow`](../Code/src/Decho/Views/CreateChannelWindow.axaml.cs.md) (class) — `src/Decho/Views/CreateChannelWindow.axaml.cs`
- [`ViewExtensions`](../Code/src/Decho/Views/ViewExtensions.cs.md) (class) — `src/Decho/Views/ViewExtensions.cs`
- *…and 2 more (see symbol-graph.json)*

### src/Decho/Services · UserService

6 symbols across 6 files. Key symbols (by connectivity):

- [`UserService`](../Code/src/Decho/Services/UserService.cs.md) (class) — `src/Decho/Services/UserService.cs`
- [`IUserService`](../Code/src/Decho/Services/IUserService.cs.md) (interface) — `src/Decho/Services/IUserService.cs`
- [`ProfileWindow`](../Code/src/Decho/Views/ProfileWindow.axaml.cs.md) (class) — `src/Decho/Views/ProfileWindow.axaml.cs`
- [`EditProfileWindow`](../Code/src/Decho/Views/EditProfileWindow.axaml.cs.md) (class) — `src/Decho/Views/EditProfileWindow.axaml.cs`
- [`AvatarImageProcessor`](../Code/src/Decho/Services/AvatarImageProcessor.cs.md) (class) — `src/Decho/Services/AvatarImageProcessor.cs`
- [`ImageViewerWindow`](../Code/src/Decho/Views/ImageViewerWindow.axaml.cs.md) (class) — `src/Decho/Views/ImageViewerWindow.axaml.cs`

### src/Decho/ViewModels · MessageComposerViewModel

6 symbols across 6 files. Key symbols (by connectivity):

- [`MessageComposerViewModel`](../Code/src/Decho/ViewModels/MessageComposerViewModel.cs.md) (class) — `src/Decho/ViewModels/MessageComposerViewModel.cs`
- [`AutocompleteController`](../Code/src/Decho/ViewModels/AutocompleteController.cs.md) (class) — `src/Decho/ViewModels/AutocompleteController.cs`
- [`MessageComposerView`](../Code/src/Decho/Views/MessageComposerView.axaml.cs.md) (class) — `src/Decho/Views/MessageComposerView.axaml.cs`
- [`StagedFile`](../Code/src/Decho/Models/StagedFile.cs.md) (record) — `src/Decho/Models/StagedFile.cs`
- [`PastedImageStore`](../Code/src/Decho/Services/PastedImageStore.cs.md) (class) — `src/Decho/Services/PastedImageStore.cs`
- [`AutocompleteProvider`](../Code/src/Decho/ViewModels/AutocompleteProvider.cs.md) (class) — `src/Decho/ViewModels/AutocompleteProvider.cs`

### src/Decho/Services · ChannelService

5 symbols across 5 files. Key symbols (by connectivity):

- [`ChannelService`](../Code/src/Decho/Services/ChannelService.cs.md) (class) — `src/Decho/Services/ChannelService.cs`
- [`MessageModel`](../Code/src/Decho/Models/MessageModel.cs.md) (class) — `src/Decho/Models/MessageModel.cs`
- [`IChannelService`](../Code/src/Decho/Services/IChannelService.cs.md) (interface) — `src/Decho/Services/IChannelService.cs`
- [`UserModel`](../Code/src/Decho/Models/UserModel.cs.md) (class) — `src/Decho/Models/UserModel.cs`
- [`ChannelJoinResult`](../Code/src/Decho/Services/ConnectionService.cs.md) (class) — `src/Decho/Services/ConnectionService.cs`

### src/Decho/Models

3 symbols across 3 files. Key symbols (by connectivity):

- [`ChannelModel`](../Code/src/Decho/Models/ChannelModel.cs.md) (class) — `src/Decho/Models/ChannelModel.cs`
- [`ServerModel`](../Code/src/Decho/Models/ServerModel.cs.md) (class) — `src/Decho/Models/ServerModel.cs`
- [`IConnectionService`](../Code/src/Decho/Services/IConnectionService.cs.md) (interface) — `src/Decho/Services/IConnectionService.cs`

### src/Decho/Services · AvatarService

3 symbols across 2 files. Key symbols (by connectivity):

- [`AvatarService`](../Code/src/Decho/Services/AvatarService.cs.md) (class) — `src/Decho/Services/AvatarService.cs`
- [`AvatarAsciiDecoder`](../Code/src/Decho/Services/AvatarAsciiDecoder.cs.md) (class) — `src/Decho/Services/AvatarAsciiDecoder.cs`
- [`DecodedAvatar`](../Code/src/Decho/Services/AvatarAsciiDecoder.cs.md) (record) — `src/Decho/Services/AvatarAsciiDecoder.cs`

### src/Decho/Converters

2 symbols across 1 files. Key symbols (by connectivity):

- [`BoolToOpacityConverter`](../Code/src/Decho/Converters/StringConverters.cs.md) (class) — `src/Decho/Converters/StringConverters.cs`
- [`StringConverters`](../Code/src/Decho/Converters/StringConverters.cs.md) (class) — `src/Decho/Converters/StringConverters.cs`

## Most connected symbols

The load-bearing symbols — changes here have the widest blast radius.

| Symbol | Kind | Used by | Uses | File |
|---|---|---|---|---|
| [`MainWindowViewModel`](../Code/src/Decho/ViewModels/MainWindowViewModel.cs.md) | class | 4 | 26 | `src/Decho/ViewModels/MainWindowViewModel.cs` |
| [`App`](../Code/src/Decho/App.axaml.cs.md) | class | 2 | 20 | `src/Decho/App.axaml.cs` |
| [`ConnectionService`](../Code/src/Decho/Services/ConnectionService.cs.md) | class | 3 | 18 | `src/Decho/Services/ConnectionService.cs` |
| [`ChannelService`](../Code/src/Decho/Services/ChannelService.cs.md) | class | 4 | 8 | `src/Decho/Services/ChannelService.cs` |
| [`MessageModel`](../Code/src/Decho/Models/MessageModel.cs.md) | class | 10 | 1 | `src/Decho/Models/MessageModel.cs` |
| [`ServerConnection`](../Code/src/Decho/Services/ServerConnection.cs.md) | class | 9 | 2 | `src/Decho/Services/ServerConnection.cs` |
| [`IConnectionStore`](../Code/src/Decho/Services/IConnectionStore.cs.md) | interface | 9 | 1 | `src/Decho/Services/IConnectionStore.cs` |
| [`ChannelViewModel`](../Code/src/Decho/ViewModels/ChannelViewModel.cs.md) | class | 6 | 4 | `src/Decho/ViewModels/ChannelViewModel.cs` |
| [`ViewModelBase`](../Code/src/Decho/ViewModels/ViewModelBase.cs.md) | class | 10 | 0 | `src/Decho/ViewModels/ViewModelBase.cs` |
| [`MessageComposerViewModel`](../Code/src/Decho/ViewModels/MessageComposerViewModel.cs.md) | class | 2 | 7 | `src/Decho/ViewModels/MessageComposerViewModel.cs` |

*Regenerated on every full documentation run; see [README](README.md) for how to use this pack.*