# UserModel

> **File:** `src/Decho/Models/UserModel.cs`  
> **Kind:** class

```csharp
public sealed class UserModel(string id, string displayName, string? nicknameColor = "#ffffff", UserStatus status = UserStatus.Online, string? statusMessage = null)
```


Represents a user in the Decho models, encapsulating the user's identity (`Id`), presentation details (`DisplayName`, `NicknameColor`), and presence state (`Status`, `StatusMessage`). The `Id` is immutable to preserve a stable identity, while `DisplayName`, `NicknameColor`, `Status`, and `StatusMessage` reflect runtime presentation data and default values are provided to simplify construction (`NicknameColor` defaults to `"#ffffff"`, `Status` defaults to `UserStatus.Online`). This model is typically used when transferring user data between UI layers and services.

## Remarks
Encapsulates identity and presentation concerns in a single, lightweight object, aligning user data with UI and service layers. Making `Id` read-only preserves a stable identity across updates, while `DisplayName`, `NicknameColor`, `Status`, and `StatusMessage` are mutable to reflect user changes and presence updates.