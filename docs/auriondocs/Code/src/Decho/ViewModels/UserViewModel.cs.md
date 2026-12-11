# UserViewModel

> **File:** `src/Decho/ViewModels/UserViewModel.cs`  
> **Kind:** class

```csharp
public sealed class UserViewModel(UserPresenceDto dto, string serverUrl) : ViewModelBase
```


UserViewModel is a UI-facing adapter that wraps a `UserPresenceDto` and exposes the user's identity, display name, status, and color information for binding in views. It centralizes how a user's name, nickname color, and online state are presented and raises property-change notifications for the status and its dependent visuals when `Status` changes.

## Remarks
This symbol encapsulates presentation concerns for a user item. It translates the `Status` into user-facing visuals via `StatusColor` and `StatusText`, enabling consistent UI representation without scattering logic across controls. The `DisplayColor` property provides a safe color when a nickname color is supplied and gracefully handles invalid color strings by returning `null`, signaling the UI to fall back to a default. When `Status` is updated, the setter raises notifications for `Status` as well as `StatusColor` and `StatusText` so bound UI elements refresh accordingly.

## Notes
- `DisplayColor` returns `null` if nickname color parsing fails; UI should handle this gracefully.
- `FullName` falls back to `DisplayName` (and then to `Username` through the DTO) when a display name is not provided.
