# Hexagon.Commands

### CommandArg

Defines a single argument for a command.

```csharp
string Name { get; set; }
Type ArgType { get; set; }
bool IsOptional { get; set; }
bool IsRemainder { get; set; }
object DefaultValue { get; set; }
```

| Member | Description |
|--------|-------------|
| `Name` | Display name of the argument (e.g. "player", "amount"). |
| `ArgType` | Expected type: typeof(HexPlayerComponent), typeof(string), typeof(int), typeof(float). |
| `IsOptional` | Whether this argument can be omitted. |
| `IsRemainder` | If true, this argument captures all remaining tokens as a single string. Must be the last argument. |
| `DefaultValue` | Default value if the argument is optional and not provided. |

### Arg (static)

Factory methods for creating command arguments.

```csharp
static CommandArg Player( string name )
static CommandArg String( string name, bool remainder )
static CommandArg Number( string name )
static CommandArg Int( string name )
static CommandArg Optional( CommandArg arg, object defaultValue )
```

| Member | Description |
|--------|-------------|
| `Player` |  |
| `String` |  |
| `Number` |  |
| `Int` |  |
| `Optional` | Make an existing argument optional with a default value. |

### CommandContext

Contains parsed arguments for a command execution.

```csharp
string RawInput { get; set; }
T Get<T>( string name, T defaultValue )
void Set( string name, object value )
bool Has( string name )
```

| Member | Description |
|--------|-------------|
| `RawInput` | The raw input string (everything after the command name). |
| `Get` | Get a parsed argument by name. |
| `Set` | Set a parsed argument value. |
| `Has` | Check if an argument was provided. |

### CommandManager (sealed) : GameObjectSystem<CommandManager>

Manages command registration, parsing, permission checking, and execution. Commands are invoked when a player types /{name} in chat and it doesn't match a chat class prefix.

```csharp
static event Func<HexPlayerComponent, HexCommand
static void Register( HexCommand command )
static HexCommand GetCommand( string name )
static IReadOnlyDictionary<string, HexCommand> GetAllCommands()
static string Execute( HexPlayerComponent caller, string name, string rawArgs )
```

| Member | Description |
|--------|-------------|
| `HexCommand` |  |
| `Register` | Register a command. |
| `GetCommand` | Get a command by name or alias. |
| `GetAllCommands` | Get all registered commands. |
| `Execute` | Execute a command by name with raw argument input. Returns a message to send to the caller. Called by ChatManager when a /prefixed message doesn't match a chat class. |

### HexCommand

Defines a chat command. Register with CommandManager.Register().

```csharp
string Name { get; set; }
string Description { get; set; }
string[] Aliases { get; set; }
string Permission { get; set; }
Func<HexPlayerComponent, bool> PermissionFunc { get; set; }
CommandArg[] Arguments { get; set; }
Func<HexPlayerComponent, CommandContext, string> OnRun { get; set; }
```

| Member | Description |
|--------|-------------|
| `Name` | Primary command name (without prefix). E.g. "givemoney". |
| `Description` | Description shown in help text. |
| `Aliases` | Alternative names for this command. |
| `Permission` | Required permission flag string (e.g. "a" for admin, "s" for super admin). Empty = no permission required. |
| `PermissionFunc` | Custom permission check function. If set, called in addition to flag check. |
| `Arguments` | Argument definitions for this command. |
| `OnRun` | Handler called when the command is executed. Parameters: (caller, context). Return a string message to send back to the caller. |

### IHexCommandEvent (interface) : ISceneEvent<IHexCommandEvent>

Command execution permission events.

```csharp
bool CanRunCommand( HexPlayerComponent player, HexCommand command )
```

---
