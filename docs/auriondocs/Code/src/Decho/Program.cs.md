# Program

> **File:** `src/Decho/Program.cs`  
> **Kind:** class

```csharp
internal static class Program
```


This `Program` class serves as the bootstrapper and entry point for the application. Its `Main` method starts the Avalonia UI lifecycle by calling `BuildAvaloniaApp().StartWithClassicDesktopLifetime(args)`, while `BuildAvaloniaApp` configures and returns an `AppBuilder` with platform detection, an Inter font, trace logging, and ReactiveUI integration, and registers the `FontAwesomeIconProvider` via `IconProvider.Current` so Font Awesome icons are available across the UI.

## Remarks
Program acts as the bootstrapper that wires early initialization for the app. By performing the `IconProvider` registration upfront, it guarantees that icon resources are available before any views render. It also centralizes the `AppBuilder` configuration (platform detection, font, logging, and UI framework integration), ensuring consistent startup behavior across environments.