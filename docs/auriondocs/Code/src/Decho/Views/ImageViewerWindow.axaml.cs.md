# ImageViewerWindow

> **File:** `src/Decho/Views/ImageViewerWindow.axaml.cs`  
> **Kind:** class

```csharp
public sealed partial class ImageViewerWindow : Window
```


ImageViewerWindow is a focused Avalonia window that renders a `Bitmap` and, optionally, exposes a download workflow provided at construction. When created with a non-null download callback and a file name, it shows a `DownloadButton` and uses the callback to obtain a temporary file path, then presents a save dialog to persist the image to disk.

## Remarks
ImageViewerWindow centralizes image viewing concerns: it renders the provided `Bitmap` in `ImageView` and, when a download callback is supplied, wires a download flow that saves the generated file via a save-file dialog. If `initialImageSize` is supplied, it uses `RenderOptions.SetBitmapInterpolationMode` to `BitmapInterpolationMode.HighQuality` and adjusts the window size with `ImagePadding` and `ButtonRowHeight` to preserve a crisp, well-padded layout. During the `Opened` phase, it applies manual sizing constraints to cap against screen bounds and then lifts them to allow normal user resizing.

These details help deliver a consistent, predictable image viewing experience across platforms, while keeping download logic and image rendering concerns decoupled from callers.

## Notes
- The download button is only visible when a non-null `downloadAsync` callback is provided; otherwise, the button remains hidden.
- Temporary files created for download are cleaned up in a best-effort fashion; any failure to delete the temp file is swallowed to avoid UI disruption.