# Hexagon.Config

### HexConfig (static)

Server-side configuration system. Admin-controlled settings that are persisted and synced to all connected clients. Usage: HexConfig.Add("walkSpeed", 200f, "Default walk speed"); HexConfig.Add("maxCharacters", 5, "Max characters per player"); var speed = HexConfig.Get&lt;float&gt;("walkSpeed"); HexConfig.Set("walkSpeed", 150f);

```csharp
static IReadOnlyDictionary<string, ConfigEntry> Entries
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
| `Add` | Register a new config entry with a default value. Call this during plugin/schema initialization. |
| `Get` | Get a config value. Returns the override if set, otherwise the default. |
| `Set` | Set a config value (creates an override). Triggers OnChange callback if registered. |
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

---
