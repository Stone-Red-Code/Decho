# ServerConnection

> **File:** `src/Decho/Services/ServerConnection.cs`  
> **Kind:** class

```csharp
internal sealed class ServerConnection
```


`ServerConnection` is an internal sealed container that groups together the collaborators associated with a single server connection: the `ApiClient`, the [`ServerModel`](../Models/ServerModel.cs.md), the [`UserModel`](../Models/UserModel.cs.md), and the `ConnectionManager`. It exposes these dependencies via read-only properties and initializes them in its constructor, enabling callers to treat a server-user context as a single unit instead of threading multiple dependencies through call sites.

## Remarks
It acts as a cohesive boundary around the connection's context, ensuring all operations that target a particular server-user session access a consistent set of collaborators. By centralizing the binding of `ConnectionManager`, `ApiClient`, [`ServerModel`](../Models/ServerModel.cs.md), and [`UserModel`](../Models/UserModel.cs.md) in one type, it reduces coupling and simplifies lifecycle management across components that participate in server interactions.

## Notes
- This type is effectively immutable from callers; its properties `ApiClient`, `Server`, `User`, and `Manager` expose only getters, so they cannot be reassigned after construction.