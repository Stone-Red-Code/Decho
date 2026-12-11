# ChatViewModel

> **File:** `src/Decho/ViewModels/ChatViewModel.cs`  
> **Kind:** class

```csharp
public sealed class ChatViewModel : ViewModelBase
```


ChatViewModel is the primary MVVM wrapper for the chat UI. It maintains the current channel's messages (`Messages`) and the roster of online users (`OnlineUsers`), exposes channel metadata (`ChannelTitle`, `ChannelTopic`, `HasTopic`), and coordinates user actions through `ToggleUsersPanelCommand` and the embedded [`MessageComposerViewModel`](MessageComposerViewModel.cs.md) (`Composer`). It updates its state when the channel changes via `SetChannel`, refreshes online presence with `SetOnlineUsers`, `AddOnlineUser`, and `RemoveOnlineUser`, and carries server context through `CurrentServerUrl` to ensure the UI reflects the correct server.

## Remarks

By design, `ChatViewModel` isolates the UI concerns for a chat channel from the domain models, acting as the glue between messages, user presence, and the composer. It listens to `OnlineUsers.CollectionChanged` and raises `PropertyChanged` for `ShowOnlineUsers` to keep the panel visibility in sync with the roster. The class coordinates with [`MessageComposerViewModel`](MessageComposerViewModel.cs.md) to reflect server context and connectivity, so drafting and sending messages stay consistent across channel switches.

## Notes

- Channel-switching semantics: When `SetChannel` is invoked with a null channel, the view model clears `Messages`, resets `ChannelTitle` to "Select a channel", clears `ChannelTopic` and `HasTopic`, clears `CurrentChannelName` and `CurrentServerUrl`, clears `OnlineUsers`, resets `OnlineUserCount`, and resets the composer server context.
- ShowOnlineUsers visibility logic: The getter returns `field` only if `OnlineUsers.Count > 0`; otherwise it returns false. This means the online panel's visibility is effectively tied to whether there are online users; the `CollectionChanged` event triggers a re-evaluation via `ShowOnlineUsers` notifications.