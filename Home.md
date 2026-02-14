# Hexagon

**Hexagon** is a roleplay framework library for s&box (Source 2, C#). It is the successor to [NutScript](https://github.com/NutScript/NutScript) and [Helix](https://github.com/NebulousCloud/helix) from Garry's Mod, rebuilt from the ground up for s&box's Scene/Component architecture.

A **schema** is a separate s&box Game project that references the Hexagon library to create a specific RP gamemode. Hexagon provides the underlying systems; your schema defines the content, rules, and flavor of your server.

## Schema Developer Guide

Start here if you're building a schema.

- [[Getting Started|Schema-Guide]] -- Project setup and first steps
- [[Characters]] -- Multi-character system with custom data fields
- [[Factions and Classes|Factions-and-Classes]] -- Organizational groups with per-faction classes
- [[Items]] -- Item definitions and custom item types
- [[Inventory]] -- Grid-based inventory system
- [[Plugins]] -- Plugin architecture for modular features
- [[Chat]] -- Class-based chat routing (IC, OOC, yell, whisper)
- [[Commands]] -- Typed argument parsing, permission-gated commands
- [[Permissions]] -- Flag-based character permissions
- [[Currency]] -- Money management with hooks
- [[Attributes]] -- Character stats with boost/debuff system
- [[World Interaction|World-Interaction]] -- Doors, storage, vendors
- [[UI Customization|UI-Customization]] -- Default Razor panels (all overridable)
- [[Configuration]] -- Server and schema configuration
- [[Events and Hooks|Events-and-Hooks]] -- Event system and listener interfaces
- [[Logging]] -- Date-partitioned server logs
- [[Complete Example|Complete-Example]] -- Full working schema

## API Reference

Full public API surface, auto-generated from source code.

- [[Hexagon.Core|API-Hexagon.Core]] -- Framework entry point, events, plugins
- [[Hexagon.Characters|API-Hexagon.Characters]] -- Character data, runtime, networking
- [[Hexagon.Factions|API-Hexagon.Factions]] -- Factions and classes
- [[Hexagon.Items|API-Hexagon.Items]] -- Item definitions and instances
- [[Hexagon.Items.Bases|API-Hexagon.Items.Bases]] -- Built-in item base classes
- [[Hexagon.Inventory|API-Hexagon.Inventory]] -- Inventory management
- [[Hexagon.Chat|API-Hexagon.Chat]] -- Chat classes and routing
- [[Hexagon.Commands|API-Hexagon.Commands]] -- Command definitions and parsing
- [[Hexagon.Permissions|API-Hexagon.Permissions]] -- Permission checks
- [[Hexagon.Currency|API-Hexagon.Currency]] -- Currency operations
- [[Hexagon.Attributes|API-Hexagon.Attributes]] -- Attribute definitions and boosts
- [[Hexagon.Config|API-Hexagon.Config]] -- Configuration system
- [[Hexagon.Logging|API-Hexagon.Logging]] -- Log manager
- [[Hexagon.Doors|API-Hexagon.Doors]] -- Door system
- [[Hexagon.Storage|API-Hexagon.Storage]] -- World storage containers
- [[Hexagon.Vendors|API-Hexagon.Vendors]] -- Vendor buy/sell system
- [[Hexagon.UI|API-Hexagon.UI]] -- UI manager and panels
- [[Hexagon.Persistence|API-Hexagon.Persistence]] -- Database manager
- [[Hexagon.Schema|API-Hexagon.Schema]] -- Skeleton schema reference
- [[Listener Interfaces|API-Listener-Interfaces]] -- All hook/event interfaces
