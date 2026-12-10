# ViewModelBase

> **File:** `src/Decho/ViewModels/ViewModelBase.cs`  
> **Kind:** class

```csharp
public abstract class ViewModelBase : ReactiveObject
```


ViewModelBase is an abstract foundation for all view models, providing a common ReactiveObject-based base so derived types participate in reactive data binding out of the box. By inheriting from `ReactiveObject` it enables derived view models to raise property-change notifications (for example via `RaiseAndSetIfChanged`) and to participate in ReactiveUI-driven binding patterns across the application.

## Remarks
By centralizing this base, the codebase enforces a uniform approach to change notifications across all view models. This makes it easier to apply cross-cutting concerns (like validation messaging, error handling, or testability) at a single point and ensures derived view models automatically participate in ReactiveUI's binding lifecycle without repetitive boilerplate.