# ReadPositionStore

> **File:** `src/Decho/Services/ReadPositionStore.cs`  
> **Kind:** class

```csharp
internal sealed class ReadPositionStore : IReadPositionStore
```


ReadPositionStore implements [`IReadPositionStore`](IReadPositionStore.cs.md) and stores the last-read message IDs per channel for each saved server in the application configuration. It normalizes GUID representations across clients: Get returns a dashless GUID string derived from the stored value, while Save accepts a standard GUID (hyphenated or not) and stores it in hyphenated form.

Get reads the stored position for a channel by loading the current configuration, locating the corresponding `SavedServer` with `FindServer`, and attempting to parse the stored value as a `Guid`. If successful, it returns the dashless string via `id.ToString("N")`; otherwise it returns `null`.

Save accepts a `serverUrl`, a `channelName`, and a `messageId`. It loads the config, finds the server entry, and if `messageId` parses as a `Guid`, stores it in the dash-dotted (hyphenated) form via `id.ToString()` into `LastReadMessages[channelName]`, then persists the updated config with `ConfigManager.Save(config)`.

FindServer performs a case-insensitive URL match against `config.SavedServers` to locate the relevant server entry.

## Remarks
ReadPositionStore centralizes persistence and GUID-format adaptation for read positions. By isolating the conversion logic here, the rest of the client can rely on a consistent dashless representation when reading and a standard hyphenated representation when saving. The `FindServer` helper ensures robust server lookup even if input URLs vary in casing.

## Example
```csharp
// Example usage of ReadPositionStore
var store = new ReadPositionStore();
string serverUrl = "https://example.org";
string channelName = "general";

store.Save(serverUrl, channelName, "123e4567-e89b-12d3-a456-426614174000");
string? lastRead = store.Get(serverUrl, channelName);
Console.WriteLine(lastRead); // 123e4567e89b12d3a456426614174000
```

## Notes
- If there is no matching `SavedServer` for the given `serverUrl`, `Get` returns `null` and `Save` is a no-op.
- Stored values are parsed with `Guid.TryParse` during reads; if the stored value is not a valid GUID, `Get` returns `null` rather than throwing.
- When saving, the ID is stored as the standard hyphenated GUID via `Guid.ToString()`; on read it is converted to a dashless string via `ToString("N")`.