# Avatar handling

> Oversees user avatars, including retrieval, decoding, and rendering preparation. The modules coordinate data flow from service to UI.

*Figure: How Avatar handling works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
sequenceDiagram
participant App
participant UserService
participant IAvatarService
participant AvatarService
participant AvatarAsciiDecoder
participant AvatarImageProcessor

App->>UserService: Request avatar for user
activate UserService
UserService->>IAvatarService: Request raw avatar data
activate IAvatarService
IAvatarService->>AvatarService: Invoke implementation
activate AvatarService
AvatarService->>AvatarAsciiDecoder: Decode ASCII avatar
activate AvatarAsciiDecoder
AvatarAsciiDecoder-->>AvatarService: Decoded image data
deactivate AvatarAsciiDecoder
AvatarService-->>IAvatarService: Return raw avatar data
deactivate AvatarService
IAvatarService-->>UserService: Provide avatar data
deactivate IAvatarService
UserService->>AvatarImageProcessor: Process image for rendering
activate AvatarImageProcessor
AvatarImageProcessor-->>UserService: Processed image
deactivate AvatarImageProcessor
UserService-->>App: Return prepared avatar
deactivate UserService
```

This guide explains the avatar-handling pieces: how avatars are retrieved, decoded from EchoHub's half-block ASCII, prepared for upload, cached, and surfaced to the UI. It helps you find the specific responsibilities (decoding, image normalization, caching, publishing, and composition) so you know which type to change when you need to alter fetch/decoding behavior, upload normalization, or the UI-facing contract.

## AvatarService.cs
Provides avatar retrieval and exposes avatar data to UI components.

The [AvatarService](../Code/src/Decho/Services/AvatarService.cs.md) class is the concrete implementation of the avatar-facing API: it implements the [IAvatarService](../Code/src/Decho/Services/IAvatarService.cs.md) contract, performs cached asynchronous retrieval of a user's avatar for a given serverUrl/username pair, and raises the `AvatarChanged` event when a new avatar is published. Fetches are serialized with an internal semaphore to avoid races around token refreshes performed by the server `ApiClient`; a cache keyed case-insensitively per server+user is kept with a configurable `CacheLifetime`, and on fetch failure the existing bitmap is preserved while a retry is deferred by `FailureRetryDelay`. When the service receives ASCII avatar data it uses the decoder to build a bitmap, updates the in-memory entry under locks for thread-safety, and notifies listeners so UI components can update.

This class depends on the ASCII decoder for the binary conversion and exposes results through the [IAvatarService](../Code/src/Decho/Services/IAvatarService.cs.md) surface; it is consumed by the app composition root ([App](../Code/src/Decho/App.axaml.cs.md)) and other services that need published avatars.

## AvatarAsciiDecoder.cs
Decodes ASCII-based avatars used in UI representations.

The [AvatarAsciiDecoder](../Code/src/Decho/Services/AvatarAsciiDecoder.cs.md) is a static utility that parses EchoHub's half-block text avatar format and converts it into a pixel buffer. Its `Decode` operation validates input (rejecting empty input or content exceeding `MaxDimension`), parses color tags like `{F:RRGGBB}`, `{B:RRGGBB}`, and `{X}`, and produces a `DecodedAvatar` record containing `Width`, `Height`, and a BGRA `byte[]` buffer laid out row-major where each input cell encodes two vertical pixels. If parsing fails or dimensions are invalid, `Decode` returns `null` so callers can handle the absence of a decoded image.

[AvatarService](../Code/src/Decho/Services/AvatarService.cs.md) calls this decoder to turn ASCII payloads into pixel buffers that are then converted into platform `Bitmap`s and cached.

## AvatarImageProcessor.cs
Processes avatars into display-ready images.

The [AvatarImageProcessor](../Code/src/Decho/Services/AvatarImageProcessor.cs.md) exposes a single normalization step, `PrepareForUpload`, which accepts a `Stream`, loads it as an `Image<Rgba32>`, auto-orients, center-crops to a 256×256 square (`OutputSize`), applies `Resize` with `Mode = ResizeMode.Crop` and `Position = AnchorPositionMode.Center`, fills any empty areas with the hex color `#2B2D31`, and saves the result as a PNG `byte[]`. This centralizes client-side image normalization so uploads are always square PNGs without transparency in the expected size and color.

