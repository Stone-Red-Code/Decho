# MessageViewModel

> **File:** `src/Decho/ViewModels/MessageViewModel.cs`  
> **Kind:** class

```csharp
public sealed class MessageViewModel(MessageModel model) : ViewModelBase
```


MessageViewModel is a view-model wrapper around a [`MessageModel`](../Models/MessageModel.cs.md) that formats and exposes all UI-facing aspects of a chat message, such as author info, content rendering (including action messages), attachments/embeds, and timestamp strings. It also contains logic for message grouping and unread markers to support compact chat streams.

## Remarks
MessageViewModel centralizes the presentation concerns for a single message, translating raw model data into the pieces the UI binds to (e.g. `DisplayContent`, `ShortTimeText`, `TimeText`, and grouping state). It coordinates with [`ViewModelBase`](ViewModelBase.cs.md)-driven change notifications to keep the UI in sync as properties like `ShowUnreadMarker`, `FollowsPreviousMessage`, and `IsGroupContinuation` evolve during scrolling and rendering. The grouping logic, driven by the `CanFollow` method and the 7-minute window, determines when a message should be visually grouped with its predecessor, which helps reduce banner chrome for consecutive messages from the same author.

## Notes
- Be aware that `AuthorColor` may be `null` if the underlying `NicknameColor` cannot be parsed; UI bindings should gracefully handle a missing brush.
- Time-related properties use local time conversions (`ToLocalTime`); ensure any external time data aligns with your app’s desired time-zone expectations to avoid confusion across clients.
