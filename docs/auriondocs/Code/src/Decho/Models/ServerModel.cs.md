# ServerModel

> **File:** `src/Decho/Models/ServerModel.cs`  
> **Kind:** class

```csharp
public sealed class ServerModel(string id, string name, ObservableCollection<ChannelModel> channels, string serverUrl = "", bool isConnected = false, bool isConnecting = false, string? connectedUser = null)
```


ServerModel encapsulates the essential state of a chat server within the client: its identity, endpoint, connection status, and the channels it hosts. It is created with a mandatory `id`, a human-friendly `name`, and an `ObservableCollection<ChannelModel>` for the server's `Channels`. Optional runtime state includes `ServerUrl`, `IsConnected`, `IsConnecting`, and `ConnectedUser`, allowing the model to reflect its position in the connection lifecycle and the currently authenticated user. The `Id` and `Name` properties are immutable after construction, while the other properties can evolve as the user connects or navigates channels. The `Channels` property is an `ObservableCollection<ChannelModel>` to support reactive UI updates when channels are added, removed, or modified.