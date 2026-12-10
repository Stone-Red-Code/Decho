# MessageItemView.axaml.cs

> **Source:** `src/Decho/Views/MessageItemView.axaml.cs`

## Contents

- [MessageItemView](#messageitemview)
  - [MessageItemView (constructor)](#messageitemview-constructor)
  - [BuildMessageInlines](#buildmessageinlines)
  - [CopyToClipboardAsync](#copytoclipboardasync)
  - [GetOrDownloadImageAsync](#getordownloadimageasync)
  - [IsLeftClick](#isleftclick)
  - [JumpToReply](#jumptoreply)
  - [OnAttachmentDownloadClicked](#onattachmentdownloadclicked)
  - [OnAttachmentImageLoaded](#onattachmentimageloaded)
  - [OnAttachmentImagePointerPressed](#onattachmentimagepointerpressed)
  - [OnAuthorNamePointerPressed](#onauthornamepointerpressed)
  - [OnChannelPointerPressed](#onchannelpointerpressed)
  - [OnContextMenuOpening](#oncontextmenuopening)
  - [OnCopyIdMenuClick](#oncopyidmenuclick)
  - [OnCopyTextMenuClick](#oncopytextmenuclick)
  - [OnDataContextChanged](#ondatacontextchanged)
  - [OnDeleteMenuClick](#ondeletemenuclick)
  - [OnMentionMenuClick](#onmentionmenuclick)
  - [OnProfileMenuClick](#onprofilemenuclick)
  - [OnReplyMenuClick](#onreplymenuclick)
  - [OnReplyPointerPressed](#onreplypointerpressed)
  - [OnReplyQuotePointerPressed](#onreplyquotepointerpressed)
  - [OpenProfileAsync](#openprofileasync)
  - [OpenUrl](#openurl)
  - [ResolveServerUrl](#resolveserverurl)
  - [ChannelRegex](#channelregex)
  - [MentionRegex](#mentionregex)
  - [UrlRegex](#urlregex)

---

## MessageItemView
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** class

```csharp
public partial class MessageItemView : UserControl
```


MessageItemView is a dedicated UI control that renders a single chat message within the message list. It uses compiled regular expressions `MentionRegex`, `ChannelRegex`, and `UrlRegex` to identify `@mentions`, channel references like `#channel`, and URLs, then builds the inlines and coordinates any associated media loading. This control binds to a message model (via its data context) and handles interactions such as opening URLs, navigating to profiles, copying text, and manipulating the message through context menus. Use this class when you want a consistent, interactive message item across the chat UI rather than implementing per-message rendering logic.

### Remarks
MessageItemView encapsulates the presentation logic for a message, keeping parsing, image loading, and user interactions in one place. It coordinates with the [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) data and related attachments (e.g., `AttachmentDto`) and exposes hooks for actions like replying, referencing a profile, or deleting a message. The use of static, compiled `Regex` instances improves performance during message rendering, and its asynchronous loading flow, controlled by `_loadCts`, helps keep the UI responsive while media is fetched.

### Notes
- Async void event handlers (for example, `OnCopyTextMenuClick`, `OnDeleteMenuClick`) can lead to unobserved exceptions; consider ensuring exceptions are observed or refactor to return `Task` where appropriate.
- The control uses fields like `_loadCts` and `_loadedMessageId` to manage in-flight media loads; ensure proper disposal or cancellation when the control is unloaded or recycled to avoid leaks or stale content.


---

### MessageItemView (constructor)
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** constructor

```csharp
public MessageItemView()
```


Initializes the UI for the `MessageItemView` by calling `InitializeComponent()`. It then subscribes to the `DataContextChanged` event with `OnDataContextChanged` so the view can react whenever its data context changes.

#### Remarks
By wiring `DataContextChanged` in the constructor, this view stays in sync with its MVVM data context from creation onward. The handler `OnDataContextChanged` centralizes logic to refresh bindings or visuals whenever the bound view model changes, avoiding scattered initialization code across the class.

#### Notes
- Be mindful that the initial data context may be null during construction; ensure `OnDataContextChanged` guards against null before accessing properties.
- Keep `OnDataContextChanged` lightweight to avoid blocking the UI thread during initial load.

---

### BuildMessageInlines
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private void BuildMessageInlines(string content)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `content` | `string` | — |

**Returns:** `void`


BuildMessageInlines takes a raw `content` string and renders it into the `MessageContent` Inline collection by turning matches for mentions, channels, and URLs into clickable, bolded tokens. It uses `MentionRegex`, `ChannelRegex`, and `UrlRegex` to locate tokens and replaces those spans with interactive `InlineUIContainer`s wrapping `TextBlock`s that respond to `PointerPressed` events to open the corresponding profile, channel, or URL.

#### Remarks
By centralizing this transformation, the method ensures consistent visual styling (bold labels and color cues) and interaction semantics across all messages. It collects matches from `mentionMatches`, `channelMatches`, and `urlMatches`, orders them by index, and appends plain text runs for non-match segments before appending interactive containers. The behavior relies on helpers like `ResolveServerUrl()` and `OpenProfileAsync` for mentions, `OnChannelPointerPressed` for channels, and direct URL launches for URLs, ensuring a cohesive user experience.

#### Notes
- If `MessageContent` is null, the method returns early and renders nothing.
- If `tb.Inlines` is null, no inlines are added (the operation is effectively a no-op for the inlines collection).
- The rendering order depends on the combined, sorted matches; changes to the regex patterns could affect the visual order of tokens.


---

### CopyToClipboardAsync
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private async Task CopyToClipboardAsync(string text)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `text` | `string` | — |

**Returns:** `Task`


This private asynchronous method copies the provided `text` to the application's clipboard by obtaining the top-level clipboard via `TopLevel.GetTopLevel(this)` and, if a `Clipboard` is available, calling `SetTextAsync` on it. If the clipboard is unavailable or an exception occurs, the operation is swallowed and a diagnostic message is written to the debug output via `Debug.WriteLine`.

#### Remarks

By delegating to the app's ``TopLevel`` clipboard service, this symbol keeps platform-specific clipboard access out of the UI layer and offers a single, testable point for copy behavior. It performs a best-effort copy and never throws, preserving UI responsiveness even when clipboard access is restricted.

#### Notes

- Copy failures are not surfaced to the user; if you need user feedback on success or failure, add a higher-level path that reports status.

---

### GetOrDownloadImageAsync
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private async Task<Bitmap?> GetOrDownloadImageAsync(MessageViewModel msg, AttachmentDto att)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `msg` | [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) | — |
| `att` | `AttachmentDto` | — |

**Returns:** `Task<Bitmap?>`


GetOrDownloadImageAsync is a private async helper that obtains the bitmap for a message attachment. It first tries the in-memory `ImageCache` on the owning [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md); if not cached, it downloads the image bytes via `ConnectionService.DownloadImageBytesAsync` using the current server URL, the message's channel name (`msg.Model.ChannelName`), and the attachment URL, then constructs a `Bitmap` from those bytes, caches it in `msg.ImageCache[att.Url]`, and returns it. If the main window view model is unavailable or the download yields no data, it returns `null`.

#### Remarks
GetOrDownloadImageAsync centralizes image retrieval for message attachments: it first consults the per-message in-memory cache, and if necessary downloads the bytes via the shared `ConnectionService`, then materializes and caches a `Bitmap` for subsequent uses. This keeps UI code focused on presentation while delegating network access and caching to a single helper.

#### Notes
- The in-memory cache can grow with large images since there is no eviction policy in this method; monitor memory usage for long-running views.
- Exceptions from `DownloadImageBytesAsync` are not caught here; callers should be aware that network or I/O errors may propagate up the stack.


---

### IsLeftClick
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private static bool IsLeftClick(PointerPressedEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `e` | `PointerPressedEventArgs` | — |

**Returns:** `bool`


IsLeftClick determines whether the provided `PointerPressedEventArgs` corresponds to a left-button click. It returns true when the current pointer point reports the left button as pressed, which lets surrounding code avoid repeating `e.GetCurrentPoint(null).Properties.IsLeftButtonPressed` and centralizes the left-click check in one place.

#### Remarks
This tiny helper centralizes the left-click semantic for pointer interactions within the view, reducing duplication and making future changes to what constitutes a `left-click` easier. The method is private to the class, indicating it's an internal convenience rather than part of a public API.

---

### JumpToReply
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private async void JumpToReply(string targetId, bool needsSwitch)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `targetId` | `string` | — |
| `needsSwitch` | `bool` | — |

**Returns:** `void`


JumpToReply is a UI helper that navigates to a specific chat message by its Id. When invoked with a `targetId`, it optionally waits a brief moment if `needsSwitch` is true to accommodate a channel switch, then checks whether the target message already exists in `MainWindowViewModel.Chat.Messages`; if it does, it scrolls to it via `ScrollToMessageRequested`. If the message is not present, it resolves the server URL and current channel name and, if both are available, fetches recent history through `ChannelService.GetHistoryAsync` to locate the target and hydrate the local channel view. If a matching message is found in the retrieved history, the code locates the corresponding [`ChannelViewModel`](../ViewModels/ChannelViewModel.cs.md) in the [`Sidebar`](../ViewModels/MainWindowViewModel.cs.md) (matching the server and channel name case-insensitively), computes the set of existing message IDs, and adds any missing messages to the channel view via `ChannelViewModel.AddMessage`. After a short delay, it scrolls to the target via `ScrollToMessageRequested`. The operation is guarded with a try/catch around the history fetch; on failure it logs a debug message and returns without throwing. This method is effectively a just-in-time bridge between the UI surface and server history, enabling smooth navigation to referenced replies even when the message isn't currently loaded locally.

---

### OnAttachmentDownloadClicked
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private async void OnAttachmentDownloadClicked(object? sender, RoutedEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `sender` | `object?` | — |
| `e` | `RoutedEventArgs` | — |

**Returns:** `void`


This method is the click handler for the attachment download button within a message item. It validates that the event originated from a `Button` bound to an `AttachmentDto` and that the control’s `DataContext` is a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md); it then downloads the attachment through the `ConnectionService`, prompts the user to choose a save location via the `StorageProvider`, copies the downloaded temporary file to disk, and finally attempts to delete the temporary file.

#### Remarks
This handler encapsulates the end-to-end flow of saving an attachment: locating the attachment on a message, performing the network download, and persisting the file chosen by the user, while keeping UI concerns separate from data access. It uses an `async void` signature because it is an event handler in a UI framework, which means exceptions can surface to the synchronization context if not handled elsewhere.

#### Notes
- Unhandled exceptions in this `async void` handler can crash the UI; consider wrapping operations in try-catch or converting to `async Task` if feasible.
- No user-visible feedback is provided when contexts are missing or when operations fail; the method returns early in those cases without notifying the user.
- Temp-file deletion is best-effort; failures are swallowed and the temp file may remain on disk.

---

### OnAttachmentImageLoaded
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private async void OnAttachmentImageLoaded(object? sender, RoutedEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `sender` | `object?` | — |
| `e` | `RoutedEventArgs` | — |

**Returns:** `void`


OnAttachmentImageLoaded loads an image attachment asynchronously once the image control signals readiness, after validating that the sender is an `Image`, the `DataContext` is an `AttachmentDto` of kind `AttachmentKind.Image`, and the view model is a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md). It then fetches a bitmap via `GetOrDownloadImageAsync(msg, att)` using `_loadCts` and, if successful, assigns it to `image.Source`; if loading fails, a filename fallback is shown.

#### Remarks
This handler centralizes the lazy-loading of image attachments in the message UI and ensures the operation runs only for image attachments tied to a valid view model. It relies on validating the context before starting the asynchronous download and respects cancellation through `_loadCts` to avoid work when the view is no longer active.

#### Notes
- This is an `async void` event handler; exceptions are swallowed by the catch block, so consider adding diagnostics if you need runtime visibility.
- The method returns early if `_loadCts` is null; ensure `_loadCts` is initialized before attachments load.
- If the image fails to load, only a filename fallback is shown; there is no explicit user-visible error by default.

---

### OnAttachmentImagePointerPressed
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private async void OnAttachmentImagePointerPressed(object? sender, Avalonia.Input.PointerPressedEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `sender` | `object?` | — |
| `e` | `Avalonia.Input.PointerPressedEventArgs` | — |

**Returns:** `void`


Handles the left-click on an attachment image within a message item. It guards against non-left-clicks, non-image attachments, and mismatched data contexts, then loads the image bitmap via `GetOrDownloadImageAsync`. If successful, it locates the parent window, resolves the server URL, and constructs a `downloadAsync` callback that calls `ConnectionService.DownloadAttachmentAsync` to fetch the attachment. Finally, it creates an [`ImageViewerWindow`](ImageViewerWindow.axaml.cs.md) with the bitmap, file name, and the `downloadAsync` callback and shows it as a modal dialog.

#### Remarks
Bridges the message-item UI and the global image viewer by funneling attachment viewing through a single viewer window. It obtains the image, wires a server-aware download callback, and hands control to [`ImageViewerWindow`](ImageViewerWindow.axaml.cs.md), ensuring a consistent, modal viewing experience across message items while keeping network access isolated to the `ConnectionService` and related helpers like `ResolveServerUrl`.


---

### OnAuthorNamePointerPressed
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private async void OnAuthorNamePointerPressed(object? sender, Avalonia.Input.PointerPressedEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `sender` | `object?` | — |
| `e` | `Avalonia.Input.PointerPressedEventArgs` | — |

**Returns:** `void`


Handles the `OnAuthorNamePointerPressed` event on the author name within a message item. It guards against non-left-clicks and ensures the `DataContext` is a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md); when these conditions are met, it resolves the server URL and asynchronously opens the author's profile using `msg.Model.Author.Id`.

#### Remarks
By encapsulating the navigation logic here, the symbol isolates UI interaction from business logic and keeps the behavior tightly coupled to the view's binding context. It relies on `IsLeftClick(e)`, `ResolveServerUrl()`, and `OpenProfileAsync(msg.Model.Author.Id, serverUrl)` to determine when and how to navigate, making author-name clicks straightforward to reason about without pulling profile logic into other surfaces. Declared as `async void` because it is an event handler; this pattern is common in UI code but warrants careful in-method error handling to avoid unobserved exceptions.

#### Notes
- Async `void` event handlers can throw and crash the UI if awaited work fails; wrap the call in a `try`/`catch` to surface and handle failures gracefully.
- The behavior depends on the `DataContext` being a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) and the shape `msg.Model.Author.Id`; changes to the view model could affect this handler unless corresponding updates are made.

---

### OnChannelPointerPressed
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private void OnChannelPointerPressed(string channelName, PointerPressedEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `channelName` | `string` | — |
| `e` | `PointerPressedEventArgs` | — |

**Returns:** `void`


The `OnChannelPointerPressed` method handles a pointer press on a channel item within the message view. It only proceeds for left-button clicks and when the `DataContext` is a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md); it then resolves the current server URL, locates the corresponding [`ChannelViewModel`](../ViewModels/ChannelViewModel.cs.md) in the active server's `Channels` by a case-insensitive name match, and, if found, assigns that channel to `mainVm.Sidebar.SelectedChannel` to switch the active channel in the UI.

#### Remarks
This method acts as a small navigation bridge between the message UI and the sidebar's channel selection. By centralizing the mapping from a clicked channel name to the corresponding [`ChannelViewModel`](../ViewModels/ChannelViewModel.cs.md) in the active server, it avoids duplicating channel-switching logic in multiple UI surfaces and ensures a consistent selection behavior across the app.

#### Notes
- The handler returns early without user feedback if the current server cannot be resolved, the server isn't present in the sidebar, or no matching channel is found.
- The channel lookup uses `string.Equals` with `StringComparison.OrdinalIgnoreCase` to ignore case when matching `channelName` against channel names.

---

### OnContextMenuOpening
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private void OnContextMenuOpening(object? sender, System.ComponentModel.CancelEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `sender` | `object?` | — |
| `e` | `System.ComponentModel.CancelEventArgs` | — |

**Returns:** `void`


OnContextMenuOpening is an event handler that runs when the user opens the context menu for a message item. It validates that the current `DataContext` is a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) and that the surrounding [`MainWindowViewModel`](../ViewModels/MainWindowViewModel.cs.md) exists; if not, it cancels the opening by setting `e.Cancel = true`. It computes whether the message is remote via `!msg.Model.IsLocal`, determines if composing is allowed (`isRemote && mainVm.Chat.Composer.IsEditable`), and checks the server connection via `mainVm.Sidebar.GetServer(ResolveServerUrl())?.IsConnected ?? false`. Based on these booleans, it updates the visibility of context menu items: `ReplyMenuItem.IsVisible` and `MentionMenuItem.IsVisible` become true when composing is allowed; `ProfileMenuItem.IsVisible` is true only for remote messages on a connected server; `ActionsSeparator.IsVisible` is true when either composing is available or the profile item is visible; `CopyTextMenuItem.IsVisible` is true when the message content is shown (`msg.ShowContent`); `CopyIdMenuItem.IsVisible` is true for remote messages; `DeleteMenuItem.IsVisible` is true when the current main view model allows deleting the message (`mainVm.CanDeleteMessage(msg)`); and `DeleteSeparator.IsVisible` mirrors the delete item visibility. This yields a responsive, context-appropriate menu while guarding against invalid operations.

#### Remarks
This method centralizes the UI rules for the message context menu, ensuring a consistent user experience across local/remote messages and varying connection states. By deriving visibility from message state, composer status, and server connectivity, it prevents invalid actions and reduces duplication in the views. It also demonstrates how the UI layer coordinates with the view-model layer to reflect runtime capabilities.

#### Notes
- If `ResolveServerUrl()` cannot locate a connected server, remote-related actions (like copying the message ID or showing profile options) may be hidden to avoid misleading the user.
- The handler cancels the context menu opening when there is no valid [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) or [`MainWindowViewModel`](../ViewModels/MainWindowViewModel.cs.md), preventing exceptions in edge cases where the data context is unavailable.


---

### OnCopyIdMenuClick
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private async void OnCopyIdMenuClick(object? sender, RoutedEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `sender` | `object?` | — |
| `e` | `RoutedEventArgs` | — |

**Returns:** `void`


Responds to the copy-id action for a message item by reading the current `DataContext` as `[`MessageViewModel`](../ViewModels/MessageViewModel.cs.md)` and copying its identifier to the clipboard. It uses ``Guid.TryParse`` to detect a GUID; if successful it copies the normalized GUID string via ``id.ToString()``, otherwise it falls back to the unmodified ``msg.Model.Id``.

#### Remarks
The method centralizes the behavior of copying a message identifier from a UI item into the clipboard, handling both GUID-formatted IDs and arbitrary string IDs gracefully. By operating on the ``DataContext`` cast to `[`MessageViewModel`](../ViewModels/MessageViewModel.cs.md)` and targeting ``msg.Model.Id``, it cleanly bridges the UI action (copy-id) with the underlying model's identifier, making it a reusable piece of the message-item UI logic. Its asynchronous call to ``CopyToClipboardAsync`` ensures the clipboard operation does not block the UI thread, while the GUID parse fallback provides robustness when IDs are not strictly GUIDs.

#### Notes
- Async void event handlers can lead to unobserved exceptions; consider converting to ``async Task`` and wiring the task with proper exception handling if you require stronger reliability in error reporting.
- The parsing with ``Guid.TryParse`` guarantees that non-GUID IDs do not crash the method and are copied as-is.


---

### OnCopyTextMenuClick
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private async void OnCopyTextMenuClick(object? sender, RoutedEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `sender` | `object?` | — |
| `e` | `RoutedEventArgs` | — |

**Returns:** `void`


OnCopyTextMenuClick handles the user action of copying message text from the message view. It determines the source text by first taking the currently selected text from `MessageContent`; if nothing is selected, it falls back to the bound [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md)'s `DisplayContent`, and then copies the resulting string to the clipboard asynchronously via `CopyToClipboardAsync`.

#### Remarks
This event handler follows the MVVM pattern by deferring to the view model and the UI control to supply the text to copy, rather than embedding presentation details in the handler. It relies on the `DataContext` being a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) and on `MessageContent.SelectedText` to reflect user selection, ensuring a copy operation matches user intent. The actual copy operation is delegated to `CopyToClipboardAsync`, isolating the I/O boundary from UI logic.

#### Notes
- The use of an `async void` event handler can allow unhandled exceptions to surface and crash the UI if `CopyToClipboardAsync` throws; consider wrapping the call in a try-catch or adopting a non-void async pattern if feasible.

---

### OnDataContextChanged
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private void OnDataContextChanged(object? sender, EventArgs args)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `sender` | `object?` | — |
| `args` | `EventArgs` | — |

**Returns:** `void`


OnDataContextChanged is a private event handler that responds to changes in the view's `DataContext`. When the new context is a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) whose `Model.Id` matches the currently loaded message, it returns early to avoid unnecessary work. It then cancels any in-flight load via `_loadCts`, creates a new `CancellationTokenSource`, and resets `_loadedMessageId` to null. If the `DataContext` is a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md), it updates `_loadedMessageId`, renders the message content by calling `BuildMessageInlines` with `DisplayContent`, and, if a reply exists (`ReplyTo` is not null), updates the `ReplyQuote` text block with a single-line preview. The preview starts with the box-drawing character `└` (Unicode U+2514), followed by the reply sender and a truncated version of the reply content: `reply.Content.Replace('\n', ' ')[..Math.Min(100, reply.Content.Length)]`.


---

### OnDeleteMenuClick
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private async void OnDeleteMenuClick(object? sender, RoutedEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `sender` | `object?` | — |
| `e` | `RoutedEventArgs` | — |

**Returns:** `void`


OnDeleteMenuClick is a private event handler wired to the delete action of a message item. When the user selects the delete option, it retrieves the main window view model via `GetMainWindowViewModel()` and, if the current `DataContext` is a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) (captured as `msg`) and the main VM is available, it calls `DeleteMessageAsync(msg)` on the main VM to remove the message asynchronously.

#### Remarks
Concretely, this symbol acts as the UI-to-VM bridge for deleting a single message. By delegating to the central deletion workflow exposed by the main view model, it ensures that deletion adheres to the application's canonical flow (including any persistence, notifications, or undo behavior implemented there) and keeps the per-item view decoupled from business logic. This pattern supports a clean MVVM separation where item-level interactions funnel through a shared, testable command path.

#### Notes
- The method is `async void`, which is acceptable for event handlers but means exceptions from [`DeleteMessageAsync`](../ViewModels/MainWindowViewModel.cs.md) could propagate to the synchronization context if not handled inside the downstream method.
- If the `DataContext` is not a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) or `GetMainWindowViewModel()` returns `null`, this handler performs no operation (silent no-op). Changes to the data context type or the main VM acquisition can alter behavior and should be guarded by tests.


---

### OnMentionMenuClick
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private void OnMentionMenuClick(object? sender, RoutedEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `sender` | `object?` | — |
| `e` | `RoutedEventArgs` | — |

**Returns:** `void`


OnMentionMenuClick is a private event handler for the message-item mention menu. When triggered, it checks that the control's `DataContext` is a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) and, if so, forwards the author's username (`AuthorUsername`) to the central chat composer via `InsertMention`.

#### Remarks
OnMentionMenuClick serves as glue between the per-item UI and the chat-writing flow. It isolates the action so the message item does not need to know about the global chat pipeline, and it safely no-ops if the main window view model is unavailable. The implementation relies on [`Chat`](../ViewModels/MainWindowViewModel.cs.md) and `Composer` being initialized within the main window's view model.

#### Notes
- The line `this.GetMainWindowViewModel()?.Chat.Composer.InsertMention(...)` assumes [`Chat`](../ViewModels/MainWindowViewModel.cs.md) and `Composer` are non-null; if either is null, a `NullReferenceException` could occur even though the outer call is guarded by the null-conditional on the view model.

---

### OnProfileMenuClick
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private void OnProfileMenuClick(object? sender, RoutedEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `sender` | `object?` | — |
| `e` | `RoutedEventArgs` | — |

**Returns:** `void`


Handles the profile menu click by verifying the current `DataContext` is a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) and, when so, starts a background navigation to the author's profile by calling `OpenProfileAsync(msg.AuthorUsername, ResolveServerUrl())` without awaiting the task.

#### Remarks
This method acts as a thin glue between the UI event and the navigation logic. By pattern-matching the `DataContext` to [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) and then delegating to `OpenProfileAsync`, it preserves MVVM separation of concerns: the view handles the event, the view-model/service performs the actual profile navigation. The `_ =` discard signals a fire-and-forget intent to keep the UI responsive; any exceptions should be handled within `OpenProfileAsync` or be observed by the app's global error handling.

#### Notes
- Fire-and-forget invocation may leave exceptions unobserved; ensure `OpenProfileAsync` handles errors or propagate errors to the caller if you need failure feedback.

---

### OnReplyMenuClick
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private void OnReplyMenuClick(object? sender, RoutedEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `sender` | `object?` | — |
| `e` | `RoutedEventArgs` | — |

**Returns:** `void`


The `OnReplyMenuClick` method acts as the UI glue for initiating a reply to a specific message. When the reply menu is clicked, it fetches the [`MainWindowViewModel`](../ViewModels/MainWindowViewModel.cs.md) via `GetMainWindowViewModel()`, verifies that the current `DataContext` is a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) (captured as `msg`), and, if a valid [`MainWindowViewModel`](../ViewModels/MainWindowViewModel.cs.md) exists, assigns `mainVm.Chat.Composer.ReplyTarget` to `msg` and calls `mainVm.Chat.Composer.RequestFocus()` to move the cursor into the composer.

#### Remarks
This method encapsulates the interaction between the message item view and the chat composer, centralizing the logic needed to start a reply. By gating the operation with a non-null [`MainWindowViewModel`](../ViewModels/MainWindowViewModel.cs.md) and a `DataContext` of type [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md), it keeps the flow resilient to view-model state and binding changes while minimizing side effects elsewhere in the UI. It is a small, purpose-built handler that preserves a clean separation between the view and the composing state.

#### Notes
- The operation silently no-ops if the `DataContext` is not a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) or if `GetMainWindowViewModel()` returns `null`, avoiding exceptions during menu interaction.
- It relies on the expectations that `mainVm.Chat` and `mainVm.Chat.Composer` exist and that `ReplyTarget` can be assigned to the clicked message, after which `RequestFocus()` attempts to focus the composer for immediate typing.

---

### OnReplyPointerPressed
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private void OnReplyPointerPressed(object? sender, Avalonia.Input.PointerPressedEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `sender` | `object?` | — |
| `e` | `Avalonia.Input.PointerPressedEventArgs` | — |

**Returns:** `void`


OnReplyPointerPressed handles pointer-pressed events on a message item view. It acts only for left-button clicks when the DataContext is a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md); when those conditions are met, it retrieves the application's main window view model and assigns the clicked message as the reply target in the chat composer. In other words, this method wires a user selecting a message to the action of preparing a reply to that message.

#### Source Code
```csharp
private void OnReplyPointerPressed(object? sender, Avalonia.Input.PointerPressedEventArgs e)
    {
        if (!IsLeftClick(e) || DataContext is not MessageViewModel msg)
            return;

        MainWindowViewModel? mainVm = this.GetMainWindowViewModel();
        if (mainVm is null)
            return;

        mainVm.Chat.Composer.ReplyTarget = msg;
    }
```

#### Dependencies
- Avalonia
- Input
- Chat
- Composer

#### Dependency APIs (verified signatures)
The REAL, parser-verified API surface of this symbol's collaborators:

- property [`Chat`](../ViewModels/MainWindowViewModel.cs.md) (`src/Decho/ViewModels/MainWindowViewModel.cs`)
- property `Composer` (`src/Decho/ViewModels/ChatViewModel.cs`)


---

### OnReplyQuotePointerPressed
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private void OnReplyQuotePointerPressed(object? sender, Avalonia.Input.PointerPressedEventArgs e)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `sender` | `object?` | — |
| `e` | `Avalonia.Input.PointerPressedEventArgs` | — |

**Returns:** `void`


When a user clicks the reply-quote in a message, the `OnReplyQuotePointerPressed` handler navigates to the original quoted message, potentially switching to the channel that contains it. It defensively exits on a non-left click, a missing `DataContext` or a null `ReplyTo`, then resolves the server context, locates the appropriate [`ChannelViewModel`](../ViewModels/ChannelViewModel.cs.md) by matching the message's channel name, and finally jumps to the quoted message using the `JumpToReply` call with an indicator of whether a channel switch occurred.

#### Remarks
This method encapsulates cross-channel navigation for quoted replies within the MVVM structure: it traverses from the UI element to the [`MainWindowViewModel`](../ViewModels/MainWindowViewModel.cs.md), uses the [`Sidebar`](../ViewModels/MainWindowViewModel.cs.md) to locate the [`ServerViewModel`](../ViewModels/ServerViewModel.cs.md), and then selects the target [`ChannelViewModel`](../ViewModels/ChannelViewModel.cs.md) before invoking `JumpToReply`. It intentionally performs early returns to keep the UI responsive and to avoid exceptions when any prerequisite (server, channel, or message context) is missing. The approach ensures a seamless user experience by switching channels only when necessary and then revealing the original message target.

#### Notes
- The navigation is a no-op if the left-click condition fails, the message context is unavailable, or the reply target cannot be resolved.
- If the target channel differs from the current one, the handler updates `SelectedChannel` before jumping.
- The target message identifier is derived from `msg.ReplyTo.MessageId` via `ToString("N")`, producing a canonical GUID format without dashes.

---

### OpenProfileAsync
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private async Task OpenProfileAsync(string username, string serverUrl)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `username` | `string` | — |
| `serverUrl` | `string` | — |

**Returns:** `Task`


OpenProfileAsync is an asynchronous helper that opens a user’s profile by obtaining the active [`MainWindowViewModel`](../ViewModels/MainWindowViewModel.cs.md) via `GetMainWindowViewModel()`. If the VM is present, it delegates to `MainWindowViewModel.ShowProfileAsync` with `serverUrl` and `username` and awaits the operation; otherwise, it returns early to avoid navigation when the VM isn’t available.

#### Remarks
OpenProfileAsync acts as a small bridge that funnels profile navigation through the view model, keeping the UI code separate from navigation logic and centralizing behavior in the VM. The null-check guards against null reference exceptions when the main window context isn’t established, which can occur in early startup or edge cases where the VM hasn't been created yet. This makes navigation more predictable and testable by isolating it behind the VM method.

#### Notes
- No user feedback is provided if the main window VM is unavailable; this is effectively a no-op.

---

### OpenUrl
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private static void OpenUrl(string url)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `url` | `string` | — |

**Returns:** `void`


OpenUrl opens the specified `url` by delegating to the OS shell to launch the default browser via `Process.Start(new ProcessStartInfo(url) { UseShellExecute = true })`. If the operation fails, the exception is swallowed by the catch block, so calling code remains responsive without surfacing an error to the user.

#### Remarks
OpenUrl centralizes external navigation for the view layer, encapsulating the platform-specific behavior of launching a URL and hiding errors to avoid UI disruption. It provides a single, consistent way to open links from the UI without duplicating boilerplate across callers.

#### Notes
- Silently swallowing exceptions means failures to open URLs won't surface to the user; consider logging or a fallback if feedback is required.
- No URL validation is performed before launching; ensure the `url` value is well-formed to avoid unnecessary exceptions.
- Behavior depends on the OS and environment; in some contexts a default browser may not be available, or shell-URL launching may behave differently.

---

### ResolveServerUrl
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** method

```csharp
private string ResolveServerUrl()
```

**Returns:** `string`


Resolves the server URL to display for a message item by selecting the most relevant source of truth: if the control’s `DataContext` is a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md), it uses that view model’s `ServerUrl`; if that is null, it falls back to the current server URL from the main window's chat context (`MainWindowViewModel.Chat.CurrentServerUrl`). If neither source provides a value, it returns an empty string. This centralizes the UI’s server-context resolution and avoids duplicating fallback logic across bindings.

#### Remarks
This method encapsulates the boundary between a message’s own server context and the application's global chat state. It relies on `GetMainWindowViewModel()` to obtain the [`MainWindowViewModel`](../ViewModels/MainWindowViewModel.cs.md) and gracefully handles missing data by returning an empty string rather than raising errors. By localizing this logic, it simplifies maintenance and ensures consistent server display for message items.

#### Notes
- If `DataContext` is not a [`MessageViewModel`](../ViewModels/MessageViewModel.cs.md) (or is null), the method returns `""`, avoiding UI crashes when the item isn’t a message item.
- The null-safe chain (`msg.ServerUrl ?? mainVm?.Chat.CurrentServerUrl ?? string.Empty`) ensures no exceptions occur if `mainVm` or [`Chat`](../ViewModels/MainWindowViewModel.cs.md) are unavailable; the UI simply shows nothing in that case.

---

### ChannelRegex
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** field

```csharp
private static readonly Regex ChannelRegex = new(@"(?<!\w)#([\w-]+)", RegexOptions.Compiled)
```


ChannelRegex is a private static readonly field of type `Regex` that stores a compiled pattern `(?<!\\w)#([\\w-]+)` used to detect channel references in message text. The negative lookbehind ensures the `#` is not part of a larger word, and the capture group yields the channel name consisting of word characters or hyphens. Because the field is static and readonly, a single shared `Regex` instance is reused across all uses, avoiding repeated allocations and regex compilation during message processing.

#### Remarks
This field provides a centralized, reusable matcher for channel mentions, enabling consistent highlighting or linking of channels in the UI without duplicating parsing logic. Placing the matcher as a private static field keeps the parsing detail encapsulated within the view code and ensures efficient reuse across multiple message items.

#### Notes
- Be aware that `RegexOptions.Compiled` can incur an upfront JIT cost; the tradeoff is faster per-match execution after the first use. Also, as a static field, the compiled regex will stay resident for the lifetime of the process, contributing to memory usage.

---

### MentionRegex
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** field

```csharp
private static readonly Regex MentionRegex = new(@"@(\w+)", RegexOptions.Compiled)
```


This private, precompiled `Regex` detects user mentions in message text by matching an '@' followed by one or more word characters, capturing the username in the first group. The `MentionRegex` field, a `static readonly` instance of `Regex`, is used by the UI rendering path (in `MessageItemView.axaml.cs`) to identify mentions for highlighting or linking during display.

#### Remarks
Centralizing the pattern in a private static field avoids repeated compilation and ensures consistent mention detection across the view logic. The precompiled instance improves rendering performance by reducing allocations during frequent message processing. Keeping the field private encapsulates parsing behavior in the UI layer, preventing external consumers from depending on internal detection rules.

#### Notes
- The field is private and not accessible outside its declaring type; reuse requires either exposing a controlled API or extracting a shared utility.
- In .NET, the pattern uses `\w` for word characters; if usernames may include additional characters, you may need to broaden the expression.

---

### UrlRegex
> **File:** `src/Decho/Views/MessageItemView.axaml.cs`  
> **Kind:** field

```csharp
private static readonly Regex UrlRegex = new(@"https?://[^\s]+", RegexOptions.Compiled)
```


UrlRegex is a private static readonly `Regex` used to detect HTTP or HTTPS URLs in text. It uses the pattern `https?://[^\\s]+` and is compiled via `RegexOptions.Compiled` for performance, enabling the UI to identify links in `MessageItemView.axaml.cs` without re-building the regex on every use.

#### Remarks
UrlRegex centralizes the URL-detection logic for the message item rendering. Having a single, shared `Regex` instance reduces allocations and avoids repeated compilation, which is valuable in the UI rendering path where text is scanned for links. Keeping this field private reinforces encapsulation and allows the class to evolve its URL-matching strategy in one place.

#### Notes
- The matcher defined by `UrlRegex` will include trailing punctuation (such as a period or comma); consider stripping trailing punctuation after a match if strict URL extraction is required.

---