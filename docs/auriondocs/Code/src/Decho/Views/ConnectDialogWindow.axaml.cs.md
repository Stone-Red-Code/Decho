# ConnectDialogWindow

> **File:** `src/Decho/Views/ConnectDialogWindow.axaml.cs`  
> **Kind:** class

```csharp
public sealed partial class ConnectDialogWindow : Window
```


ConnectDialogWindow is a modal window that lets users connect to a server by selecting a saved entry or by entering credentials directly. It wires up the selected saved server to populate the URL, username, and remember-me state, and it can prefill fields from an external `SavedServer` when provided.

## Remarks

This symbol serves as the UI boundary for a lightweight login/registration workflow tied to a list of known servers. It translates user input into a `ConnectDialogResult` that callers can consume to perform authentication or setup. It coordinates with the UI elements `ServersList`, `UrlBox`, `UserBox`, `PassBox`, and `RememberCheck`, updating fields in response to user actions and selections. Notably, if a saved server with a refresh token is present and the user leaves the password blank, the dialog yields the stored token instead of a password, enabling token-based sign-in without re-entering credentials. When a `prefill` is supplied, the window attempts to populate fields from that value and selects a matching entry in the list by URL, supporting deep-linking or resumed sessions.

## Notes

- If there are saved servers, the header (`SavedHeader`) and the server list (`ServersList`) become visible and populate with entries in the format `Name (Url) - Username`. If none exist, those UI elements stay hidden.
- Validation messages are surfaced via a standard message box when required fields are missing (e.g., server URL or username on login, or URL/username/password on registration).
- The login path supports token-based sign-in by reusing a `RefreshToken` from a saved entry when the user does not provide a password; callers should treat a non-null `RefreshToken` in the resulting `ConnectDialogResult` as an authenticated session token.
