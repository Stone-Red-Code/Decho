# SidebarViewModel

> **File:** `src/Decho/ViewModels/SidebarViewModel.cs`  
> **Kind:** class

```csharp
public sealed class SidebarViewModel : ViewModelBase
```


SidebarViewModel acts as the orchestrator for the left-hand sidebar UI by exposing the `Servers` collection and a global `SelectedChannel`. It centralizes how channel selection is reflected across multiple servers, so the UI can bind to a single source of truth for the current channel while per-server state remains decoupled. When you assign `SelectedChannel`, the setter propagates the choice to every [`ServerViewModel`](ServerViewModel.cs.md): if a server contains that channel in its `Channels`, that server’s `SelectedChannel` is updated to the same channel; otherwise, the server’s `SelectedChannel` is cleared to avoid stale references. Removing a server via `RemoveServer` clears the global selection if the removed server owned the currently selected channel, preventing dangling state. The helper `GetServer` provides a case-insensitive lookup by `ServerUrl`.

## Remarks
SidebarViewModel encapsulates the cross-server selection semantics, separating concerns between per-server channel state and the UI-wide notion of the currently selected channel. It enables runtime changes to the server set (servers being added or removed) without forcing consumers to manage synchronization manually, since the view model maintains consistency by design. This abstraction is especially helpful when the UI binds to the same `SelectedChannel` across multiple servers and needs predictable, centralized behavior.

## Example
```csharp
using System.Linq;

// Assume these instances are created and populated elsewhere in the app
// ServerViewModel serverA = ...; ServerViewModel serverB = ...;
// ChannelViewModel channelFromA = serverA.Channels.First();

var sidebar = new SidebarViewModel();
sidebar.Servers.Add(serverA);
sidebar.Servers.Add(serverB);

// Set a channel that exists on serverA
sidebar.SelectedChannel = channelFromA;

// Result:
// serverA.SelectedChannel == channelFromA
// serverB.SelectedChannel == null (since channelFromA is not in serverB.Channels)
```
