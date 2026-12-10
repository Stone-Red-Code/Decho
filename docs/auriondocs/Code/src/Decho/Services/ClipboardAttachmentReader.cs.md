# ClipboardAttachmentReader

> **File:** `src/Decho/Services/ClipboardAttachmentReader.cs`  
> **Kind:** class

```csharp
internal sealed class ClipboardAttachmentReader : IClipboardAttachmentReader
```


ClipboardAttachmentReader is a compact internal adapter that implements [`IClipboardAttachmentReader`](IClipboardAttachmentReader.cs.md) and exposes two focused accessors for clipboard attachments. `GetFiles()` returns an `IReadOnlyList<string>` of file paths from the clipboard, or an empty collection when none are present; `GetImage()` returns the PNG bytes of a clipboard image, or `null` if there is no image. Callers reach for this symbol when they want a simple, testable abstraction over the underlying `ClipboardFiles` and `ClipboardImage` helpers without depending on their direct, static usage.

## Remarks
ClipboardAttachmentReader serves as an abstraction boundary between clipboard-reading concerns and its consumers. By encapsulating the `TryGet` calls, it provides a stable API surface ([`IClipboardAttachmentReader`](IClipboardAttachmentReader.cs.md)) that can be swapped or mocked in tests, and it isolates callers from the specifics of how files or images are retrieved from the clipboard.
