# Hexagon.Core

### DataHelper (static)

Utility for typed access to Dictionary&lt;string, object&gt; stores with safe type conversion and fallback defaults.

```csharp
static T GetValue<T>( Dictionary<string, object> dict, string key, T defaultValue )
```

| Member | Description |
|--------|-------------|
| `GetValue` | Get a typed value from a dictionary with safe type conversion. Returns defaultValue if the key is missing, the dict is null, or conversion fails. |

### HexagonFramework (sealed) : Component

The core bootstrap component for the Hexagon roleplay framework. Attach this to a persistent GameObject in your scene to initialize all systems.

```csharp
static HexagonFramework Instance { get; set; }
static bool IsInitialized { get; set; }
```

| Member | Description |
|--------|-------------|
| `Instance` |  |
| `IsInitialized` | Whether the framework has finished initialization. |

### HexEvents (static)

Central event system for Hexagon. Provides two mechanisms: 1. Interface-based: Components implement listener interfaces and are auto-discovered via Scene. 2. Static events: Non-Component code subscribes to Action delegates.

```csharp
static void Fire<T>( Action<T> action )
static bool CanAll<T>( Func<T, bool> check )
static T Reduce<TListener, T>( T initial, Func<TListener, T, T> reducer )
```

| Member | Description |
|--------|-------------|
| `Fire` | Fires an event to all Components in the scene that implement interface T. |
| `CanAll` | Fires a Can-style permission hook. All listeners must return true for the action to proceed. If any listener returns false, the action is blocked. |
| `Reduce` | Fires a hook that collects a value, passing it through each listener in sequence. Each listener can modify the value before passing it to the next. |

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

### PluginManager (static)

Discovers and manages Hexagon plugins. Scans all loaded assemblies for classes marked with [HexPlugin] that implement IHexPlugin.

```csharp
static IReadOnlyList<PluginEntry> Plugins
static IHexPlugin Get( string name )
```

| Member | Description |
|--------|-------------|
| `Plugins` | All currently loaded plugins. |
| `Get` | Get a loaded plugin by name. |

### PluginEntry

Holds metadata and instance reference for a loaded plugin.

```csharp
string Name { get; set; }
string Description { get; set; }
string Author { get; set; }
string Version { get; set; }
int Priority { get; set; }
TypeDescription Type { get; set; }
IHexPlugin Instance { get; set; }
```

### PressableHelper (static)

Utility for IPressable implementations.

### RpcHelper (static)

Utility for resolving the calling player in RPC handlers. Eliminates repeated caller validation boilerplate.

---
