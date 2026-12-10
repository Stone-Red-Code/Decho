# SidebarView

> **File:** `src/Decho/Views/SidebarView.axaml.cs`  
> **Kind:** class

```csharp
public partial class SidebarView : UserControl
```


SidebarView is an Avalonia `UserControl` that represents the sidebar portion of the UI and is initialized via `InitializeComponent` in its constructor. It exposes a two-way bindable `SelectedChannel` property through the styled property `SelectedChannelProperty` of type `ChannelViewModel?`, enabling MVVM bindings to reflect and update the currently selected channel; the `OnSettingsClicked` method opens the sender's `ContextMenu` when a settings button is clicked.