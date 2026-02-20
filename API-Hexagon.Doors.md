# Hexagon.Doors

### DoorComponent (sealed) : Component, Component.IPressable, Component.IDamageable

A world-placed door that supports ownership, locking, access control, and breach mechanics. Interacted with via the USE key (IPressable). Locks can be damaged via IDamageable (shootlock) or the TryKick() API. Place on any GameObject in the scene. Set DoorId in the editor or let it auto-generate. Schema devs bind IsOpen to their door animation system. Authorization hierarchy: admin flag ("a") > character owner > faction member > access list

```csharp
static event Func<HexPlayerComponent, DoorComponent
static event Func<HexPlayerComponent, DoorComponent
[Property] string DoorId { get; set; }
[Property] string DoorName { get; set; }
[Sync] bool IsLocked { get; set; }
[Sync] bool IsOpen { get; set; }
[Sync] string OwnerDisplay { get; set; }
[Sync] int LockHealth { get; set; }
int MaxLockHealth { get; set; }
DoorData Data
bool CanPress( Component.IPressable.Event e )
bool Press( Component.IPressable.Event e )
void OnDamage( in DamageInfo damage )
void ToggleOpen()
void SetLocked( bool locked )
void TryKick( HexPlayerComponent player )
void RepairLock()
bool IsAuthorized( HexPlayerComponent player )
void SetOwnerCharacter( string characterId, string displayName )
bool SetOwnerFaction( string factionId )
void ClearOwner()
void AddAccess( string characterId )
void RemoveAccess( string characterId )
```

| Member | Description |
|--------|-------------|
| `DoorComponent` |  |
| `DoorComponent` |  |
| `DoorId` | Unique identifier for this door. Auto-generated if empty on enable. |
| `DoorName` | Display name shown in the tooltip. |
| `IsLocked` | Whether the door is currently locked. Synced to all players. |
| `IsOpen` | Whether the door is currently open. Schema binds this to door animation. |
| `OwnerDisplay` | Display name of the current owner. Synced to all players for tooltip display. |
| `LockHealth` | Current lock health. When reduced to 0, the lock is breached. |
| `MaxLockHealth` | Maximum lock health for this door. |
| `Data` | The underlying door data. Loaded from the database on enable. |
| `CanPress` |  |
| `Press` |  |
| `OnDamage` | Called when the door takes damage (e.g. from gunfire). Damages the lock if applicable. |
| `ToggleOpen` | Toggle the door between open and closed. |
| `SetLocked` | Set the door's locked state. |
| `TryKick` | Attempt to kick the door. Uses ActionBarManager for a timed action. Schema decides how to trigger this (keybind, alt-use, command, etc.). |
| `RepairLock` | Repair the lock to full health and re-lock the door. Schema decides when to call this (admin command, timed auto-repair, map reset, etc.). |
| `IsAuthorized` | Check if a player is authorized to use this door when locked. Hierarchy: admin flag > character owner > faction member > access list |
| `SetOwnerCharacter` | Set a character as the owner. Clears faction ownership and access list. |
| `SetOwnerFaction` | Set a faction as the owner. Clears character ownership and access list. Returns false if faction ownership is disabled by config. |
| `ClearOwner` | Remove all ownership and unlock the door. |
| `AddAccess` | Add a character to the access list. |
| `RemoveAccess` | Remove a character from the access list. |

### DoorData

Serializable door state persisted to the database. A door can be owned by a character OR a faction, but not both.

```csharp
string DoorId { get; set; }
string OwnerCharacterId { get; set; }
string OwnerFactionId { get; set; }
bool IsLocked { get; set; }
List<string> AccessList { get; set; }
int LockHealth { get; set; }
int MaxLockHealth { get; set; }
bool HasOwner
```

| Member | Description |
|--------|-------------|
| `DoorId` | Unique identifier for this door. Matches the DoorComponent's DoorId property. |
| `OwnerCharacterId` | Character ID of the owner. Mutually exclusive with OwnerFactionId. |
| `OwnerFactionId` | Faction ID of the owner. Mutually exclusive with OwnerCharacterId. |
| `IsLocked` | Whether the door is currently locked. |
| `AccessList` | Additional character IDs that have access to this door. |
| `LockHealth` | Current lock health. -1 = use config default; 0 = broken. |
| `MaxLockHealth` | Maximum lock health. -1 = use config default. |
| `HasOwner` | Whether this door has any owner. |

### DoorManager (sealed) : GameObjectSystem<DoorManager>

Manages door registration and lookup. DoorComponents register/unregister themselves on enable/disable. Persistence is handled directly by each DoorComponent via DatabaseManager.

```csharp
override void Dispose()
static DoorComponent GetDoor( string doorId )
static IReadOnlyDictionary<string, DoorComponent> GetAllDoors()
```

| Member | Description |
|--------|-------------|
| `Dispose` |  |
| `GetDoor` | Get a door component by its ID. |
| `GetAllDoors` | Get all registered doors. |

### IHexDoorEvent (interface) : ISceneEvent<IHexDoorEvent>

Door interaction, damage, and ownership events.

```csharp
bool CanUseDoor( HexPlayerComponent player, DoorComponent door )
void OnDoorUsed( HexPlayerComponent player, DoorComponent door )
void OnDoorOwnerChanged( DoorComponent door, string oldOwnerId, string newOwnerId, bool isFaction )
void OnDoorDamaged( HexPlayerComponent attacker, DoorComponent door, float damage, int remainingHealth )
void OnDoorBreached( HexPlayerComponent attacker, DoorComponent door )
bool CanKickDoor( HexPlayerComponent player, DoorComponent door )
```

---
