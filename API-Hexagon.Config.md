# Hexagon.Config

### ConVarBridge (static)

Manages the HexConfig ↔ ConVar integration. With the new HexConVars design, ConVar properties delegate directly to HexConfig: - ConVar getter  →  HexConfig.Get(key) - ConVar setter  →  HexConfig.Set(key, value) This means console commands ("hex_walk_speed 300") automatically update HexConfig, and code that reads HexConfig.Get("gameplay.walkSpeed") sees the latest value. The bridge subscribes to HexConfig.OnChanged for diagnostics and any future integrations that need to react to all config changes in one place.

### HexConfig (static)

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

ConVar declarations for Hexagon framework configuration values. Each ConVar setter calls HexConfig.Set() so console changes (e.g. "hex_walk_speed 300") immediately update the framework configuration. HexConfig.OnChanged then pushes the value back to the ConVar property via ConVarBridge — a re-entry guard prevents loops. The primary API for reading config remains HexConfig.Get() — ConVars are a bridge, not a replacement. Plugin configs (hl2rp.*) still use HexConfig.Add() and .Get().

---
