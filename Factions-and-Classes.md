# Factions & Classes

Factions organize characters into groups. Classes are sub-roles within a faction.

### Two Registration Methods

**1. Asset files** -- Create `.faction` and `.class` asset files in the s&box editor. They are auto-registered when the framework initializes.

**2. Programmatic** -- Register in your plugin's `OnPluginLoaded()`:

```csharp
private void RegisterFactions()
{
    var citizens = TypeLibrary.Create<FactionDefinition>();
    citizens.UniqueId = "citizen";
    citizens.Name = "Citizens";
    citizens.Description = "Regular citizens of the city.";
    citizens.IsDefault = true;
    citizens.MaxPlayers = 0; // 0 = unlimited
    citizens.Color = new Color( 0.29f, 0.565f, 0.886f );
    citizens.StartingMoney = 100;
    citizens.Order = 1;
    FactionManager.Register( citizens );

    var police = TypeLibrary.Create<FactionDefinition>();
    police.UniqueId = "police";
    police.Name = "Civil Protection";
    police.Description = "Law enforcement officers.";
    police.IsDefault = false;
    police.MaxPlayers = 4;
    police.Color = new Color( 0.886f, 0.29f, 0.29f );
    police.StartingMoney = 200;
    police.Order = 2;
    FactionManager.Register( police );
}
```

### Registering Classes

```csharp
private void RegisterClasses()
{
    var civilian = TypeLibrary.Create<ClassDefinition>();
    civilian.UniqueId = "civilian";
    civilian.Name = "Civilian";
    civilian.Description = "An ordinary citizen.";
    civilian.FactionId = "citizen"; // links to the parent faction
    civilian.MaxPlayers = 0;
    civilian.Order = 1;
    FactionManager.RegisterClass( civilian );

    var officer = TypeLibrary.Create<ClassDefinition>();
    officer.UniqueId = "officer";
    officer.Name = "Officer";
    officer.Description = "A Civil Protection officer.";
    officer.FactionId = "police";
    officer.MaxPlayers = 0;
    officer.Order = 1;
    FactionManager.RegisterClass( officer );

    var chief = TypeLibrary.Create<ClassDefinition>();
    chief.UniqueId = "chief";
    chief.Name = "Chief";
    chief.Description = "The Chief of Civil Protection.";
    chief.FactionId = "police";
    chief.MaxPlayers = 1; // only one chief allowed
    chief.Order = 2;
    FactionManager.RegisterClass( chief );
}
```

### FactionDefinition Properties

| Property | Type | Description |
|---|---|---|
| `UniqueId` | `string` | Unique identifier (used in code and database). |
| `Name` | `string` | Display name. |
| `Description` | `string` | Description shown in UI. |
| `IsDefault` | `bool` | If true, new characters can select this faction by default. |
| `MaxPlayers` | `int` | Maximum concurrent players. 0 = unlimited. |
| `Color` | `Color` | Faction color for UI elements. |
| `StartingMoney` | `int` | Money given to new characters joining this faction. |
| `Order` | `int` | Sort order in UI. |

### Query APIs

```csharp
FactionDefinition faction = FactionManager.GetFaction( "citizen" );
List<FactionDefinition> all = FactionManager.GetAllFactions();
List<FactionDefinition> defaults = FactionManager.GetDefaultFactions();
List<ClassDefinition> classes = FactionManager.GetClassesForFaction( "police" );
bool canJoin = FactionManager.CanJoinFaction( "police" ); // checks MaxPlayers
```

### Class Loadouts

Classes can define a **loadout** -- a list of items automatically granted to characters. Configure when the loadout is applied using `LoadoutMode`:

- **`OnCreate`** (default) -- items given once when the character is first created.
- **`OnLoad`** -- items given every time the character loads (including creation).

```csharp
var officer = TypeLibrary.Create<ClassDefinition>();
officer.UniqueId = "officer";
officer.Name = "Officer";
officer.FactionId = "police";
officer.LoadoutMode = LoadoutMode.OnCreate;
officer.Loadout = new List<LoadoutEntry>
{
    new LoadoutEntry { ItemDefinitionId = "weapon_pistol", Count = 1 },
    new LoadoutEntry { ItemDefinitionId = "ammo_9mm", Count = 2 },
    new LoadoutEntry { ItemDefinitionId = "outfit_police", Count = 1 }
};
FactionManager.RegisterClass( officer );
```

With asset files, configure the `Loadout` and `LoadoutMode` properties in the `.class` asset editor.

**Hooks:**

- `ICanApplyLoadoutListener` -- return false to block a loadout from being applied.
- `ILoadoutAppliedListener` -- fired after loadout items are granted.

```csharp
public interface ICanApplyLoadoutListener
{
    bool CanApplyLoadout( HexPlayerComponent player, HexCharacter character, ClassDefinition classDef );
}

public interface ILoadoutAppliedListener
{
    void OnLoadoutApplied( HexPlayerComponent player, HexCharacter character, List<ItemInstance> items );
}
```
