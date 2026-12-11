# Onboarding — Stone-Red-Code/Decho

> *A curated reading path through this codebase for new contributors. Work through the stops in order.*

This reading path gets a new engineer from zero to ready-to-contribute in Decho. Start by absorbing the high-level collaboration pattern and where state lives, then inspect the process that wires the app at startup, read the core services that implement business behavior, review the persistence/contract shapes, and finally see the conventional homes for new code so you can make your first change with confidence.

## Stop 1: What this project is
At this stop skim the auto-generated architecture overview to pick up the system's collaboration pattern, the main components, and where state lives. Read the [Architecture](Architecture.md) overview; it’s the single source that highlights the major boundaries and how the pieces interact so you can orient every subsequent file you open.

## Stop 2: Where execution starts
This stop shows you the application's entry point and startup wiring so you can follow how dependencies and middleware are registered and how incoming work flows into the app. Open [Program.cs](../Code/src/Decho/Program.cs.md) (the internal static class Program) to see the top-level composition and the place to look when you want to change DI registrations, hosted services, or the request pipeline.

## Stop 3: Where the business logic lives
Here you’ll meet the concrete service types that do the project’s work behind the ingress layer; these are the units you’ll most often extend or test. Read the service implementations: [AttachmentService](../Code/src/Decho/Services/AttachmentService.cs.md) (internal sealed class AttachmentService : IAttachmentService), [AvatarService](../Code/src/Decho/Services/AvatarService.cs.md) (internal sealed class AvatarService : IAvatarService), [ChannelService](../Code/src/Decho/Services/ChannelService.cs.md) (internal sealed class ChannelService : IChannelService), [ConfigPersistenceService](../Code/src/Decho/Services/ConfigPersistenceService.cs.md) (internal sealed class ConfigPersistenceService : IConfigPersistenceService), and the [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) file (which exposes the public sealed class ChannelJoinResult). Together these files implement the core behavior the rest of the app invokes.

## Stop 4: Where state lives
This stop points you at the persistence and contract shapes so you understand what the system stores and returns. Inspect [ConnectionService](../Code/src/Decho/Services/ConnectionService.cs.md) for the public sealed class ChannelJoinResult — this file is where connection-related result/contact shapes are defined and is a useful entry when tracing how state or results cross service boundaries.

## Stop 5: Where to put new code
Learn the conventional homes for contributions by example so your first patch lands in the right folder and follows established patterns. Look at the view-model surface with [AutocompleteController](../Code/src/Decho/ViewModels/AutocompleteController.cs.md) (public sealed class AutocompleteController(IEnumerable<AutocompleteProvider> providers) : ViewModelBase) to see where UI-facing controllers live, and at [AttachmentService](../Code/src/Decho/Services/AttachmentService.cs.md) to see how service implementations are organized under Services; these exemplars show the project’s modal folder-per-role conventions.

## Next steps
Run the development server locally: start by reading [Architecture](Architecture.md) to orient yourself, then open [Program.cs](../Code/src/Decho/Program.cs.md) and launch the app so you can observe startup logs and exercise endpoints before making your first small change.

---
*Synthesised by AurionDocs on 2026-12-07 23:23:38 UTC*
