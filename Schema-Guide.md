# Introduction

**Hexagon** is a roleplay framework library for s&box (Source 2, C#). It is the successor to NutScript and Helix from Garry's Mod, rebuilt from the ground up for s&box's Scene/Component architecture.

A **schema** is a separate s&box Game project that references the Hexagon library to create a specific RP gamemode. Hexagon provides the underlying systems; your schema defines the content, rules, and flavor of your server.

The framework handles:

- **Characters** -- multi-character system with custom data fields
- **Factions & Classes** -- organizational groups with per-faction classes
- **Items & Inventory** -- grid-based inventory with item definitions and instances
- **Chat** -- class-based chat routing (IC, OOC, yell, whisper, etc.)
- **Commands** -- typed argument parsing, permission-gated commands
- **Permissions** -- flag-based character permissions with extensible checks
- **Currency** -- money management with hooks and physical currency items
- **Attributes** -- character stats with a boost/debuff system
- **Doors** -- lockable doors with ownership hierarchies
- **Storage** -- world containers backed by persistent inventories
- **Vendors** -- buy/sell NPCs with item catalogs
- **UI** -- full default Razor panel set (all overridable)
- **Logging** -- date-partitioned server logs for admin review
- **Persistence** -- automatic database-backed saving (FileSystem.Data + in-memory cache)

---

# Getting Started

### Project Setup

1. Create a new **s&box Game** project in the s&box editor.
2. Add **Hexagon** as a library reference in your project settings.
3. Add a single `HexagonFramework` component to any GameObject in your scene.

**Minimal scene setup:**

```
Scene
  +-- HexagonFramework (Component)   <-- the only component you need
  +-- Main Camera
  +-- Directional Light
  +-- Map
```

That's it. One component. Everything else is auto-created: player spawning, UI panels, chat, networking -- all of it.

**What happens automatically:**

- **All systems**: `HexagonFramework` bootstraps everything on startup -- `HexGameManager` (player connections), `HexChatComponent` (chat RPCs), `HexInventoryComponent` (inventory sync), `HexModelHandler` (clothing/model), and a `ScreenPanel` with all default UI panels.
- **Player setup**: Players connect as invisible networking objects. When a character is loaded, Hexagon builds the full player body with `PlayerController` (WASD movement, mouse look, USE key), a citizen model, and a `Dresser` that auto-applies Steam avatar clothing.
- **UI setup**: Auto-creates `HexUIManager` and all default panels (CharacterSelect, CharacterCreate, HUD, Chat, Inventory, Storage, Vendor, Scoreboard, DeathScreen, and more).

**Custom player prefab (optional):**

If you want full control over the player body, manually add `HexGameManager` to the HexagonFramework GameObject and assign a prefab to `HexGameManager.PlayerPrefab`. Since `HexagonFramework` uses `GetOrAddComponent`, it won't duplicate it.

**Custom UI (optional):**

To override a default panel, create your own `PanelComponent` implementing `IHexPanel` with the same `PanelName` (e.g. `"CharacterSelect"`) on any GameObject in your scene. The framework automatically detects the override and disables its default -- no configuration needed.

### Minimum Required Code

At minimum, your schema needs two things:

1. **A `HexCharacterData` subclass** -- defines what data your characters store.
2. **A `[HexPlugin]` class** (recommended) -- registers factions, items, config, and hooks.

```csharp
// MyCharacter.cs
namespace MySchema;

public class MyCharacter : HexCharacterData
{
    [CharVar( Default = "John Doe", MinLength = 3, MaxLength = 64, Order = 1, ShowInCreation = true )]
    public string Name { get; set; }

    [CharVar( Default = "A mysterious stranger.", MinLength = 16, MaxLength = 512, Order = 2, ShowInCreation = true )]
    public string Description { get; set; }

    [CharVar( Order = 3, ShowInCreation = true )]
    public string Model { get; set; }

    [CharVar( Local = true, Default = 0 )]
    public int Money { get; set; }
}
```

```csharp
// MyPlugin.cs
namespace MySchema;

[HexPlugin( "My Schema", Description = "My custom RP schema", Author = "Me", Version = "1.0", Priority = 50 )]
public class MyPlugin : IHexPlugin
{
    public void OnPluginLoaded()
    {
        // Register factions, items, config, attach hooks, etc.
    }

    public void OnPluginUnloaded() { }
}
```

Once your scene loads and `HexagonFramework` initializes, Hexagon discovers your `HexCharacterData` subclass via `TypeLibrary` and your `[HexPlugin]` class automatically.
