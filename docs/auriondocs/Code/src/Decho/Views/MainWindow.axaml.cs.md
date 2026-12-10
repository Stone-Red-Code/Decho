# MainWindow

> **File:** `src/Decho/Views/MainWindow.axaml.cs`  
> **Kind:** class

```csharp
public partial class MainWindow : Window
```


MainWindow is the code-behind class for the application's main window. It derives from `Window` and initializes the UI defined in `MainWindow.axaml` by calling `InitializeComponent()` in its constructor.

## Remarks
As a `partial` class, its definition is split between this file and the auto-generated portion created from the XAML. This separation lets the XAML define the visual tree while the code-behind handles behavior, events, and state. The constructor's call to `InitializeComponent()` loads the XAML-defined UI and wires up event handlers to members in this class.

## Notes
- Do not manually modify the generated portion of the partial class (the code produced from `MainWindow.axaml`). Put behavior and event handlers in this file and in methods; UI components are wired by `InitializeComponent()` during construction.