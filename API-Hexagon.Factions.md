# Hexagon.Factions

### ClassDefinition : GameResource

Defines a class (sub-role) within a faction. Create .class files in your schema's Assets folder via the s&box editor. Example: "Civil Protection Officer", "Medic", "Engineer", etc.

```csharp
[Property] string UniqueId { get; set; }
[Property] string Name { get; set; }
string Description { get; set; }
[Property] string FactionId { get; set; }
[Property] Model ClassModel { get; set; }
[Property] int MaxPlayers { get; set; }
[Property] int Order { get; set; }
[Property] List<LoadoutEntry> Loadout { get; set; }
[Property] LoadoutMode LoadoutMode { get; set; }
```

| Member | Description |
|--------|-------------|
| `UniqueId` | Unique identifier for this class. |
| `Name` | Display name of the class. |
| `Description` | Description of this class. |
| `FactionId` | The faction this class belongs to (reference the FactionDefinition UniqueId). |
| `ClassModel` | Override model when this class is active. Empty = use faction default. |
| `MaxPlayers` | Maximum active players in this class (0 = unlimited). |
| `Order` | Sort order within the faction. Lower = appears first. |
| `Loadout` | Items to grant when a character selects this class. |
| `LoadoutMode` | When to apply the loadout: OnCreate (once) or OnLoad (every time the character loads). |

### LoadoutEntry

A single item entry in a class loadout.

```csharp
[Property] string ItemDefinitionId { get; set; }
[Property] int Count { get; set; }
```

| Member | Description |
|--------|-------------|
| `ItemDefinitionId` | The UniqueId of the ItemDefinition to grant. |
| `Count` | How many of this item to grant. |

### LoadoutMode (enum)

Controls when a class loadout is applied to characters.

### FactionDefinition : GameResource

Defines a faction that characters can belong to. Create .faction files in your schema's Assets folder via the s&box editor. Example: Citizens faction, Combine faction, Rebels faction, etc.

```csharp
[Property] string UniqueId { get; set; }
[Property] string Name { get; set; }
string Description { get; set; }
[Property] Color Color { get; set; }
[Property] List<Model> Models { get; set; }
[Property] bool IsDefault { get; set; }
[Property] int MaxPlayers { get; set; }
[Property] int Order { get; set; }
[Property] int StartingMoney { get; set; }
[Property] bool IsGloballyRecognized { get; set; }
```

| Member | Description |
|--------|-------------|
| `UniqueId` | Unique identifier for this faction. Used in code and persistence. |
| `Name` | Display name of the faction. |
| `Description` | Description shown in character creation. |
| `Color` | Faction color used in chat, scoreboard, etc. |
| `Models` | Models available to characters in this faction. |
| `IsDefault` | If true, players can create characters in this faction without a whitelist. |
| `MaxPlayers` | Maximum active players in this faction (0 = unlimited). |
| `Order` | Sort order in character creation UI. Lower = appears first. |
| `StartingMoney` | Starting money for characters created in this faction. If -1, uses the global currency.startingAmount config. |
| `IsGloballyRecognized` | If true, members of this faction are always recognized by everyone. Useful for factions with distinctive uniforms (e.g., police, military). |

### FactionManager (sealed) : GameObjectSystem<FactionManager>

Manages faction and class definitions. Factions auto-register when their GameResource assets are loaded by sbox.

```csharp
static IReadOnlyDictionary<string, FactionDefinition> Factions
static IReadOnlyDictionary<string, ClassDefinition> Classes
static void Register( FactionDefinition faction )
static void RegisterClass( ClassDefinition classDef )
static FactionDefinition GetFaction( string uniqueId )
static ClassDefinition GetClass( string uniqueId )
static List<ClassDefinition> GetClassesForFaction( string factionId )
static List<FactionDefinition> GetDefaultFactions()
static List<FactionDefinition> GetAllFactions()
static int GetFactionPlayerCount( string factionId )
static bool CanJoinFaction( string factionId )
static int GetClassPlayerCount( string classId )
static bool CanJoinClass( string classId )
```

| Member | Description |
|--------|-------------|
| `Factions` | All registered factions. |
| `Classes` | All registered classes. |
| `Register` | Register a faction definition. Called automatically by FactionDefinition.PostLoad(). |
| `RegisterClass` | Register a class definition. Called automatically by ClassDefinition.PostLoad(). |
| `GetFaction` | Get a faction by its unique ID. |
| `GetClass` | Get a class by its unique ID. |
| `GetClassesForFaction` | Get all classes belonging to a faction. |
| `GetDefaultFactions` | Get all factions available for character creation (IsDefault = true). |
| `GetAllFactions` | Get all factions, sorted by order. |
| `GetFactionPlayerCount` | Check how many active players are in a faction. |
| `CanJoinFaction` | Check if a faction has room for another player. |
| `GetClassPlayerCount` | Check how many active players are in a class. |
| `CanJoinClass` | Check if a class has room for another player. |

### LoadoutManager (static)

Manages class-based loadout distribution. When a character is created or loaded, the loadout system checks their class for configured items and grants them.

```csharp
static event Func<HexPlayerComponent, Characters
static void ApplyLoadout( HexPlayerComponent player, Characters.HexCharacter character )
```

| Member | Description |
|--------|-------------|
| `Characters` |  |
| `ApplyLoadout` | Apply the loadout for a character's class. Creates items and adds them to the character's main inventory. |

### IHexLoadoutEvent (interface) : ISceneEvent<IHexLoadoutEvent>

Class loadout application permission and notification events.

```csharp
bool CanApplyLoadout( HexPlayerComponent player, Characters.HexCharacter character, ClassDefinition classDef )
void OnLoadoutApplied( HexPlayerComponent player, Characters.HexCharacter character, List<Items.ItemInstance> items )
```

---
