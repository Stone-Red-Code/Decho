# ChannelListView

> **File:** `src/Decho/Views/ChannelListView.axaml.cs`  
> **Kind:** class

```csharp
public partial class ChannelListView : UserControl
```


ChannelListView is a minimal `UserControl` that acts as the code-behind host for the XAML-based UI that presents a list of channels. It derives from `UserControl`, and its constructor simply calls `InitializeComponent` to load the layout defined in `ChannelListView.axaml`.

## Remarks
ChannelListView serves as the dedicated view container in MVVM-style architectures, with visuals defined in XAML and data bindings supplied by bound view models. The code-behind remains intentionally minimal; most interaction and styling live in the `ChannelListView.axaml` layout and its bindings.

## Notes
- The `InitializeComponent` call in the constructor is essential to load the XAML-defined UI; omitting it results in an empty control.
- As a partial class, this type relies on the generated portion from the XAML to construct its visual tree; avoid moving UI logic into this file.