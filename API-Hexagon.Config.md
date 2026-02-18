# Hexagon.Config

### ConVarBridge (static)

Lifecycle stub for the HexConfig ↔ ConVar integration. HexConVars properties delegate directly to HexConfig (getter reads, setter writes), so console commands ("hex_walk_speed 300") automatically update HexConfig and all code reading HexConfig.Get sees the latest value. No event subscription needed.

### HexConfig (sealed) : GameObjectSystem<HexConfig>

Server-side configuration system. Admin-controlled settings that are persisted and synced to all connected clients. Usage: HexConfig.Add("walkSpeed", 200f, "Default walk speed"); HexConfig.Add("maxCharacters", 5, "Max characters per player"); var speed = HexConfig.Get&lt;float&gt;("walkSpeed"); HexConfig.Set("walkSpeed", 150f);

```csharp
static IReadOnlyDictionary<string, ConfigEntry> Entries
static event Action<string, object
static void Add( string key, object defaultValue, string description, string category, Action<object, object> onChange )
static T Get<T>( string key, T fallback )
static void Set( string key, object value )
static void Reset( string key )
static void Save()
static void Load()
override void Dispose()
```

| Member | Description |
|--------|-------------|
| `Entries` | All registered config entries. |
| `object` | Fired after any config key is changed via Set(). Parameters: (key, newValue). Used by ConVarBridge to push HexConfig changes into ConVars. |
| `Add` | Register a new config entry with a default value. Call this during plugin/schema initialization. |
| `Get` | Get a config value. Returns the override if set, otherwise the default. |
| `Set` | Set a config value (creates an override). Triggers OnChange callback if registered and fires the static OnChanged event for bridge integrations. |
| `Reset` | Reset a config value back to its default. |
| `Save` | Save all config overrides to disk. |
| `Load` | Load config overrides from disk. |
| `Dispose` |  |

### ConfigEntry

A registered configuration entry.

```csharp
string Key { get; set; }
object DefaultValue { get; set; }
string Description { get; set; }
string Category { get; set; }
Type ValueType { get; set; }
Action<object, object> OnChange { get; set; }
```

### HexConVars (static)

ConVar declarations for Hexagon framework configuration values. Each ConVar getter reads from HexConfig (which holds the registered default from DefaultConfigs plus any saved overrides). Each setter writes back to HexConfig so console changes (e.g. "hex_walk_speed 300") immediately update the framework config. DefaultConfigs.Register() is the single source of truth for default values. No fallback literals are duplicated here — the registered defaults always win.

---
