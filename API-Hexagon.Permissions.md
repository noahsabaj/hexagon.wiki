# Hexagon.Permissions

### FlagInfo

Info about a registered permission flag.

```csharp
char Flag { get; set; }
string Description { get; set; }
```

### PermissionManager (sealed) : GameObjectSystem<PermissionManager>

Manages permission flags and provides permission checks. Flags are single characters assigned to characters (e.g. 'a' = Admin, 's' = Super Admin). The 's' flag bypasses all permission checks.

```csharp
static void RegisterFlag( char flag, string description )
static FlagInfo GetFlagInfo( char flag )
static IReadOnlyDictionary<char, FlagInfo> GetAllFlags()
static bool HasPermission( HexPlayerComponent player, string requirement )
static event Func<HexPlayerComponent, string
```

| Member | Description |
|--------|-------------|
| `RegisterFlag` | Register a permission flag with a description. |
| `GetFlagInfo` | Get info about a registered flag. |
| `GetAllFlags` | Get all registered flags. |
| `HasPermission` | Check if a player has permission for a given requirement. If requirement is 1-2 characters and all are registered flags, checks character flags directly. Otherwise fires IPermissionCheckListener for schema-defined permissions. The 's' (Super Admin) flag bypasses all checks. |
| `string` |  |

### IHexPermissionEvent (interface) : ISceneEvent<IHexPermissionEvent>

Schema-defined permission check events beyond simple flags.

```csharp
bool OnPermissionCheck( HexPlayerComponent player, string permission )
```

---
