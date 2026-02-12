# Commands

Commands are text-based actions triggered from the chat input (e.g., `/setmoney Player1 500`).

### Defining a Command

```csharp
var cmd = new HexCommand
{
    Name = "setmoney",
    Description = "Set a player's money",
    Aliases = new[] { "sm" },
    Permission = "a", // requires admin flag
    Arguments = new[]
    {
        new CommandArg { Name = "target", Type = typeof( HexPlayerComponent ) },
        new CommandArg { Name = "amount", Type = typeof( int ) }
    },
    OnRun = ( caller, args ) =>
    {
        var target = (HexPlayerComponent)args[0];
        var amount = (int)args[1];
        CurrencyManager.SetMoney( target.Character, amount );
    }
};
CommandManager.Register( cmd );
```

### Supported Argument Types

| Type | Behavior |
|---|---|
| `HexPlayerComponent` | Player name lookup. Matches partial names. |
| `int` | Parsed as integer. |
| `float` | Parsed as floating-point number. |
| `string` | Single word. If this is the **last** argument, it captures the remainder of the input. |

### Permission Gating

The `Permission` field is a flag string. The caller must have **all** specified flags. Set to `""` or `null` for no permission requirement.

```csharp
Permission = "a"   // requires admin flag
Permission = "s"   // requires superadmin flag
Permission = ""    // anyone can run
Permission = null  // anyone can run
```

### HexCommand Properties

| Property | Type | Description |
|---|---|---|
| `Name` | `string` | Primary command name (e.g., `"setmoney"` for `/setmoney`). |
| `Description` | `string` | Help text. |
| `Aliases` | `string[]` | Alternative names (e.g., `"sm"` for `/sm`). |
| `Permission` | `string` | Required permission flags. |
| `Arguments` | `CommandArg[]` | Ordered argument definitions. |
| `OnRun` | `Action<HexPlayerComponent, object[]>` | Execution callback. |
