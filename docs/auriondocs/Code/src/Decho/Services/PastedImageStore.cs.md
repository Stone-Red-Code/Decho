# PastedImageStore

> **File:** `src/Decho/Services/PastedImageStore.cs`  
> **Kind:** class

```csharp
internal static class PastedImageStore
```


PastedImageStore is a small utility that persists images pasted during content composition to disk, so attachments can be sent from file paths. It creates a unique, per-image folder under the system temporary directory, stores the image as `image.png` inside that folder, and returns the full path to the stored file. Deletion is intentionally scoped: `Delete` only removes directories that reside under the configured `Root`, leaving any other path untouched. This design lets multiple pasted images be staged concurrently without file-name collisions and provides a predictable ephemeral storage location for pasted assets.

## Remarks
PastedImageStore isolates each pasted image in its own directory to decouple the paste UX from the attachment-submission flow. The per-image folder strategy ensures two pasted images can share the same file name (`image.png`) without clashing. The safety check in `Delete` guards against accidental removal of unrelated files by ensuring the target path actually resides under the `Root` tree, and any cleanup failures are logged rather than thrown, enabling best-effort cleanup without destabilizing the caller.

## Example
```csharp
// Store a pasted PNG and obtain a path to the stored file
string path = PastedImageStore.Save(pngBytes);

// When the image is no longer needed, remove it
PastedImageStore.Delete(path);
```

## Notes
- The deletion routine only removes directories that plausibly live under `Root`; unrelated paths are ignored for safety.
- If deletion fails due to IO issues or permissions, the exception is caught and a debug message is written; no exception propagates to the caller.
- Each saved image uses the same file name (`image.png`) but lives in its own subdirectory, preventing collisions when multiple images are staged simultaneously.