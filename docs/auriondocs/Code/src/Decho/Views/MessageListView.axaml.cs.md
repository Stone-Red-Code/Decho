# MessageListView

> **File:** `src/Decho/Views/MessageListView.axaml.cs`  
> **Kind:** class

```csharp
public partial class MessageListView : UserControl
```


MessageListView renders the channel's messages in a scrollable list and exposes programmatic helpers to jump to a specific message and optionally highlight or reveal it. Developers use `ScrollToMessage` to bring a particular message into focus (with a transient highlight) or `RevealMessage` to scroll to a message without highlighting, such as when navigating from a search result or notification.

## Remarks
MessageListView wires itself to a [`ChatViewModel`](../ViewModels/ChatViewModel.cs.md) via `DataContext` and subscribes to the `Messages` collection to stay synchronized with new messages and load-more events. It locates the on-screen item corresponding to a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) by traversing the visual tree with `FindItemY` and then adjusts the `ScrollViewer` offset to bring that message into view. Highlighting is implemented by toggling `IsHighlighted` on the target [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) and scheduling a delayed cancellation via a `CancellationTokenSource`, ensuring the highlight fades after a short period. When the bound view model changes, the control detaches its prior listeners and attaches to the new one's events to avoid leaks.

## Notes
- The navigation helpers gracefully no-op if prerequisites are missing (e.g., `_chat` is null, the target message cannot be found, or the `ScrollViewer` named `MessageScrollViewer` is absent).
- The implementation relies on UI-thread dispatch to update visual state and scrolling; callers should not assume synchronous layout results. If a rapid sequence of highlights or scrolls occurs, the underlying `CancellationTokenSource` may cancel previous highlights to keep visuals consistent.
