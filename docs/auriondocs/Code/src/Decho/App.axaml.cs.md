# App

> **File:** `src/Decho/App.axaml.cs`  
> **Kind:** class

```csharp
public partial class App : Application
```


The `App` class is the composition root of the Avalonia application; it boots the framework, wires up a dependency graph via the `Locator`, and constructs the main window with a [`MainWindowViewModel`](ViewModels/MainWindowViewModel.cs.md) as its `DataContext`. It also ensures proper disposal of resources when the desktop application terminates.

## Remarks
This bootstrap consolidates initialization in one place, turning the app into a predictable composition of services like [`IConnectionService`](Services/IConnectionService.cs.md), [`IChannelService`](Services/IChannelService.cs.md), [`IUserService`](Services/IUserService.cs.md), and others, before creating the UI. It uses a service locator pattern to wire singletons and constants and to supply the [`MainWindowViewModel`](ViewModels/MainWindowViewModel.cs.md) with its dependencies, enabling a compact, testable surface when overridden. The UI is created only after the `IClassicDesktopStyleApplicationLifetime` is available, and the [`Dispose`](ViewModels/MainWindowViewModel.cs.md) call ensures resources are released on exit. While convenient, this pattern hides dependencies behind a global store, which can complicate unit testing unless the locator is replaced or abstracted in tests.