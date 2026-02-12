# Character Data

Characters are the core of any RP framework. In Hexagon, a character is not the same as a player -- a single player can own multiple characters.

### Defining Character Data

Subclass `HexCharacterData` and add `[CharVar]` properties to define the fields your characters store:

```csharp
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

### CharVar Attribute Options

| Option | Type | Description |
|---|---|---|
| `Default` | `object` | Default value assigned to new characters. |
| `MinLength` | `int` | Minimum string length (validated on creation). |
| `MaxLength` | `int` | Maximum string length (validated on creation). |
| `Local` | `bool` | Only synced to the owning player, not broadcast to others. Use for private data like money. |
| `NoNetworking` | `bool` | Server-only. Never sent to any client. Use for internal tracking data. |
| `ReadOnly` | `bool` | Cannot be changed via `SetVar()`. Only settable during creation. |
| `Order` | `int` | Display order in the character creation UI. |
| `ShowInCreation` | `bool` | Whether this field appears as an input in the character creation panel. |

### Base Class Fields

`HexCharacterData` already provides these fields -- you do not need to redefine them:

- `Id` -- unique character identifier (string)
- `SteamId` -- owning player's Steam ID (ulong)
- `Slot` -- character slot number (int)
- `Faction` -- faction ID the character belongs to (string)
- `Class` -- class ID within the faction (string)
- `Flags` -- permission flags string (string)
- `Data` -- generic dictionary for arbitrary key/value storage (Dictionary<string, object>)
- `CreatedAt` -- creation timestamp (DateTime)
- `LastPlayedAt` -- last played timestamp (DateTime)
- `IsBanned` -- whether the character is banned (bool)
- `BanExpiry` -- when the ban expires (DateTime?)

### Three-Layer Architecture

Hexagon uses three layers for characters:

1. **`HexCharacterData`** -- pure data class, serialized to the database.
2. **`HexCharacter`** -- runtime wrapper around `HexCharacterData`. Provides `GetVar`/`SetVar` and manages networking.
3. **`HexPlayerComponent`** -- the Component on the player's GameObject. Bridges the character to the scene. Contains the `Character` property.

### Runtime Access

```csharp
// Get a player's active character
HexCharacter character = player.Character;

// Read/write character variables
string name = character.GetVar<string>( "Name" );
character.SetVar( "Name", "Jane Doe" );

// Read/write the generic Data dictionary
character.SetData( "walkSpeed", 200f );
float speed = character.GetData<float>( "walkSpeed" );

// Access the underlying data object
HexCharacterData data = character.Data;
string faction = data.Faction;
```
