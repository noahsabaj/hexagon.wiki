# Hexagon.Schema

### SkeletonCharacter : HexCharacterData

Example character data for the skeleton schema. This is what schema devs would define in their own project.

```csharp
string Name { get; set; }
string Description { get; set; }
string Model { get; set; }
int Money { get; set; }
```

### SkeletonPlugin : IHexPlugin

Reference skeleton schema demonstrating how to build on the Hexagon framework. Registers factions, classes, items, config values, and gameplay hooks. Schema developers: use this as a template for your own schema plugin.

```csharp
void OnPluginLoaded()
```

### SkeletonHooks : Component,

Component that handles gameplay hooks for the skeleton schema. Added to the HexagonFramework GameObject during SkeletonPlugin.OnPluginLoaded(). Must be a Component so Scene.GetAll&lt;T&gt;() discovers it for listener interfaces.

---
