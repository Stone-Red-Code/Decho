# IAttachmentService

> **File:** `src/Decho/Services/IAttachmentService.cs`  
> **Kind:** interface

```csharp
public interface IAttachmentService
```


This interface abstracts the retrieval of attachments and images from a remote server. Implementations provide asynchronous downloads via `DownloadAttachmentAsync` and `DownloadImageBytesAsync`, enabling callers to obtain either a reference (e.g., a path or URL) to the downloaded attachment or the raw image bytes without depending on a concrete transport.

## Remarks
Encapsulates resource retrieval behind a stable contract, allowing the rest of the system to remain agnostic to how the data is fetched (HTTP, caching, or test doubles). Implementations can add concerns such as authentication, retries, or caching without leaking into calling code. The nullable return types reflect failure scenarios; callers must handle nulls gracefully.

## Notes
- Both return values are nullable, so callers should check for null before use.
- This interface does not dictate retry or caching policies; such concerns are left to the implementor.