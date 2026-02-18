# Hexagon.Core

### DataHelper (static)

Utility for typed access to Dictionary&lt;string, object&gt; stores with safe type conversion and fallback defaults. Handles JsonElement values that arise from JSON round-trips (deserializing Dictionary&lt;string, object&gt; produces JsonElement for each value).

```csharp
static T GetValue<T>( Dictionary<string, object> dict, string key, T defaultValue )
```

| Member | Description |
|--------|-------------|
| `GetValue` | Get a typed value from a dictionary with safe type conversion. Returns defaultValue if the key is missing, the dict is null, or conversion fails. |

### HexagonConfigComponent (sealed) : Component

Scene-placed configuration for the Hexagon framework. Place this on a GameObject in your scene to configure spawn and player settings. Read by <see cref="HexagonSystem"/> during initialization and player connection.

```csharp
[Property] GameObject PlayerPrefab { get; set; }
[Property] Vector3 SpawnPosition { get; set; }
```

| Member | Description |
|--------|-------------|
| `PlayerPrefab` | Optional prefab to spawn for each player when their character loads. If null, a default first-person player is built (PlayerController, citizen model, Dresser). |
| `SpawnPosition` | World position to spawn players at. Can be further modified via <see cref="IHexPlayerEvent.GetSpawnPosition"/>. |

### HexagonSystem (sealed) : GameObjectSystem<HexagonSystem>, Component.INetworkListener, ISceneStartup

Core Hexagon framework system. Initializes all subsystems on scene startup and manages player connections/disconnections. This is a GameObjectSystem (scene-level singleton), following the walker pattern. Place a <see cref="HexagonConfigComponent"/> in your scene to configure spawn settings.

```csharp
static bool IsInitialized { get; set; }
static IReadOnlyDictionary<ulong, HexPlayerComponent> Players
static HexPlayerComponent GetPlayer( ulong steamId )
static HexPlayerComponent GetPlayer( Connection connection )
override void Dispose()
```

| Member | Description |
|--------|-------------|
| `IsInitialized` | Whether the framework has finished initialization. |
| `Players` | All currently connected players keyed by Steam ID. |
| `GetPlayer` | Get a player component by Steam ID. |
| `GetPlayer` | Get a player component by Connection. |
| `Dispose` |  |

### IHexPlugin (interface)

Interface for Hexagon plugins. Implement this alongside [HexPlugin] attribute to create a plugin that the framework auto-discovers and loads.

```csharp
void OnPluginLoaded()
void OnPluginUnloaded()
```

| Member | Description |
|--------|-------------|
| `OnPluginLoaded` | Called when the plugin is loaded during framework initialization. Register your systems (items, factions, commands, etc.) here. |
| `OnPluginUnloaded` | Called when the plugin is unloaded during framework shutdown. Clean up any resources here. |

### HexPluginAttribute : Attribute

Marks a class as a Hexagon plugin for auto-discovery. The class must also implement IHexPlugin.

```csharp
string Name { get; set; }
string Description { get; set; }
string Author { get; set; }
string Version { get; set; }
int Priority { get; set; }
```

### PluginManager (sealed) : GameObjectSystem<PluginManager>

Discovers and manages Hexagon plugins. Scans all loaded assemblies for classes marked with [HexPlugin] that implement IHexPlugin.

```csharp
static IReadOnlyList<PluginEntry> Plugins
static IHexPlugin Get( string name )
override void Dispose()
```

| Member | Description |
|--------|-------------|
| `Plugins` | All currently loaded plugins. |
| `Get` | Get a loaded plugin by name. |
| `Dispose` |  |

### PluginEntry

Holds metadata and instance reference for a loaded plugin.

```csharp
string Name { get; set; }
string Description { get; set; }
string Author { get; set; }
string Version { get; set; }
int Priority { get; set; }
string PackageId { get; set; }
TypeDescription Type { get; set; }
IHexPlugin Instance { get; set; }
```

| Member | Description |
|--------|-------------|
| `Name` |  |
| `Description` |  |
| `Author` |  |
| `Version` |  |
| `Priority` |  |
| `PackageId` | The package/addon ID this plugin comes from, if determinable from assembly metadata. |
| `Type` |  |
| `Instance` |  |

### PluginSystem (sealed) : GameObjectSystem<PluginSystem>

GameObjectSystem shell that gives PluginManager proper scene lifecycle. Initialization (PluginManager.Initialize) is still called explicitly by HexagonSystem at the correct point in the init order (after DatabaseManager, HexConfig, and CharacterManager are ready). Shutdown is handled by PluginManager.Dispose() directly, so this system requires no additional logic.

### PressableHelper (static)

Utility for IPressable implementations.

### RpcHelper (static)

Utility for resolving the calling player in RPC handlers. Eliminates repeated caller validation boilerplate.

### SceneEventExtensions (static)

Extension methods providing CanAll and Reduce semantics on top of ISceneEvent. These patterns are not built into s&box but are essential for permission hooks and value-folding scenarios in the Hexagon framework.

```csharp
static bool CanAll<T>( Func<T, bool> check )
static T Reduce<TListener, T>( T initial, Func<TListener, T, T> reducer )
```

| Member | Description |
|--------|-------------|
| `CanAll` | Permission-gate: fires a check on all listeners in the scene. All must return true for the action to proceed. If any listener returns false, the action is blocked. |
| `Reduce` | Value-fold: passes a value through each listener in sequence, allowing each to modify it before passing to the next. |

### IHexFrameworkEvent (interface) : ISceneEvent<IHexFrameworkEvent>

Framework lifecycle events.

```csharp
void OnFrameworkInit()
void OnFrameworkShutdown()
```

---
