# IClipboardAttachmentReader

> **File:** `src/Decho/Services/IClipboardAttachmentReader.cs`  
> **Kind:** interface

```csharp
public interface IClipboardAttachmentReader
```


Reads content from the clipboard beyond plain text, focusing on attachments such as copied files and image data. The interface exposes two responsibilities: `GetFiles()` returns an `IReadOnlyList<string>` containing file paths that were copied to the clipboard, and `GetImage()` returns the PNG-encoded image as `byte[]?`, or `null` when the clipboard holds no image. Implementations may vary by platform, but consumers can rely on this interface to uniformly access non-text clipboard attachments without coupling to platform-specific clipboard APIs.

## Remarks
This abstraction separates attachment retrieval from generic clipboard access, enabling platform-agnostic usage and easier testing through mocks or fakes. It complements text-based clipboard operations by providing a consistent way to handle pasted files and images, allowing higher-level components to react to attachments without needing to know how the OS represents clipboard content.

## Notes
- `GetImage()` may return `null` if there is no image on the clipboard; callers should guard before using the bytes.
- `GetFiles()` can return an empty collection if nothing was copied; callers should handle zero results gracefully.
