# AutocompleteProvider

> **File:** `src/Decho/ViewModels/AutocompleteProvider.cs`  
> **Kind:** class

```csharp
public sealed class AutocompleteProvider(char trigger, Func<IEnumerable<string>> itemsSource, string insertPrefix, int maxResults = 10)
```


An immutable container that describes how autocompletion should behave: the trigger character, the source of suggestions, how to format the inserted text, and the maximum number of results to surface. Attach it to a UI component that can apply its `Filter` and `FormatInsertion` to present and insert a chosen item. The provider exposes the following configuration points: `Trigger` (the character that activates autocompletion), `ItemsSource` (a function that yields candidate strings), `Filter` (the matching predicate, defaulting to a case-insensitive starts-with check using `StringComparison.OrdinalIgnoreCase`), `FormatInsertion` (how the chosen item is inserted, combining `insertPrefix` with the item and a trailing space), and `MaxResults` (the cap on results, defaulting to 10). Use it when you want a reusable, UI-agnostic description of autocompletion rules rather than wiring UI logic directly into your editors.

## Remarks

By centralizing the trigger, source, and formatting rules, this type isolates autocompletion concerns from the view layer and promotes consistency across editors or widgets that consume it. The immutability of the instance (read-only properties set from the primary constructor) makes it safe to share configuration without fear of runtime mutation. If you need different filtering or insertion behavior, you must supply a different provider instance since the `Filter` and `FormatInsertion` implementations are fixed on construction and cannot be overridden.

## Notes

- The `Filter` uses `StringComparison.OrdinalIgnoreCase` and `StartsWith` by default; this behavior is baked in and not directly swappable. If you require culture-aware or alternative matching semantics, provide a separate provider instead.
- The default `MaxResults` is 10; increase it via the `maxResults` parameter if more results should be surfaced.
- There is no explicit caching in this type; `ItemsSource` is provided as a function and may be re-evaluated by the consumer as needed. Ensure the function is inexpensive or memoize results outside this type if performance matters.

## Example

```csharp
// Most common usage: configure a provider with a simple in-memory source
var provider = new AutocompleteProvider(
    trigger: '#',
    itemsSource: () => new[] { "apple", "application", "apricot" },
    insertPrefix: "@",
    maxResults: 5);
```