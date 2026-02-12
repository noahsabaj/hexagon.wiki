# Hexagon.Doors

### DoorData

Serializable door state persisted to the database. A door can be owned by a character OR a faction, but not both.

```csharp
string DoorId { get; set; }
string OwnerCharacterId { get; set; }
string OwnerFactionId { get; set; }
bool IsLocked { get; set; }
List<string> AccessList { get; set; }
bool HasOwner
```

| Member | Description |
|--------|-------------|
| `DoorId` | Unique identifier for this door. Matches the DoorComponent's DoorId property. |
| `OwnerCharacterId` | Character ID of the owner. Mutually exclusive with OwnerFactionId. |
| `OwnerFactionId` | Faction ID of the owner. Mutually exclusive with OwnerCharacterId. |
| `IsLocked` | Whether the door is currently locked. |
| `AccessList` | Additional character IDs that have access to this door. |
| `HasOwner` | Whether this door has any owner. |

### DoorManager (static)

Manages door registration, persistence, and lookup. DoorComponents register/unregister themselves on enable/disable.

```csharp
static DoorComponent GetDoor( string doorId )
static IReadOnlyDictionary<string, DoorComponent> GetAllDoors()
static void SaveDoor( DoorData data )
static DoorData LoadDoor( string doorId )
static void DeleteDoor( string doorId )
static void SaveAll()
```

| Member | Description |
|--------|-------------|
| `GetDoor` | Get a door component by its ID. |
| `GetAllDoors` | Get all registered doors. |
| `SaveDoor` | Save door data to the database. |
| `LoadDoor` | Load door data from the database. |
| `DeleteDoor` | Delete door data from the database. |
| `SaveAll` | Save all registered doors to the database. |

### DoorComponent (sealed) : Component, Component.IPressable

A world-placed door that supports ownership, locking, and access control. Interacted with via the USE key (IPressable). Place on any GameObject in the scene. Set DoorId in the editor or let it auto-generate. Schema devs bind IsOpen to their door animation system. Authorization hierarchy: admin flag ("a") > character owner > faction member > access list

```csharp
[Property] string DoorId { get; set; }
[Property] string DoorName { get; set; }
[Sync] bool IsLocked { get; set; }
[Sync] bool IsOpen { get; set; }
[Sync] string OwnerDisplay { get; set; }
DoorData Data
bool CanPress( Component.IPressable.Event e )
bool Press( Component.IPressable.Event e )
void ToggleOpen()
void SetLocked( bool locked )
bool IsAuthorized( HexPlayerComponent player )
void SetOwnerCharacter( string characterId, string displayName )
bool SetOwnerFaction( string factionId )
void ClearOwner()
void AddAccess( string characterId )
void RemoveAccess( string characterId )
```

| Member | Description |
|--------|-------------|
| `DoorId` | Unique identifier for this door. Auto-generated if empty on enable. |
| `DoorName` | Display name shown in the tooltip. |
| `IsLocked` | Whether the door is currently locked. Synced to all players. |
| `IsOpen` | Whether the door is currently open. Schema binds this to door animation. |
| `OwnerDisplay` | Display name of the current owner. Synced to all players for tooltip display. |
| `Data` | The underlying door data. Loaded from the database on enable. |
| `CanPress` |  |
| `Press` |  |
| `ToggleOpen` | Toggle the door between open and closed. |
| `SetLocked` | Set the door's locked state. |
| `IsAuthorized` | Check if a player is authorized to use this door when locked. Hierarchy: admin flag > character owner > faction member > access list |
| `SetOwnerCharacter` | Set a character as the owner. Clears faction ownership and access list. |
| `SetOwnerFaction` | Set a faction as the owner. Clears character ownership and access list. Returns false if faction ownership is disabled by config. |
| `ClearOwner` | Remove all ownership and unlock the door. |
| `AddAccess` | Add a character to the access list. |
| `RemoveAccess` | Remove a character from the access list. |

---
