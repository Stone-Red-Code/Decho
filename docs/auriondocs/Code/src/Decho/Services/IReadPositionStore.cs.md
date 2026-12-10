# IReadPositionStore

> **File:** `src/Decho/Services/IReadPositionStore.cs`  
> **Kind:** interface

```csharp
public interface IReadPositionStore
```


IReadPositionStore is a lightweight abstraction for persisting and retrieving the last read message identifier for a given channel on a specific server. Implementations map the pair `(serverUrl, channelName)` to the ID of the last message read, enabling a consumer to resume processing from that position across restarts or different processes. Use this interface when you want to decouple read-position persistence from your message-processing logic and to swap storage backends without changing how the rest of the code asks for or saves the position. The `Get` method returns the last read `messageId` or `null` when no position has been saved, while `Save` stores a new `messageId` for the given `(serverUrl, channelName)`.

## Remarks
By isolating the read-position storage behind `IReadPositionStore`, the rest of the system remains unaware of how progress is persisted. This enables swapping storage backends (in-memory, on-disk, or distributed) without touching read logic. It also supports sharing read state across components or process boundaries and makes the read flow easier to test by swapping the storage layer. Note that the interface does not enforce concurrency guarantees or durability beyond what an implementation provides.

## Notes
- The `Get` method returns `string?`; callers must check for `null` before using the value.
- The key is the combination of `serverUrl` and `channelName`; ensure consistent usage across the system.
- The interface does not specify durability or thread-safety; implementors should document their guarantees and callers should coordinate accordingly.