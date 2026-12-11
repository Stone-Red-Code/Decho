# IConnectionService

> **File:** `src/Decho/Services/IConnectionService.cs`  
> **Kind:** interface

```csharp
public interface IConnectionService : IDisposable
```


IConnectionService coordinates live connections to servers and exposes real-time updates for servers, channels, messages, and user activity through a broad event set. Use it when you need to abstract away transport details and centralize connection management so UI and higher-level services can react to state changes without depending on a concrete implementation.

## Remarks
IConnectionService acts as the primary abstraction between the application's networking layer and its consumers. By emitting events such as `ServerAdded`, `ChannelAdded`, `MessageReceived`, and `ErrorOccurred`, it allows dependents to react to changes without polling or tight coupling to a specific transport. Implementations may also manage token lifecycles (e.g. `GetRefreshToken`) and resource downloads (`DownloadAttachmentAsync`, `DownloadImageBytesAsync`), consolidating these concerns behind a single interface. Because it extends `IDisposable`, consumers should dispose of the instance when it is no longer needed to release resources.

## Example
```csharp
// Common usage: react to servers being added
IConnectionService connection = /* obtain from DI */;
connection.ServerAdded += server => Console.WriteLine($"Server added: {server.Name} ({server.ServerUrl})");
```

## Notes
- Nullability: Some members return nullable results (for example, `GetRefreshToken` may return null, and `DownloadAttachmentAsync` / `DownloadImageBytesAsync` may yield null); always guard against nulls in consumer code.
- Lifecycle: Since the interface implements `IDisposable`, ensure proper disposal to clean up resources and unsubscribe from events to avoid memory leaks.