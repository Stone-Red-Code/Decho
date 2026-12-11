# ChannelViewModel

> **File:** `src/Decho/ViewModels/ChannelViewModel.cs`  
> **Kind:** class

```csharp
public sealed class ChannelViewModel : ViewModelBase
```


ChannelViewModel acts as the MVVM wrapper around a [`ChannelModel`](../Models/ChannelModel.cs.md) for the channel UI, converting the channel data into view-friendly properties and coordinating message presentation. It constructs a `Messages` collection by wrapping each [`MessageModel`](../Models/MessageModel.cs.md) in a [`MessageViewModel`](MessageViewModel.cs.md), subscribes to `Messages.CollectionChanged` to re-run `UpdateMessageGrouping`, and exposes channel metadata such as `Name` and `Topic`. It also provides derived flags that drive UI chrome: `IsPublic`, `IsProtected`, `IsSystem`, and icon hints like `ShowLockIcon`, `ShowUnlockIcon`, `ShowServerIcon`, and `ShowHashtagIcon`. It manages per-channel unread and mention state via `UnreadCount` and `MentionCount`, from which `HasUnread`, `HasMentions`, `BadgeColor`, and `BadgeText` are derived for consistent badge rendering. It handles read markers with `LastReadMessageId`, `PlaceUnreadMarker`, `ClearUnreadMarker`, and `MarkAllRead`, enabling the UI to highlight the unread position and persist read progress.