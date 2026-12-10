# MessageComposerView

> **File:** `src/Decho/Views/MessageComposerView.axaml.cs`  
> **Kind:** class

```csharp
public partial class MessageComposerView : UserControl
```


MessageComposerView is a UI control that hosts the message-entry experience used when composing chat messages. It wires the single-line text input (`MessageTextBox`) to spell checking, drag-and-drop, paste interception, and autocomplete, coordinating with its view-model to drive interactive behavior while keeping UI concerns isolated. It intercepts Enter before the TextBox processes it (AcceptsReturn=True would insert a newline) and updates autocomplete as the user types or moves the caret, ensuring the popup stays positioned relative to the cursor. It initializes a British English spell checker via `TextBoxSpellChecker` configured with `SpellCheckerConfig.Create("en_GB")` to assist typing in the message box.

## Remarks
MessageComposerView acts as the UI glue between the input surface and the [`MessageComposerViewModel`](../ViewModels/MessageComposerViewModel.cs.md). It wires `DataContextChanged` to bind to the VM, subscribes to autocomplete property changes to reposition the popup, and routes focus requests back to the input. Keyboard navigation within the autocomplete popup is handled here: Up/Down moves between items, Enter/Tab inserts the selected item, and Escape closes the popup. By centralizing these UI concerns, the rest of the application can treat the messaging surface as a reusable component while the VM encapsulates domain logic like staged files, reply targets, and sending behavior. The focus flow includes posting to the UI thread after closing a context menu to ensure the caret lands at the end of the current text.

## Notes
- Lifetime of event subscriptions: DataContextChanged subscribes to `vm.Autocomplete.PropertyChanged` and `vm.FocusRequested`; if the DataContext changes, handlers from the previous VM may keep references alive unless unsubscribed (not shown in the snippet).
- UI focus sequencing relies on `Dispatcher.UIThread.Post`; if the control is reused in a different lifecycle, ensure the posted focus remains appropriate.
- Autocomplete navigation uses bounds-checked updates to `SelectedIndex` and guards insertion against invalid indices; ensure future changes preserve these invariants.