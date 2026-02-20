# Hexagon.Storage

### StorageComponent (sealed) : Component, Component.IPressable

A world-placed storage container that players can interact with via USE key. Items persist across server restarts via the inventory system. Place on any GameObject in the scene. The InventoryId is generated on first use and persists via scene save, linking to the database-backed inventory.

```csharp
[Property] string StorageName { get; set; }
[Property] int Width { get; set; }
[Property] int Height { get; set; }
[Property] string InventoryId { get; set; }
HexInventory Inventory
static event Func<HexPlayerComponent, StorageComponent
bool CanPress( Component.IPressable.Event e )
bool Press( Component.IPressable.Event e )
void Release( Component.IPressable.Event e )
void Blur( Component.IPressable.Event e )
```

| Member | Description |
|--------|-------------|
| `StorageName` | Display name shown in the tooltip. |
| `Width` | Grid width of the storage inventory. |
| `Height` | Grid height of the storage inventory. |
| `InventoryId` | Persisted inventory ID. Set automatically on first interaction. |
| `Inventory` | The backing inventory for this container. |
| `StorageComponent` |  |
| `CanPress` |  |
| `Press` |  |
| `Release` |  |
| `Blur` |  |

### IHexStorageEvent (interface) : ISceneEvent<IHexStorageEvent>

Storage container open/close permission and events.

```csharp
bool CanOpenStorage( HexPlayerComponent player, StorageComponent storage )
void OnStorageOpened( HexPlayerComponent player, StorageComponent storage )
void OnStorageClosed( HexPlayerComponent player, StorageComponent storage )
```

---
