# Agent Context Pack — Stone-Red-Code/Decho

Machine-oriented context for AI coding agents, generated deterministically from
the repository's symbol graph (no LLM involved). Reading this pack instead of
scanning the source tree saves tokens: one map read plus targeted doc lookups
replaces repeated file reads and greps.

| File | What it is | When to read it |
|---|---|---|
| [repo-map](repo-map.md) | Subsystem map + most-connected symbols | First — orientation |
| [symbol-graph.json](symbol-graph.json) | Full queryable symbol graph (kind, file, subsystem, complexity, dependencies, doc path) | To trace exact dependencies or find a symbol |
| [code-intel.jsonl](code-intel.jsonl) | C# code intelligence, one line per type and member: declaration, recorded rules, where it is constructed / called / implemented / mocked, and the tests that exercise it | Before changing a C# symbol |
| `../Code/**` | Per-file generated documentation | For the behaviour of a specific file |
| `../Synthesis/Architecture.md` | Cross-cutting architecture narrative + diagram | For the big picture |

Suggested workflow: read `repo-map.md`; locate the symbols relevant to your task in
`symbol-graph.json` (each carries a `doc` path and `dependsOn` edges); open only
those docs/sources. The pack is regenerated on every full documentation run, so it
matches the commit recorded in the graph's `commit` field.

## Before changing C# code: `code-intel.jsonl`

One JSON object per line, one line per production type and non-private member, so a
single text search returns everything about a symbol without loading the file:

```bash
grep '"id":"OrderService.CreateAsync"' code-intel.jsonl
```

Ids are `Type` or `Type.Member`; overloads and same-named types each get their own line.

| Field | Meaning |
|---|---|
| `file`, `line`, `signature` | Where it is declared, and the declaration as written |
| `summary`, `rules` | Its doc summary, and the sentences in its docs and comments that state a rule (must / never / only when / invariant) |
| `contract` | The doc and rules of the same member on the interfaces and base types it implements |
| `refs` | Reference counts by kind: `construction`, `call`, `implements`, `mockSetup`, `attribute`, `nameof`, `usage` (tests included) |
| `sites`, `moreSites` | Production reference sites as `path:line` with the containing member, constructions and calls first; how many more exist |
| `tests`, `testFilter` | Test classes that reference it, and a `dotnet test --filter` that runs exactly those |
| `unresolvedSameName` | Other references with this name whose receiver type could not be read from the code; not counted above |
| `note` | Why a match may be ambiguous (several types declare the name, or share the type name) |

References are classified from the syntax tree, so comments and strings never match, and
a call is tied to a type through its receiver's declared type. It is not a compiler: a call
through a method's return value is not resolved and is reported in `unresolvedSameName`.

The first line records the commit the index describes. To see what changed since then:
`git diff --stat <commit> -- '*.cs'` — re-read any symbol in a changed file before trusting its line.
