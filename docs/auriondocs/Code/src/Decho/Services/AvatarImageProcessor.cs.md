# AvatarImageProcessor

> **File:** `src/Decho/Services/AvatarImageProcessor.cs`  
> **Kind:** class

```csharp
internal static class AvatarImageProcessor
```


This internal utility class, `AvatarImageProcessor`, provides a single pre-upload transformation: `PrepareForUpload` accepts a `Stream` source, loads it as an `Image<Rgba32>`, auto-orients, center-crops to a square of size `OutputSize` (256) using `Resize` with `Mode = ResizeMode.Crop` and `Position = AnchorPositionMode.Center`, fills any gaps with the color parsed from `Color.ParseHex("2B2D31")`, and returns the resulting PNG as a `byte[]` by saving to a `MemoryStream` and calling `ToArray`.

It's used to ensure client uploads are always square PNGs without transparency, matching server expectations and centralizing image normalization so callers don't duplicate image-processing logic.