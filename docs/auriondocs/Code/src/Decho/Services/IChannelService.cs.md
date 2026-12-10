# IChannelService

> **File:** `src/Decho/Services/IChannelService.cs`  
> **Kind:** interface

```csharp
public interface IChannelService
```


IChannelService abstracts all per-channel operations in the Decho service, exposing asynchronous methods to join, create, update, and delete channels, manage encryption, send messages and attachments, and fetch chat history. A developer would reach for this interface when implementing or consuming channel-related functionality without tying to a concrete implementation or transport layer.

## Remarks
It defines a concise contract for channel lifecycle and messaging, decoupling UI or business logic from transport details. It interacts with data models like `ChannelDto`, [`ChannelJoinResult`](ConnectionService.cs.md), and [`MessageModel`](../Models/MessageModel.cs.md) to carry channel metadata, history, and messages. The presence of both asynchronous operations (e.g., `JoinChannelAsync`, `SendMessageAsync`) and synchronous state setters (e.g., `UpdateChannelTopic`, `MarkChannelEncrypted`, `HasChannelKey`) indicates a split between remote actions and local channel state management. Implementations can optimize or replace the transport layer without affecting consumers.

## Example
```csharp
// Example usage: join a channel, fetch recent history, and print messages
ChannelJoinResult joinResult = await channelService.JoinChannelAsync(serverUrl, "general");
List<MessageModel> recent = await channelService.GetHistoryAsync(serverUrl, "general", count: 5);
foreach (var msg in recent)
{
    Console.WriteLine($"[{msg.SentAt}] {msg.Content}");
}
```

## Notes
- Synchronous state-changing methods imply local state management; they may operate on in-memory caches and are not guaranteed to reflect server state immediately. Plan for potential state drift and synchronize as needed.
- Encryption-related calls involve sensitive data; ensure proper handling of salts, wrapped keys, and related material. Security considerations for storage and usage are outside the surface of this interface.