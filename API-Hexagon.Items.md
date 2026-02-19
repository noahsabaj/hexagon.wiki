# Hexagon.Items

### ItemAction

Defines a context menu action for an item (like Helix's ITEM.functions).

```csharp
string Name { get; set; }
string Icon { get; set; }
Func<HexPlayerComponent, ItemInstance, bool> OnRun { get; set; }
Func<HexPlayerComponent, ItemInstance, bool> OnCanRun { get; set; }
```

| Member | Description |
|--------|-------------|
| `Name` | Display name of the action. |
| `Icon` | Icon name (material icon). |
| `OnRun` | Server-side callback when the action is executed. Return false to keep item, true to consume it. |
| `OnCanRun` | Permission check - should this action be visible/available? |

### ItemDataTrait (abstract)

A strongly-typed data component that can be attached to an ItemInstance. Schema developers should subclass this to define stateful data for their items. Example: public class AmmoTrait : ItemDataTrait { public int Clip { get; set; } }

### ItemDefinition : GameResource

Base class for item type definitions. Create .item asset files in the s&box editor for simple items, or subclass in C# for items with custom behavior. Schema devs can create items visually (set name, model, size in editor) or extend this class for weapons, bags, outfits, etc.

```csharp
[Property] string UniqueId { get; set; }
[Property] string DisplayName { get; set; }
string Description { get; set; }
[Property] Model WorldModel { get; set; }
[Property] int Width { get; set; }
[Property] int Height { get; set; }
[Property] string Category { get; set; }
[Property] int MaxStack { get; set; }
[Property] bool CanDrop { get; set; }
[Property] int Order { get; set; }
virtual List<ItemAction> GetActions()
virtual bool OnUse( HexPlayerComponent player, ItemInstance item )
virtual bool OnCanUse( HexPlayerComponent player, ItemInstance item )
virtual void OnEquip( HexPlayerComponent player, ItemInstance item )
virtual void OnUnequip( HexPlayerComponent player, ItemInstance item )
virtual void OnDrop( HexPlayerComponent player, ItemInstance item )
virtual void OnPickup( HexPlayerComponent player, ItemInstance item )
virtual void OnTransferred( ItemInstance item, Inventory.HexInventory from, Inventory.HexInventory to )
virtual void OnInstanced( ItemInstance item )
virtual void OnRemoved( ItemInstance item )
```

| Member | Description |
|--------|-------------|
| `UniqueId` | Unique identifier for this item type. |
| `DisplayName` | Display name of the item. |
| `Description` | Description shown in tooltips. |
| `WorldModel` | World model for when the item is dropped on the ground. |
| `Width` | Inventory grid width (in cells). |
| `Height` | Inventory grid height (in cells). |
| `Category` | Category for organization (e.g. "Weapons", "Medical", "Misc"). |
| `MaxStack` | Maximum stack size. 1 = no stacking. |
| `CanDrop` | Whether this item can be dropped into the world. |
| `Order` | Sort order within category. |
| `GetActions` | Get the context menu actions for this item type. Override in subclasses to add Use, Equip, etc. |
| `OnUse` | Called when a player uses this item. Return true to consume (remove) the item. |
| `OnCanUse` | Permission check: can this player use this item? |
| `OnEquip` | Called when this item is equipped by a player. |
| `OnUnequip` | Called when this item is unequipped. |
| `OnDrop` | Called when this item is dropped into the world. Default behavior: spawns a networked WorldItem at the player's feet if WorldModel is set. Override to suppress the world spawn or add custom drop effects. |
| `OnPickup` | Called when this item is picked up from the world. |
| `OnTransferred` | Called when this item is transferred between inventories. |
| `OnInstanced` | Called when a new instance of this item is created. |
| `OnRemoved` | Called when an instance of this item is permanently removed. |

### ItemInstance

A runtime instance of an item, backed by the database. Each instance has a unique ID, references an ItemDefinition, and stores per-instance data (condition, ammo, custom data). Item instances live inside inventories at specific grid positions.

```csharp
string Id { get; set; }
string DefinitionId { get; set; }
string InventoryId { get; set; }
int X { get; set; }
int Y { get; set; }
Dictionary<string, ItemDataTrait> Traits { get; set; }
string CharacterId { get; set; }
bool IsDirty { get; set; }
ItemDefinition Definition
T GetTrait<T>()
bool TryGetTrait<T>( out T trait )
void RemoveTrait<T>()
void MarkDirty()
void Save()
```

| Member | Description |
|--------|-------------|
| `Id` | Unique database ID for this item instance. |
| `DefinitionId` | The UniqueId of the ItemDefinition this instance is based on. |
| `InventoryId` | The inventory this item is currently in. 0 or empty = world/not in inventory. |
| `X` | Grid X position within the inventory. |
| `Y` | Grid Y position within the inventory. |
| `Traits` | Strongly-typed data traits attached to this item instance. |
| `CharacterId` | The character ID that owns this item (for ownership tracking). |
| `IsDirty` | Whether this item instance has unsaved changes. |
| `Definition` | Get the ItemDefinition for this instance. |
| `GetTrait` | Retrieves a specific data trait, automatically creating and attaching it if missing. |
| `TryGetTrait` | Checks if a trait exists without creating it. |
| `RemoveTrait` | Remove a data trait. |
| `MarkDirty` | Mark this item as having unsaved changes. |
| `Save` | Save this item instance to the database. |

### ItemManager (sealed) : GameObjectSystem<ItemManager>

Manages item definitions and active item instances. Definitions auto-register when .item GameResource assets load. Instances are created/loaded from the database.

```csharp
static IReadOnlyDictionary<string, ItemDefinition> Definitions
static IReadOnlyDictionary<string, ItemInstance> Instances
static void Register( ItemDefinition definition )
static ItemDefinition GetDefinition( string uniqueId )
static ItemInstance CreateInstance( string definitionId, string characterId, Dictionary<string, ItemDataTrait> traits )
static ItemInstance GetInstance( string instanceId )
static void DestroyInstance( string instanceId )
static void SaveAll()
static List<ItemInstance> LoadInstancesForCharacter( string characterId )
static List<ItemDefinition> GetDefinitionsByCategory( string category )
static List<string> GetCategories()
override void Dispose()
```

| Member | Description |
|--------|-------------|
| `Definitions` | All registered item definitions. |
| `Instances` | All active item instances. |
| `Register` | Register an item definition. Called automatically by ItemDefinition.PostLoad(). |
| `GetDefinition` | Get an item definition by its unique ID. |
| `CreateInstance` | Create a new item instance from a definition and persist it. |
| `GetInstance` | Get an active item instance by ID. |
| `DestroyInstance` | Remove an item instance permanently (from memory and database). |
| `SaveAll` | Save all dirty item instances to the database. |
| `LoadInstancesForCharacter` | Load all item instances for a specific character from the database. |
| `GetDefinitionsByCategory` | Get all definitions in a specific category. |
| `GetCategories` | Get all item categories. |
| `Dispose` |  |

### WeaponTrait : ItemDataTrait

```csharp
int ClipAmmo { get; set; }
```

### OutfitTrait : ItemDataTrait

```csharp
bool Equipped { get; set; }
string EquippedSlot { get; set; }
string PreviousModel { get; set; }
```

### CurrencyTrait : ItemDataTrait

```csharp
int Amount { get; set; }
```

### BagTrait : ItemDataTrait

```csharp
string BagInventoryId { get; set; }
```

### WorldItemComponent (sealed) : Component

Networked component for a dropped item in the world. Spawned by WorldItemManager.SpawnWorldItem when a player drops an item from their inventory. All connected clients can see dropped items because this lives on a networked GameObject. Clients call RequestPickup() [Rpc.Host] to pick up the item; the server validates and transfers.

```csharp
[Sync] string ItemInstanceId { get; set; }
string DefinitionId { get; set; }
[Sync] string DisplayName { get; set; }
[Rpc.Host] void RequestPickup()
```

| Member | Description |
|--------|-------------|
| `ItemInstanceId` | The ItemInstance ID this world item represents. |
| `DefinitionId` | The ItemDefinition unique ID. Used client-side to apply the correct world model. Fires ApplyModel() whenever the value is received or changes — no per-frame polling needed. |
| `DisplayName` | Display name shown in any client-side interaction prompts. |
| `RequestPickup` | Client calls this to request picking up the item. Server validates ownership, inventory space, and then transfers the item. |

### WorldItemManager (sealed) : GameObjectSystem<WorldItemManager>

Manages networked world item GameObjects — items that have been dropped from inventories and exist as visible, interactable objects in the scene. Spawning creates a networked GameObject visible to all connected clients. Despawning destroys it for everyone.

```csharp
static GameObject SpawnWorldItem( ItemInstance item, Vector3 position, Vector3 velocity )
static void DespawnWorldItem( string itemInstanceId )
override void Dispose()
```

| Member | Description |
|--------|-------------|
| `SpawnWorldItem` | Spawn a dropped item as a networked world GameObject. Must be called server-side. All clients will automatically see the result. |
| `DespawnWorldItem` | Destroy a world item GameObject by ItemInstance ID. Must be called server-side. Destruction replicates to all clients. |
| `Dispose` |  |

### IHexItemEvent (interface) : ISceneEvent<IHexItemEvent>

Item lifecycle events — consumption, etc.

```csharp
void OnItemConsumed( HexPlayerComponent player, ItemInstance item )
```

---
