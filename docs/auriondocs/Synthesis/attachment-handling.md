# Attachment handling

> Manages attachments associated with messages, including clipboard-based input. The system wires storage, access, and clipboard ingestion of attachments.

*Figure: How Attachment handling works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
sequenceDiagram
participant ConnectionService
participant IAttachmentService
participant AttachmentService
participant IClipboardAttachmentReader
participant ClipboardAttachmentReader

ConnectionService->>IAttachmentService: Handle attachments for message
activate IAttachmentService
IAttachmentService->>AttachmentService: Delegate to implementation
activate AttachmentService
AttachmentService->>IClipboardAttachmentReader: Request clipboard ingestion
activate IClipboardAttachmentReader
IClipboardAttachmentReader->>ClipboardAttachmentReader: Read clipboard data
activate ClipboardAttachmentReader
ClipboardAttachmentReader-->>IClipboardAttachmentReader: Clipboard data
deactivate ClipboardAttachmentReader
IClipboardAttachmentReader-->>AttachmentService: Return clipboard attachment
deactivate IClipboardAttachmentReader
AttachmentService-->>IAttachmentService: Attachment stored/ready
deactivate AttachmentService
IAttachmentService-->>ConnectionService: Return attachment info
deactivate IAttachmentService
```

This topic describes how attachments are discovered (from the clipboard) and retrieved (from remote servers), and how those responsibilities are split between a simple clipboard reader, an abstract attachment contract, and a concrete service that handles download, temporary storage, and optional decryption. You should care because this isolates platform clipboard details from higher-level paste handling and centralizes network + crypto concerns so callers (notably connection lifecycle logic) can request attachments without wiring transport or decryption themselves.

## AttachmentService.cs
Coordinates attachment storage and retrieval for messages.

The file implements an internal sealed [AttachmentService](../Code/src/Decho/Services/AttachmentService.cs.md) that is the concrete realization of the [IAttachmentService](../Code/src/Decho/Services/IAttachmentService.cs.md) contract. The service looks up a server connection from its store, delegates the fetch to that server's API client, writes downloaded attachments into a temporary file for attachment downloads, and returns the raw image bytes for image requests. If a per-channel room key exists the service also decrypts downloaded bytes using the room crypto before returning; when the server is unknown or a download fails the methods return null so callers must handle failure. Per the doc, callers use this type to avoid duplicating HTTP, temp-file, and decryption logic across the codebase.

## IAttachmentService.cs
Declares the attachment operations interface.

This file defines the public [IAttachmentService](../Code/src/Decho/Services/IAttachmentService.cs.md) interface that exposes asynchronous retrieval operations: one to obtain an attachment reference (path to a downloaded temporary file) and another to obtain raw image bytes. The interface intentionally returns nullable results to signal download or lookup failures and leaves retry/caching policies to implementations, allowing the rest of the system to depend on a stable contract rather than concrete transport or caching details. Consumers (including the [AttachmentService](../Code/src/Decho/Services/AttachmentService.cs.md) implementor and connection management code) call into this interface to request attachments without binding to HTTP details or decryption behavior.

## ClipboardAttachmentReader.cs
Reads clipboard content as attachments when pasting.

This internal sealed [ClipboardAttachmentReader](../Code/src/Decho/Services/ClipboardAttachmentReader.cs.md) implements the [IClipboardAttachmentReader](../Code/src/Decho/Services/IClipboardAttachmentReader.cs.md) interface and provides two focused accessors: `GetFiles()` returns an IReadOnlyList<string> of file paths copied to the clipboard (or an empty list) and `GetImage()` returns PNG-encoded bytes for a clipboard image (or null). It encapsulates the underlying clipboard helpers (the static/low-level clipboard access) behind a testable adapter so higher-level paste logic can obtain pasted files or images without depending on platform APIs directly.

## IClipboardAttachmentReader.cs
IClipboardAttachmentReader is the interface/implementation counterpart of ClipboardAttachmentReader, which this topic covers.

This file defines the [IClipboardAttachmentReader](../Code/src/Decho/Services/IClipboardAttachmentReader.cs.md) interface used to read non-text clipboard content: `GetFiles()` for copied file paths and `GetImage()` for PNG image bytes (nullable when no image is present). The interface exists so platform-specific clipboard concerns can be isolated behind a uniform surface and swapped or mocked in tests; callers should guard for empty file lists and null image bytes per the documented notes.

## ConnectionService.cs
ConnectionService collaborates directly with AttachmentService and other members of this topic (2 dependency links).

The file declares two things shown in the writer's notes: a small DTO `ChannelJoinResult` and the public sealed `ConnectionService` orchestrator. `ChannelJoinResult` is an immutable container that pairs a retrieved `History` (`List<MessageModel>`) with optional encryption metadata (`EncryptionSalt`, `WrappedRoomKey`) and an `IsEncrypted` indication so callers can decide whether to invoke decryption. The `ConnectionService` is described as the central manager for multiple server connections that keeps an in-memory map of active connections and surfaces events about server/channel state; per the topic relationships it depends on the [IAttachmentService](../Code/src/Decho/Services/IAttachmentService.cs.md) contract (and the [AttachmentService](../Code/src/Decho/Services/AttachmentService.cs.md) implementation) to handle attachment retrieval as part of its connection/channel workflows, allowing the connection-level logic to request attachments without needing to implement download or decryption itself.

How the pieces fit

Connection-level logic (the [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md)) orchestrates server and channel activity and asks for attachments via the [IAttachmentService](../Code/src/Decho/Services/IAttachmentService.cs.md) abstraction. The [AttachmentService](../Code/src/Decho/Services/AttachmentService.cs.md) implements that abstraction by locating the appropriate server connection, delegating network fetches to the server API client, storing downloads in temp files or returning raw image bytes, and applying optional room-key decryption before returning results. Clipboard ingestion is orthogonal: the [IClipboardAttachmentReader](../Code/src/Decho/Services/IClipboardAttachmentReader.cs.md) and its [ClipboardAttachmentReader](../Code/src/Decho/Services/ClipboardAttachmentReader.cs.md) implementation provide a small, testable boundary for pasted files or images so higher-level code can create attachments without touching platform clipboard APIs.

---
*Covers 5 of 5 source files identified for this topic.*

*Synthesised by AurionDocs on 2026-12-07 23:18:02 UTC*
