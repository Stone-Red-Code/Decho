# ChannelService

> **File:** `src/Decho/Services/ChannelService.cs`  
> **Kind:** class

*Figure: How ChannelService works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
flowchart TB
A["ChannelService.JoinWithCryptoAsync called"]
B["Call ICryptoService.GetChannelCryptoAsync"]
C{"Is crypto present and IsEncrypted?"}
D["Mark channel encrypted in IConnectionStore/ServerConnection"]
E["Prepare wirePassword"]
F["Call JoinChannelAsync and get ChannelJoinResult"]
G{"Encrypted and no channel key and password provided?"}
H["Call UnlockRoomKeyAsync and get unlockResult"]
I{"unlockResult.History.Count > 0?"}
J["Replace result with unlockResult"]
K["Return ChannelJoinResult"]

A --> B
B --> C
C -->|"yes"| D
C -->|"no"| E
D --> E
E --> F
F --> G
G -->|"yes"| H
G -->|"no"| K
H --> I
I -->|"yes"| J
I -->|"no"| K
J --> K
```

```csharp
internal sealed class ChannelService : IChannelService
```


ChannelService is an internal sealed class that coordinates channel-related operations for a connected user. It implements [`IChannelService`](IChannelService.cs.md) and delegates storage to `_store` (an [`IConnectionStore`](IConnectionStore.cs.md)) and cryptographic operations to `_crypto` (an [`ICryptoService`](ICryptoService.cs.md)). Through its dependencies, it creates channels, joins channels, and manages encrypted rooms by orchestrating server API calls, key derivation, and local room-key storage. The class encapsulates the end-to-end flow for both plaintext and password-protected channels: when a channel is encrypted, it marks the channel as encrypted, derives a room key from a password, wraps and transports that key, stores it locally, and optionally unlocks the room during join to reveal the history as [`MessageModel`](../Models/MessageModel.cs.md)s. The public surface includes `JoinWithCryptoAsync`, `CreateChannelAsync`, and `JoinChannelAsync`, which compose [`ChannelJoinResult`](ConnectionService.cs.md) and `ChannelDto` results from lower-level operations and cryptographic helpers such as `RoomCrypto` and `MessageModelFromDto`.