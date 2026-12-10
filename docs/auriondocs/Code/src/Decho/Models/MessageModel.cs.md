# MessageModel

> **File:** `src/Decho/Models/MessageModel.cs`  
> **Kind:** class

```csharp
public sealed class MessageModel(
    string id,
    UserModel author,
    DateTimeOffset sentAt,
    string content,
    string channelName,
    string? serverUrl = null,
    List<AttachmentDto>? attachments = null,
    ReplyRefDto? replyTo = null,
    List<EmbedDto>? embeds = null)
```


MessageModel is a client-side, immutable-like value object that encapsulates all data needed to represent a chat message across the UI, transport, and storage layers. It aggregates the message identity (`Id`), the `Author` ([`UserModel`](UserModel.cs.md)), the timestamp (`SentAt` as `DateTimeOffset`), the textual `Content`, and the channel context (`ChannelName`), with optional metadata including the `ServerUrl`, `Attachments` (`List<AttachmentDto>`), an optional `ReplyTo` reference (`ReplyRefDto`), and `Embeds` (`List<EmbedDto>`). The `IsLocal` flag marks messages that exist only on the client (for example, system notices) and should not be persisted to server history. The constructor wires in required fields (id, author, sentAt, content, channelName) while allowing optional `serverUrl`, `attachments`, `replyTo`, and `embeds` to be omitted; in those cases, the object provides safe defaults so downstream code can treat the message data without extra null checks.

## Remarks
Message data is centralized in `MessageModel` to serve UI rendering, network transmission, and persistence with a single, well-defined shape. This reduces divergence between server-originated messages and client-generated ones and minimizes null-handling boilerplate by defaulting collections to non-null values. The `IsLocal` flag enforces the boundary between client-only messages and server history, enabling the UI to display system notices or drafts without risking their propagation to other clients or the server. Note that while scalar properties are read-only, the exposed `Attachments` and `Embeds` collections are `List<T>` instances and can be mutated by consumers if needed; to preserve immutability, copy or replace these collections as appropriate.

## Notes
- Optional fields (`ServerUrl`, `Attachments`, `ReplyTo`, `Embeds`) are designed to be safely omitted; the consumer can rely on non-null collections for `Attachments` and `Embeds` when they are present.
- The class is declared `sealed`, indicating it is a concrete data carrier rather than a base type meant for extension.
- The `IsLocal` property is `init`-only, reinforcing its role as a client-initialized flag that should not be toggled after construction.