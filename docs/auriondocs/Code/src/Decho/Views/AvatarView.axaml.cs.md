# AvatarView

> **File:** `src/Decho/Views/AvatarView.axaml.cs`  
> **Kind:** class

```csharp
public partial class AvatarView : UserControl
```


AvatarView is a reusable Avalonia UI control that renders a user’s avatar by loading an image from an avatar service bound to a specific `ServerUrl` and `Username`. If no image is available, it falls back to an initials-based representation derived from `FallbackName` or `Username`. The control supports an immediate local preview through `ShowPreview` and automatically refreshes when the target user changes or when the avatar service signals an update.

## Remarks
AvatarView acts as a thin, focused bridge between the UI and the avatar service. It encapsulates the asynchronous loading logic, handles lifecycle concerns (subscribing to `AvatarChanged` on attach and unsubscribing on detach), and marshals UI updates to the dispatcher thread. The view uses a version-tracking mechanism (`_loadVersion`) to ensure stale avatar results do not overwrite more recent loads, which is especially important during rapid user switches or when item containers recycle. Changing `Username` or `ServerUrl` clears the current picture and triggers a reload to reflect the new identity. When an avatar is successfully loaded, the `CurrentPicture` property is updated, and `PictureChanged` is raised so external UI can react (for example, to refresh layout or trigger animations).

The control gracefully handles cases where the avatar service is unavailable (e.g. `_avatarService` is null) by skipping the load and leaving the fallback text visible. The initial text sizing is adjusted in the constructor based on the control's height, ensuring legibility as the view scales.

## Example
```csharp
// Basic usage: bind identity, let the view fetch the avatar
var avatarView = new AvatarView();
avatarView.Username = "alice";
avatarView.ServerUrl = "https://avatar.example.com";

// Optional: react to avatar updates
avatarView.PictureChanged += () => {
    // e.g., invalidate layout or trigger animations when the avatar updates
};
```

## Notes
- Be mindful that changing `Username` or `ServerUrl` while the control is not attached will defer loading until attachment, at which point a new avatar load is triggered.
- The control subscribes to `_avatarService.AvatarChanged` only while attached; detaching unsubscribes to avoid memory leaks.
- Each call to load the avatar is guarded by a local `version` comparison to prevent race conditions when multiple loads happen in quick succession (e.g., rapid property changes).
- If both `ServerUrl` and `Username` are not set, the control calls `SetPicture(null)` to clear the current image.
- The `FallbackName` influences the initial/initials representation when no bitmap is available; if it is empty, `Username` is used as the fallback.
