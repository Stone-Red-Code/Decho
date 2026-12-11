# StringConverters.cs

> **Source:** `src/Decho/Converters/StringConverters.cs`

## Contents

- [BoolToOpacityConverter](#booltoopacityconverter)
- [StringConverters](#stringconverters)

---

## BoolToOpacityConverter
> **File:** `src/Decho/Converters/StringConverters.cs`  
> **Kind:** class

```csharp
public sealed class BoolToOpacityConverter : IValueConverter
```


Maps a boolean binding value to an opacity level for UI elements. If the bound value is exactly `true`, it yields an opacity of 0.3; otherwise it yields 0.0, allowing the UI element to appear dimmed or hidden. Implemented as an `IValueConverter`, it is designed for use in data bindings where a simple true/false state should translate into a visual opacity cue; `ConvertBack` is not supported.

### Remarks
This converter encapsulates the common UI pattern of dimming an element when a condition is met. By centralizing the mapping from boolean to opacity, it keeps the binding expression simple and lets you reuse the same visual rule across the UI. Being stateless and side-effect free, it can be shared across bindings without risk of mutation.

### Notes
- Null or non-boolean values result in 0.0 (only an exact boolean `true` maps to 0.3).
- `ConvertBack` is not supported, making this a one-way binding.
- If you need a different opacity for true or a different default, derive a specialized converter.

---

## StringConverters
> **File:** `src/Decho/Converters/StringConverters.cs`  
> **Kind:** class

```csharp
public static class StringConverters
```


StringConverters is a static holder for a single, reusable `IValueConverter` named `IsNotNullOrEmpty` that yields a boolean indicating whether the input is a non-null, non-empty string. It is intended for binding scenarios where UI state should reflect the presence of text, so you can reuse this common check without implementing a new converter for each binding.

### Remarks
- The actual conversion logic is implemented by the private nested class `IsNotNullOrEmptyConverter` which implements `IValueConverter`; the public static field simply exposes a single shared instance.
- The class is stateless, enabling safe reuse across bindings without per-instance allocations.
- The `Convert` method uses pattern matching: `value is string s && !string.IsNullOrEmpty(s)`; it returns the resulting boolean.
- The `ConvertBack` method is not supported and will throw `NotSupportedException` if invoked.

### Notes
- Using this in a two-way binding will cause runtime exceptions due to `ConvertBack` being unimplemented.
- Because it is a stateless, static instance, it is safe for reuse across threads in typical UI binding scenarios.

---