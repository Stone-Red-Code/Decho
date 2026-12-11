# AttachmentService

> **File:** `src/Decho/Services/AttachmentService.cs`  
> **Kind:** class

```csharp
internal sealed class AttachmentService : IAttachmentService
```


AttachmentService is a concrete implementation of [`IAttachmentService`](IAttachmentService.cs.md) that coordinates downloading attachments and image data from a remote server. Given a server URL and a channel name, it looks up the corresponding [`ServerConnection`](ServerConnection.cs.md) via `_store`, delegates the actual download to the server's `ApiClient`, stores the result in a temporary file, and then (if a per-channel room key is available) decrypts the downloaded bytes using `RoomCrypto` before returning. The public methods return either the path to the temporary file (for attachments) or the raw image bytes, or null if the server is unknown or the download fails. Callers use this service rather than directly wiring the `ApiClient` and decryption logic, to transparently handle both network retrieval and optional decryption/stored-file concerns.