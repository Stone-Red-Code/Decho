# Cryptography

> Provides cryptographic services used for securing data and operations. Includes interfaces and concrete implementations.

*Figure: How Cryptography works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
sequenceDiagram
participant App
participant App_axaml_cs as App.axaml.cs
participant ICryptoService
participant ICryptoService_cs as ICryptoService.cs
participant CryptoService
participant CryptoService_cs as CryptoService.cs

App->>App_axaml_cs: initialize
activate App_axaml_cs
App_axaml_cs->>ICryptoService_cs: reference ICryptoService
activate ICryptoService_cs
ICryptoService_cs-->>App_axaml_cs: provide interface contract
deactivate ICryptoService_cs
App_axaml_cs->>CryptoService_cs: depend on CryptoService implementation
activate CryptoService_cs
CryptoService_cs->>CryptoService: instantiate CryptoService
activate CryptoService
CryptoService->>ICryptoService: implements ICryptoService
CryptoService-->>CryptoService_cs: implementation ready
deactivate CryptoService
CryptoService_cs-->>App_axaml_cs: provide CryptoService as ICryptoService
deactivate CryptoService_cs
App_axaml_cs->>CryptoService: use cryptographic service
activate CryptoService
CryptoService-->>App_axaml_cs: perform crypto operation and return result
deactivate CryptoService
deactivate App_axaml_cs
```

This guide explains the small cryptography surface in the app: an interface that expresses per-server, per-channel crypto state and a concrete service that implements it, plus the application bootstrap that composes those services into the running UI. Understanding these three files shows where channel keys are recorded, how callers should query for them safely, and how the app wires the crypto service into the dependency graph so the UI and other components can consume it.

## CryptoService.cs
Implements cryptographic operations used by the app.

The [CryptoService](../Code/src/Decho/Services/CryptoService.cs.md) class is a thin implementation of the [ICryptoService](../Code/src/Decho/Services/ICryptoService.cs.md) contract that centralizes per-server and per-channel encryption state. Concretely, it uses an injected connection lookup to resolve a server entry by serverUrl and then delegates to that entry's manager/room-keys component to perform operations such as MarkChannelEncrypted, HasKey, or TryGetKey for a channel. Its methods are intentionally defensive: when the server entry cannot be found the implementation either no-ops (for marking a channel encrypted) or returns failure (for Has/ TryGet-style queries), so callers do not need to handle exceptions for a missing server. Relationship: CryptoService implements [ICryptoService](../Code/src/Decho/Services/ICryptoService.cs.md) and is consumed by [App.axaml.cs](../Code/src/Decho/App.axaml.cs.md).

## ICryptoService.cs
Defines cryptographic service contract.

The [ICryptoService](../Code/src/Decho/Services/ICryptoService.cs.md) interface specifies the surface for managing channel-scoped cryptographic state keyed by serverUrl and channelName. It exposes operations to mark a channel as encrypted, check whether a channel key exists, and attempt to retrieve the room key (an out parameter that may be null). The interface intentionally abstracts storage and retrieval details so higher-level messaging or transport components can remain agnostic to where keys are kept; implementations can be swapped for testing or different storage mechanisms. Relationship: the interface is implemented by [CryptoService](../Code/src/Decho/Services/CryptoService.cs.md) and is used by [App.axaml.cs](../Code/src/Decho/App.axaml.cs.md).

## App.axaml.cs
`App` collaborates directly with `CryptoService` and other members of this topic (2 dependency links).

The [App](../Code/src/Decho/App.axaml.cs.md) class is the Avalonia composition root: it boots the framework, builds a service graph via a Locator, and constructs the main window with its view model as DataContext. As part of that composition it registers services (including the crypto service implementation behind [ICryptoService](../Code/src/Decho/Services/ICryptoService.cs.md)) so UI and other components can obtain the crypto surface through dependency resolution rather than depending on concrete types. App also ensures proper disposal of resources on exit. Relationship: App depends on [CryptoService](../Code/src/Decho/Services/CryptoService.cs.md) and [ICryptoService](../Code/src/Decho/Services/ICryptoService.cs.md).

How the pieces fit

The app composition root ([App.axaml.cs](../Code/src/Decho/App.axaml.cs.md)) registers and exposes an [ICryptoService](../Code/src/Decho/Services/ICryptoService.cs.md) implementation so UI and messaging code can request encryption state without knowing storage details. The concrete [CryptoService](../Code/src/Decho/Services/CryptoService.cs.md) acts as a facade: it resolves a server entry and delegates to that entry's room-key manager to mark channels encrypted or to check/return keys, returning safe failure values when the server is unknown. This keeps key lookup and state-change behavior centralized and predictable while letting the rest of the app remain implementation-agnostic and easier to test.

---
*Covers 3 of 3 source files identified for this topic.*

*Synthesised by AurionDocs on 2026-12-07 23:18:47 UTC*
