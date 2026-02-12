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
3. Set up your scene with the following components:

**Minimal scene setup:**

```
Scene
  +-- Hexagon (GameObject)
  |     +-- HexagonFramework (Component)
  |     +-- HexGameManager (Component)
  +-- NetworkHelper (Component) -- s&box built-in, creates lobby on Play
  +-- CameraComponent -- required by PlayerController
  +-- DirectionalLight
  +-- Floor/Ground -- something to stand on
```

That's it. No PlayerPrefab, no ScreenPanel, no manual panel placement needed.

The `HexagonFramework` component bootstraps all Hexagon systems on `OnStart()`. The `HexGameManager` handles player spawning and tracks connected players.

**What happens automatically:**

- **Player setup**: When no `PlayerPrefab` is assigned on HexGameManager, Hexagon creates a default first-person player with `PlayerController` (WASD movement, mouse look, USE key interaction), a citizen model, and a `Dresser` that auto-applies the player's Steam avatar clothing.
- **UI setup**: On initialization, Hexagon auto-creates a `ScreenPanel` root with `HexUIManager` and all 9 default panels (CharacterSelect, CharacterCreate, HUD, Chat, Inventory, Storage, Vendor, Scoreboard, DeathScreen).
- **Character model**: When a character loads, `HexModelHandler` applies any custom model and walk/run speeds from config.

**Custom player prefab (optional):**

If you want full control over the player GameObject, create a prefab with at least a `HexPlayerComponent` and assign it to `HexGameManager.PlayerPrefab`. When a prefab is assigned, the default player setup is skipped entirely.

**Custom UI (optional):**

If you place a `HexUIManager` in your scene manually, the auto-creation is skipped. You can also replace individual panels by disabling the defaults and adding your own `IHexPanel` implementations.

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
