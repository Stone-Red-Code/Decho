# Read-position persistence

> Keeps track of the last read positions per channel to enable resuming conversations.

Read-position persistence keeps track of the last-read message for each channel so the client can resume conversations consistently across restarts or components. This guide explains the small service surface: the `IReadPositionStore` abstraction, its `ReadPositionStore` implementation (which normalizes GUID formats and persists into the app configuration), and how `App` wires that implementation into the application's composition root so the UI and view models can use it.

## ReadPositionStore.cs

Keeps track of read positions per channel.

ReadPositionStore is the concrete implementation of the [IReadPositionStore](../Code/src/Decho/Services/IReadPositionStore.cs.md) contract. It exposes Get and Save flows: Get loads the current configuration, locates the matching SavedServer via its internal FindServer helper, tries to parse the stored string as a Guid, and if successful returns the dashless GUID string (id.ToString("N")); otherwise it returns null. Save accepts a serverUrl, channelName, and messageId, parses the incoming messageId as a Guid and, on success, stores it into the server's LastReadMessages[channelName] in the standard hyphenated form (id.ToString()) before persisting the updated configuration. Per the file's relationships, ReadPositionStore implements the interface used by the application entry point so callers (for example the UI/view models) can call Get and Save without knowing how the position is stored.

## IReadPositionStore.cs

Interface for read-position storage.

The [IReadPositionStore](../Code/src/Decho/Services/IReadPositionStore.cs.md) interface defines a minimal abstraction for persisting and retrieving the last-read message identifier for a given (serverUrl, channelName) pair. Its surface contains a Get method that returns a string? (the last-read messageId or null when none is saved) and a Save method that stores a new messageId for the specified key. The interface exists to decouple read-position persistence from message-processing and UI logic so different implementations (in-memory, on-disk, or otherwise) can be swapped without changing callers; per the relationships it is consumed by `App.axaml.cs` and implemented by ReadPositionStore.cs.

## App.axaml.cs

`App` collaborates directly with `IReadPositionStore` and other members of this topic (2 dependency links).

The [App](../Code/src/Decho/App.axaml.cs.md) class is the Avalonia composition root: it boots the framework, wires a dependency graph via the Locator, and constructs the main window with its view model as DataContext. In that composition step App is responsible for making services available to the UI surface, which—per the file relationships—includes the [IReadPositionStore](../Code/src/Decho/Services/IReadPositionStore.cs.md) abstraction and the concrete [ReadPositionStore](../Code/src/Decho/Services/ReadPositionStore.cs.md). App also ensures disposal of resources when the desktop application exits, so any services registered through the Locator and holding disposable resources will be cleaned up on shutdown.

How the pieces fit

App acts as the composition root and exposes the read-position service to the rest of the application by wiring the [IReadPositionStore](../Code/src/Decho/Services/IReadPositionStore.cs.md) abstraction into the service locator (using the concrete [ReadPositionStore](../Code/src/Decho/Services/ReadPositionStore.cs.md)). ReadPositionStore centralizes persistence details and GUID-format normalization: callers get a dashless ID from Get or null when no valid value exists, and Save accepts a GUID (hyphenated or not) and persists it in hyphenated form. The FindServer helper in ReadPositionStore performs case-insensitive URL matching, and both Get and Save are resilient when there is no matching SavedServer (Get returns null; Save is a no-op).

---
*Covers 3 of 3 source files identified for this topic.*

*Synthesised by AurionDocs on 2026-12-07 23:22:51 UTC*
