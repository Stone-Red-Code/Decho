# ServerViewModel

> **File:** `src/Decho/ViewModels/ServerViewModel.cs`  
> **Kind:** class

```csharp
public sealed class ServerViewModel : ViewModelBase
```


ServerViewModel acts as the UI-facing adapter for a server, exposing a set of request events and commands that coordinate the server lifecycle and channel management from the view while reflecting the server's current state. Developers reach for this symbol when wiring up view bindings that need to trigger asynchronous server actions (connect, disconnect, create/delete channel, etc.) via the request events such as `ConnectRequested`, `DisconnectRequested`, `CreateChannelRequested`, `DeleteChannelRequested`, `RemoveRequested`, and `ProfileRequested`, or by binding the corresponding `ReactiveCommand`s.

## Remarks

ServerViewModel binds the domain model to the UI while isolating view concerns from business logic. It centralizes server-related state and user-initiated actions, emitting request events and exposing commands so the UI can react without performing long-running work itself. By presenting `Channels` as a collection of [`ChannelViewModel`](ChannelViewModel.cs.md)s and raising property changes for dependent UI properties (e.g. `ConnectionStatusText`, `ConnectionStatusColor`, `ShowConnectionControls`), it enables clean, testable bindings that reflect the server's lifecycle and channel topology.

## Notes

- The request events use add/remove accessors that combine and remove delegates via `Delegate.Combine`/`Delegate.Remove`; if multiple components subscribe from different threads, consider synchronization in your hosting layer to avoid subtle race conditions.
- Access to `Name` or `ServerUrl` assumes a non-null `Model` is supplied at construction; ensure the underlying [`ServerModel`](../Models/ServerModel.cs.md) is initialized before those properties are read.
- Derived UI properties such as `ConnectionStatusText` depend on `IsConnected` and `IsConnecting`, and the setters explicitly raise propertyChanged notifications for the dependent visuals (e.g., the status text and connection controls) to keep bindings in sync.