[UserService](../Code/src/Decho/Services/UserService.cs.md) uses this processor to normalize images before sending them to the server or publishing them through the avatar pipeline.

## IAvatarService.cs
Defines the contract for avatar-related operations.

The [IAvatarService](../Code/src/Decho/Services/IAvatarService.cs.md) interface defines the public surface for avatar management: an `AvatarChanged` event that signals when a known avatar has updated (subscribers should be aware the handler may run on the UI thread), `GetAvatarAsync(string serverUrl, string username)` which returns a `Task<Bitmap?>` (or `null` if no avatar is available or loading failed), and `Publish(string serverUrl, string username, string? avatarAscii)` to persist avatar data received from the server. The interface is intentionally minimal to decouple UI and higher-level services from the details of fetching, decoding, caching, and token refresh.

Implementations such as [AvatarService](../Code/src/Decho/Services/AvatarService.cs.md) fulfill this contract; the app composition root ([App](../Code/src/Decho/App.axaml.cs.md)) and [UserService](../Code/src/Decho/Services/UserService.cs.md) consume it so they don't need to duplicate avatar logic.

## App.axaml.cs
`App` collaborates directly with `AvatarService` and other members of this topic (2 dependency links).

The [App](../Code/src/Decho/App.axaml.cs.md) class is the Avalonia composition root: it initializes the framework, wires services into the `Locator`, and constructs the main window with its `MainWindowViewModel` `DataContext`. During startup it registers services and singletons (including `IAvatarService` and other application services) so that view models and handlers receive configured instances, and it ensures resources are disposed when the app exits. Because `App` wires the dependency graph, it is the place that connects the avatar implementation and user-facing services to the UI, enabling UI code to call `GetAvatarAsync` and subscribe to `AvatarChanged`.

`App` depends on the [AvatarService](../Code/src/Decho/Services/AvatarService.cs.md), the [IAvatarService](../Code/src/Decho/Services/IAvatarService.cs.md) abstraction, and [UserService](../Code/src/Decho/Services/UserService.cs.md) to make avatar functionality available app-wide.

## UserService.cs
`UserService` collaborates directly with `AvatarImageProcessor` and other members of this topic (2 dependency links).

The [UserService](../Code/src/Decho/Services/UserService.cs.md) orchestrates per-server user operations and is the central place that coordinates profile changes and avatar-related workflows. It looks up a `ServerConnection` from `_store`, delegates network or management tasks to that connection's `Manager` or `ApiClient`, and publishes avatar state through the injected `_avatarService`. When handling uploads, it uses the shared `AvatarDownloadClient` for HTTP fetches and calls the [AvatarImageProcessor](../Code/src/Decho/Services/AvatarImageProcessor.cs.md) `PrepareForUpload` to normalize images before sending them to the server.

Note that `UserService` silently returns early if a server connection is not found, propagates IO/network exceptions to callers, and supports `SetAvatarAsync` with local file paths or remote URLs; after normalization it invokes the avatar publication path exposed by [IAvatarService](../Code/src/Decho/Services/IAvatarService.cs.md).

How the pieces fit

App boots and composes the avatar subsystem and higher-level user workflows: it registers the [AvatarService](../Code/src/Decho/Services/AvatarService.cs.md) as the [IAvatarService](../Code/src/Decho/Services/IAvatarService.cs.md) implementation and makes those services available to view models. The [AvatarService](../Code/src/Decho/Services/AvatarService.cs.md) is responsible for cached retrieval, conversion of ASCII payloads into bitmaps (delegating parsing to [AvatarAsciiDecoder](../Code/src/Decho/Services/AvatarAsciiDecoder.cs.md)), and raising `AvatarChanged` so the UI can refresh. The [UserService](../Code/src/Decho/Services/UserService.cs.md) owns upload and publication flows: it normalizes images via [AvatarImageProcessor](../Code/src/Decho/Services/AvatarImageProcessor.cs.md) and publishes ASCII via the `IAvatarService` surface, while callers rely on the interface rather than concrete details. Together they form a request/processing pipeline: UserService prepares and publishes avatar data, AvatarService fetches and decodes it into bitmaps, and the App-provided composition ties these behaviors into the UI.

---
*Covers 6 of 6 source files identified for this topic.*

*Synthesised by AurionDocs on 2026-12-07 23:17:33 UTC*
