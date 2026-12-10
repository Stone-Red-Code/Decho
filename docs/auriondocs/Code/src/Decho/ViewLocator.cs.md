# ViewLocator

> **File:** `src/Decho/ViewLocator.cs`  
> **Kind:** class

```csharp
[RequiresUnreferencedCode(
    "Default implementation of ViewLocator involves reflection which may be trimmed away.",
    Url = "https://docs.avaloniaui.net/docs/concepts/view-locator")]
public class ViewLocator : IDataTemplate
```


ViewLocator is a convention-based view resolver that, given a view model instance, locates and instantiates the corresponding view by replacing the substring `ViewModel` with `View` in the view model's full type name and creating it with `Activator.CreateInstance`. If no matching type exists, it renders a fallback `TextBlock` with the text "Not Found: " followed by the intended view name, all under the `IDataTemplate` contract to supply visuals for a view model.

## Remarks
ViewLocator encapsulates the MVVM view-resolution strategy by converting a view model's type name to a corresponding view type name and instantiating it at runtime. This reduces boilerplate mappings and decouples the view and view model layers, but relies on a consistent naming convention and reflection, which can be affected by code trimming in ahead-of-time scenarios. The fallback to a `TextBlock` helps surface missing views during development or when a view isn't implemented yet.

## Notes
- Relying on the `ViewModel` to `View` naming convention means renames or moving types can break the mapping, causing the resolver to render the fallback.