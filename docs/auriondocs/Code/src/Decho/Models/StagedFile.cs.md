# StagedFile

> **File:** `src/Decho/Models/StagedFile.cs`  
> **Kind:** record

```csharp
public sealed record StagedFile(string FilePath, string FileName)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `FilePath` | `string` | — |
| `FileName` | `string` | — |


Represents a staged file as an immutable data carrier consisting of the file path and the file name. Implemented as a C# `record`, it provides value-based equality and convenient deconstruction, enabling components to pass around the identity of a file through a staging workflow without mutating state. Use `StagedFile` when you need to transport both where a file resides (`FilePath`) and what its name is (`FileName`) as a single cohesive unit in processes like staging, validation, or dispatch.

## Remarks
Simple and focused, `StagedFile` separates the file's identity from its contents. By using a `record`, it benefits from value equality, structural copying, and deconstruction, making it easy to compare staged items and extract the two components (`FilePath` and `FileName`) in consumer code.

## Notes
- No validation is performed in the type itself; callers should validate `FilePath` and `FileName` before use if non-empty or well-formed values are required.