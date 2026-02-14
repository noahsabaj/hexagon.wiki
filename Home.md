# Hexagon

**Hexagon** is a roleplay framework library for s&box (Source 2, C#). It is the successor to [NutScript](https://github.com/NutScript/NutScript) and [Helix](https://github.com/NebulousCloud/helix) from Garry's Mod, rebuilt from the ground up for s&box's Scene/Component architecture.

A **schema** is a separate s&box Game project that references the Hexagon library to create a specific RP gamemode. Hexagon provides the underlying systems; your schema defines the content, rules, and flavor of your server.

## Quick Start

Add `HexagonFramework` to any GameObject in your scene. That's it -- one component, everything auto-initializes.

```
Scene
  +-- HexagonFramework (Component)
  +-- Main Camera
  +-- Directional Light
  +-- Map
```

Then define your character data, factions, items, and plugins. See **[[Getting Started|Schema-Guide]]** for the full walkthrough.

## Schema Developer Guide

- **[[Getting Started|Schema-Guide]]** -- Project setup, scene configuration, your first schema
- **[[Characters|Characters]]** -- Multi-character system with custom [CharVar] data fields
- **[[Factions & Classes|Factions-and-Classes]]** -- Data-driven faction/class definitions as GameResource assets
- **[[Items|Items]]** -- Item definitions (weapons, bags, outfits, ammo, currency) with virtual methods
- **[[Inventory|Inventory]]** -- Grid-based inventory with drag-drop and container nesting
- **[[Plugins|Plugins]]** -- Extend the framework with [HexPlugin] classes or s&box addon packages
- **[[Chat|Chat]]** -- Pluggable chat classes (IC, OOC, whisper, yell, /me, /it, /roll)
- **[[Commands|Commands]]** -- Typed argument parsing with permission checks
- **[[Permissions|Permissions]]** -- Flag-based character permissions with extensible hooks
- **[[Currency|Currency]]** -- Configurable money system with physical currency items
- **[[Attributes|Attributes]]** -- Character stats with boost/debuff system
- **[[World Interaction|World-Interaction]]** -- Doors, storage containers, vendors (IPressable interface)
- **[[UI Customization|UI-Customization]]** -- Override default panels or add your own
- **[[Configuration|Configuration]]** -- Server-side config options
- **[[Events & Hooks|Events-and-Hooks]]** -- Fire, permission-gate, and value-reduce event patterns
- **[[Logging|Logging]]** -- Date-partitioned server logs for admin review
- **[[Complete Example|Complete-Example]]** -- Full HL2RP-style schema reference

## API Reference

Full public API surface, auto-generated from source code.

- [[Hexagon.Core|API-Hexagon.Core]]
- [[Hexagon.Attributes|API-Hexagon.Attributes]]
- [[Hexagon.Characters|API-Hexagon.Characters]]
- [[Hexagon.Chat|API-Hexagon.Chat]]
- [[Hexagon.Commands|API-Hexagon.Commands]]
- [[Hexagon.Config|API-Hexagon.Config]]
- [[Hexagon.Currency|API-Hexagon.Currency]]
- [[Hexagon.Doors|API-Hexagon.Doors]]
- [[Hexagon.Factions|API-Hexagon.Factions]]
- [[Hexagon.Interaction|API-Hexagon.Interaction]]
- [[Hexagon.Inventory|API-Hexagon.Inventory]]
- [[Hexagon.Items|API-Hexagon.Items]]
- [[Hexagon.Items.Bases|API-Hexagon.Items.Bases]]
- [[Hexagon.Logging|API-Hexagon.Logging]]
- [[Hexagon.Permissions|API-Hexagon.Permissions]]
- [[Hexagon.Persistence|API-Hexagon.Persistence]]
- [[Hexagon.Storage|API-Hexagon.Storage]]
- [[Hexagon.UI|API-Hexagon.UI]]
- [[Hexagon.Vendors|API-Hexagon.Vendors]]
- [[Listener Interfaces|API-Listener-Interfaces]]
