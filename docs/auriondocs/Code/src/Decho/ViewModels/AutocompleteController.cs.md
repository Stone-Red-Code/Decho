# AutocompleteController

> **File:** `src/Decho/ViewModels/AutocompleteController.cs`  
> **Kind:** class

```csharp
public sealed class AutocompleteController(IEnumerable<AutocompleteProvider> providers) : ViewModelBase
```


The `AutocompleteController` is a reactive view-model that orchestrates the autocomplete popup for text input. It aggregates a set of [`AutocompleteProvider`](AutocompleteProvider.cs.md)s, detects when a user types after a trigger character (such as `@` or `#`) using the static `TriggerPattern`, and builds a filtered list of suggestions from the active provider. The `Update` method is the primary entry point: given the current `text` and caret index, it selects the matching provider, computes the current filter term, populates `FilteredItems` by applying the provider’s `ItemsSource`, `Filter`, and `MaxResults`, and toggles `ShowPopup` based on whether any results exist. When a provider can’t be determined or the text doesn’t contain a trigger, it calls `Reset` to clear the popup state.

