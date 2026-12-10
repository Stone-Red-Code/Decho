# AvatarAsciiDecoder.cs

> **Source:** `src/Decho/Services/AvatarAsciiDecoder.cs`

## Contents

- [AvatarAsciiDecoder](#avatarasciidecoder)
- [DecodedAvatar](#decodedavatar)

---

## AvatarAsciiDecoder
> **File:** `src/Decho/Services/AvatarAsciiDecoder.cs`  
> **Kind:** class

```csharp
internal static class AvatarAsciiDecoder
```


AvatarAsciiDecoder turns the half-block text EchoHub stores as avatars back into pixels. It reads lines of text containing color tags and block characters, where each cell encodes two vertical pixels. The color tags come in the form `"{F:RRGGBB}"` for foreground and `"{B:RRGGBB}"` for background, with `"{X}"` resetting colors. If the input is empty or cannot be parsed as valid half-block art, `Decode` returns null; otherwise it builds a `DecodedAvatar` that exposes the image width, height, and pixel data in a `bgra` byte array.

### Remarks
AvatarAsciiDecoder centralizes the specialized decoding of EchoHub's avatar encoding. It converts a compact, two-pixel-high representation into a standard pixel buffer, decoupling parsing from downstream image workflows. It validates input (empty checks, per-line parsing, and dimension checks against `MaxDimension`), and constructs a `bgra` buffer before returning a `DecodedAvatar` with its `width`, `height`, and color data. The implementation relies on internal helpers like `ParseLine`, `TryParseColorTag`, and `WritePixel`.

### Notes
- Returns null if the input is empty or fails to parse as valid half-block art.
- Enforces a maximum dimension of `MaxDimension` for width and height; values exceeding it yield null.
- The `bgra` buffer is filled in row-major order; for each input line, two vertical output pixels are produced (top and bottom) per cell.

---

## DecodedAvatar
> **File:** `src/Decho/Services/AvatarAsciiDecoder.cs`  
> **Kind:** record

```csharp
internal sealed record DecodedAvatar(int Width, int Height, byte[] Bgra)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `Width` | `int` | — |
| `Height` | `int` | — |
| `Bgra` | `byte[]` | — |


Encapsulates the decoded avatar's dimensions and its BGRA pixel buffer, pairing `Width`, `Height`, and `Bgra` into a single, cohesive value. Use `DecodedAvatar` as the return type of decoding operations to pass both size and pixel data together to renderers or subsequent processing.

### Remarks
By modeling the output as a `DecodedAvatar` record, the code expresses that these three pieces belong together — the size and the pixel data. It supports deconstruction and value-based equality, which makes it convenient to thread through rendering, encoding, or analysis steps while keeping a clear boundary between the pixels and their dimensions.

### Notes
- The `Bgra` field is a `byte[]`, which is mutable; if you intend to preserve immutability, copy the array or wrap it (e.g., as a read-only view) before exposing it.
- Equality of `DecodedAvatar` uses reference equality for the `Bgra` array; two avatars with identical pixel data but different arrays are not equal unless you compare contents manually.

---