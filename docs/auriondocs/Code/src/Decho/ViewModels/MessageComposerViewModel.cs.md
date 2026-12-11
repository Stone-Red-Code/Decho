# MessageComposerViewModel

> **File:** `src/Decho/ViewModels/MessageComposerViewModel.cs`  
> **Kind:** class

```csharp
public sealed class MessageComposerViewModel : ViewModelBase
```


MessageComposerViewModel coordinates the UI for composing messages by managing the draft text, staged attachments, and optional reply context, while exposing send behavior and autocomplete integration for mentions and channels. The UI binds to `IsEditable` to determine whether editing is allowed and to `SendCommand` to trigger sending.

## Remarks

It acts as the orchestrator that glues together data sources and UI. Its autocomplete system is composed of two providers triggered by `@` and `#`, sourcing data from `_onlineUsers` and `_channelNames` via [`AutocompleteController`](AutocompleteController.cs.md). The `SendCommand` uses a can-execute predicate based on the current `Draft`, whether there are `StagedFiles`, and whether the view model is not read-only, ensuring the send action is enabled only when there is content to send and the UI is writable. `ReplyTarget` and `ReplySummary` provide context for replying to another message, with `HasReplyTarget` reflecting whether a target exists. Public collections like `StagedFiles` and the `StagedFilesSummary` enable the view to render attachments and their previews.

### Notes on binding and state

- Use of `IsEditable` (derived from `IsConnected` and `IsReadOnly`) ensures the UI reflects whether editing is permissible. Bindings should rely on `IsEditable` rather than individual flags.
- The [`AutocompleteController`](AutocompleteController.cs.md) enhances the user experience by surfacing username and channel suggestions as the user types, based on the two providers wired in the constructor.

## Notes

- StageFiles respects a maximum attachments limit defined by `HubConstants.MaxAttachmentsPerMessage` and avoids duplicates by file path.
- `IsEditable` is derived; changing `IsConnected` or `IsReadOnly` triggers a property change for `IsEditable`, so UI bindings should rely on `IsEditable` rather than the two primitives directly.
- Setting `ReplyTarget` updates `ReplySummary` automatically; ensure UI displays the current reply context when `HasReplyTarget` is true.