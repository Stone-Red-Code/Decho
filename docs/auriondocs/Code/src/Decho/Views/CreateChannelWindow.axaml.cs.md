# CreateChannelWindow

> **File:** `src/Decho/Views/CreateChannelWindow.axaml.cs`  
> **Kind:** class

```csharp
public partial class CreateChannelWindow : Window
```


CreateChannelWindow is a modal dialog used to collect the parameters required to create a chat channel. On confirmation, it reads the current values from the UI controls (`ChannelName`, `ChannelTopic`, `PublicCheckBox`, and `ChannelPassword`), validates that a non-empty `ChannelName` is provided, and exposes those inputs via `ResultName`, `ResultTopic`, `ResultIsPublic`, and `ResultPassword` for the caller to consume after the dialog closes.

## Remarks
By encapsulating the channel-creation inputs, this symbol decouples the UI from the surrounding view model logic and provides a clear contract for the data collected from the user. It relies on Avalonia's `Window` machinery and standard controls to perform simple validation (non-empty name) and to surface a compact set of results through the `Result*` properties. Callers can instantiate this window, present it to the user, and, once closed with a positive result, read the `ResultName`, `ResultTopic`, `ResultIsPublic`, and `ResultPassword` values to proceed with creation.

## Notes
- The line that assigns `ResultPassword` in `OnCreateClicked` appears invalid C# and should be corrected to assign `ResultPassword` from `ChannelPassword.Text` (or `null` if blank).
