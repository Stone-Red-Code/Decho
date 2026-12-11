# EditProfileWindow

> **File:** `src/Decho/Views/EditProfileWindow.axaml.cs`  
> **Kind:** class

```csharp
public partial class EditProfileWindow : Window
```


EditProfileWindow is a UI window that presents and edits a user's profile, including display name, bio, status, nickname color, and avatar. It initializes from an existing `UserProfileDto`, allows changing the avatar via a file picker and `AvatarImageProcessor.PrepareForUpload`, previews the result in `AvatarPreview`, and saves changes through [`IUserService`](../Services/IUserService.cs.md) with client-side validation such as a hex color check.

## Remarks
EditProfileWindow encapsulates the profile-editing flow for the currently signed-in user, isolating data binding, avatar handling, and validation from other parts of the UI. It coordinates with [`AvatarImageProcessor`](../Services/AvatarImageProcessor.cs.md) to prepare user-provided images for upload, with [`ProfileWindow`](ProfileWindow.axaml.cs.md) to format and present status choices, and with the underlying [`IUserService`](../Services/IUserService.cs.md) to persist updates to the server. A temporary avatar payload is kept after selection to apply on Save.

## Example
```csharp
// Example usage
var window = new EditProfileWindow(currentProfile, serverUrl, userService);
window.Show();
```

## Notes
- Hex color validation ensures color is a valid hex color (e.g. #FF5500) before saving; invalid colors trigger an error and focus the color input.
- If the DisplayNameBox is empty, the code uses the username as the display name for persistence, avoiding hiding the user name in chat.
- Changing the avatar requires a file picker and supports common image formats; read errors are surfaced via `ShowError`.
