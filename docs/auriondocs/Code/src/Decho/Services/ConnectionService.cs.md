# ConnectionService.cs

> **Source:** `src/Decho/Services/ConnectionService.cs`

*Figure: How ConnectionService works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
flowchart TB
IConnectionService["IConnectionService (caller)"]
ConnectionService["ConnectionService: declares events; holds _connections, _config, _store, _channelService, _attachment"]
ConfigPersistenceService["ConfigPersistenceService (default created by public ctor)"]
ConnectionStore["ConnectionStore: new ConnectionStore(_connections)"]
CryptoService["CryptoService: new CryptoService(_store)"]
AttachmentService["AttachmentService: new AttachmentService(_store)"]
ChannelService["ChannelService: new ChannelService(_store, crypto)"]
ServerModel["ServerModel (returned by ConnectCoreAsync)"]
check_entry{"CleanupConnectionAsync returned entry != null?"}
invoke_statechanged["ServerStateChanged?.Invoke(entry.Server)"]
remove_from_config["RemoveServerFromConfig(serverUrl)"]
invoke_serverremoved["ServerRemoved?.Invoke(serverUrl)"]

ConnectionService -->|"if no config: new ConfigPersistenceService()"| ConfigPersistenceService
ConnectionService -->|"set _store = new ConnectionStore(_connections)"| ConnectionStore
ConnectionService -->|"crypto = new CryptoService(_store)"| CryptoService
ConnectionService -->|"attachment = new AttachmentService(_store)"| AttachmentService
ConnectionService -->|"channelService = new ChannelService(_store, crypto)"| ChannelService

IConnectionService -->|"ConnectAsync(serverUrl, username, password, isRegister, rememberMe): build ConnectDialogResult"| ConnectionService
ConnectionService -->|"await ConnectCoreAsync(dialogResult) -> returns ServerModel"| ServerModel

IConnectionService -->|"ConnectWithSavedTokenAsync(serverUrl, username, refreshToken, rememberMe): build ConnectDialogResult with refreshToken"| ConnectionService
ConnectionService -->|"await ConnectCoreAsync(dialogResult) -> discard result"| ConnectionService

IConnectionService -->|"DisconnectAsync(serverUrl): call CleanupConnectionAsync(serverUrl)"| ConnectionService
ConnectionService --> check_entry
check_entry -->|"yes"| invoke_statechanged
check_entry -->|"no"| ConnectionService

IConnectionService -->|"RemoveServerAsync(serverUrl): call CleanupConnectionAsync(serverUrl)"| ConnectionService
ConnectionService -->|"after cleanup -> call RemoveServerFromConfig"| remove_from_config
remove_from_config -->|"then -> ServerRemoved?.Invoke(serverUrl)"| invoke_serverremoved
```

## Contents

- [ChannelJoinResult](#channeljoinresult)
- [ConnectionService](#connectionservice)

---

## ChannelJoinResult
> **File:** `src/Decho/Services/ConnectionService.cs`  
> **Kind:** class

```csharp
public sealed class ChannelJoinResult
```


ChannelJoinResult is an immutable container that captures the outcome of joining a channel by exposing the retrieved `History` (a `List<MessageModel>`) and, when encryption is in use, the related decryption metadata (`EncryptionSalt` and `WrappedRoomKey`).

### Remarks
It acts as a single snapshot of the join operation, pairing the retrieved `History` with optional encryption metadata so callers can decide whether to decrypt and display messages. It keeps the encryption details adjacent to the content, avoiding the need for separate coordination across the join flow. Note that while the properties are get-only, the `History` list is still mutable, so consumers should treat it as a snapshot or wrap it if immutability is required.

### Example
```csharp
// Common usage: handle join results and optional encryption
var history = new List<MessageModel>();
var result = new ChannelJoinResult(history, isEncrypted: true, encryptionSalt: "salt123", wrappedRoomKey: "wrappedKeyXYZ");

foreach (var m in result.History)
{
    Console.WriteLine($"[{m.SentAt}] {m.Content}");
}
if (result.IsEncrypted)
{
    // decrypt flow would use result.EncryptionSalt and result.WrappedRoomKey
    var salt = result.EncryptionSalt;
    var key = result.WrappedRoomKey;
}
```

### Notes
- The `History` property exposes the underlying `List<MessageModel>`, which means callers can mutate the collection. If true immutability is required, consider exposing a read-only wrapper or copying the list.
- `EncryptionSalt` and `WrappedRoomKey` are nullable and only meaningful when `IsEncrypted` is true.
- The class is public and sealed; it is intended as a simple DTO-like container rather than a behavior-rich component.


---

## ConnectionService
> **File:** `src/Decho/Services/ConnectionService.cs`  
> **Kind:** class

```csharp
public sealed class ConnectionService : IConnectionService
```


ConnectionService is the central orchestrator for managing connections to multiple servers. It maintains an in‑memory map of active connections and exposes a rich set of events that surface server-, channel-, and message‑level state changes, so the rest of the application can react to updates without polling. It coordinates with persistence, attachment, and channel/crypto services to realize end‑to‑end connection workflows while keeping concerns separated.

### Remarks
ConnectionService provides a single orchestration point for establishing, maintaining, and tearing down server connections. It composes the persistence layer ([`IConfigPersistenceService`](IConfigPersistenceService.cs.md)), the attachment subsystem ([`IAttachmentService`](IAttachmentService.cs.md)), the connection store ([`ConnectionStore`](ConnectionStore.cs.md)), and the channel/crypto subsystems (`ChannelService` and [`CryptoService`](CryptoService.cs.md)) to deliver end‑to‑end functionality. By exposing a broad set of events (e.g. `ServerAdded`, `ServerRemoved`, `ServerStateChanged`, `ChannelAdded`, `MessageReceived`, `UserJoined`, `UserLeft`, `ErrorOccurred`, `ChannelDeleted`, `Reconnected`, `MessageDeleted`, `ChannelNuked`, `UserKicked`, `UserBanned`, `ForceDisconnected`), it decouples UI or higher‑level logic from the details of how connections are established and how state changes propagate.

The class also provides high‑level lifecycle methods such as `ConnectAsync`, `ConnectWithSavedTokenAsync`, `DisconnectAsync`, and `RemoveServerAsync`, plus helpers for token retrieval and asset downloads. Internally, it wires a [`CryptoService`](CryptoService.cs.md) and a `ChannelService` to enable secure channel operations and channel management across servers.

### Example
```csharp
// Example: connect to a server and subscribe to server lifecycle events
var service = new ConnectionService();
service.ServerAdded += s => Console.WriteLine($"Server added: {s.Name}");
ServerModel server = await service.ConnectAsync("https://server.example", "alice", "secret", false, true);
```

### Notes
- Concurrency caveat: The internal `_connections` dictionary is a plain dictionary and is not inherently thread‑safe for concurrent writes. If you plan to invoke connection routines from multiple threads, synchronize access or funnel calls through a single thread/queue.
- Disposal semantics: On `Dispose()`, the service disposes each underlying `ApiClient` and clears the internal map. After disposal, the instance should not be used for further operations.
- URL handling: The connections dictionary is created with `StringComparer.OrdinalIgnoreCase`, so server URLs are treated in a case‑insensitive manner. Canonicalize inputs if you rely on a strict external identity. 


---