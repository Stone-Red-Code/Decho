# OnlineUsersView

> **File:** `src/Decho/Views/OnlineUsersView.axaml.cs`  
> **Kind:** class

```csharp
public partial class OnlineUsersView : UserControl
```


Responds to a `PointerPressedEventArgs` on a user entry in `OnlineUsersView` by validating the event source, extracting the bound [`UserViewModel`](../ViewModels/UserViewModel.cs.md), obtaining the main window’s view model via `GetMainWindowViewModel`, and invoking [`ShowProfileAsync`](../ViewModels/MainWindowViewModel.cs.md) with the user’s `ServerUrl` and `Username` to display their profile.

## Remarks
By delegating the navigation to the [`MainWindowViewModel`](../ViewModels/MainWindowViewModel.cs.md), this symbol keeps the view (`OnlineUsersView`) focused on UI concerns while the orchestration of navigation resides in the centralized view model. Guard clauses ensure the handler is a no-op when the click didn’t originate from a bound item or when the main VM is unavailable, preventing exceptions during normal operation. The `async void` pattern is appropriate for event handlers in Avalonia, but any errors should be handled within [`ShowProfileAsync`](../ViewModels/MainWindowViewModel.cs.md) or via local error handling.

## Notes
- Async void event handlers do not expose a task to await; ensure errors are handled inside the called async method or wrap the call in a try/catch to avoid unobserved exceptions.