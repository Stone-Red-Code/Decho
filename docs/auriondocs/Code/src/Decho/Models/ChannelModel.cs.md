# ChannelModel

> **File:** `src/Decho/Models/ChannelModel.cs`  
> **Kind:** class

```csharp
public sealed class ChannelModel(string id, string name, ObservableCollection<MessageModel> messages, string? topic = null, bool isPublic = true, bool isProtected = false, bool isEncrypted = false, bool isSystem = false)
```


ChannelModel represents a chat channel along with its metadata and the messages it contains. Use it when you need a single object that bundles a channel's identity (Id, Name), access characteristics (IsPublic, IsProtected, IsEncrypted, IsSystem), an optional Topic, and the associated messages (`ObservableCollection<MessageModel>`), rather than passing these values separately.

## Remarks
ChannelModel is sealed to prevent inheritance, preserving its identity and metadata guarantees. Identity fields (`Id`, `Name`, `IsPublic`, `IsProtected`, `IsEncrypted`, `IsSystem`) are read-only after construction, while `Topic` is mutable to reflect runtime updates. The `Messages` property exposes an `ObservableCollection<MessageModel>` that can be observed by bindings to react to new or removed messages; mutations occur through the collection itself, not by replacing the `ChannelModel` instance.

## Notes
- Identity properties (`Id`, `Name`, `IsPublic`, `IsProtected`, `IsEncrypted`, `IsSystem`) are immutable; to reflect a change you would typically replace the `ChannelModel` instance rather than mutating these properties.
- The `Topic` is nullable and optional; it may be set or left unset until needed.
- Because `Messages` is an `ObservableCollection`, updates bound to UI controls should be performed with awareness of threading to avoid cross-thread access issues.