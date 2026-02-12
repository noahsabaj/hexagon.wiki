# World Interaction

All world-interactive objects implement `IPressable`, the s&box interface for raycast-based interaction. The player's `PlayerController` automatically detects `IPressable` components via raycast and calls `Press()` when the player interacts.

### Built-In Interactables

#### DoorComponent

Lockable doors with an ownership hierarchy.

```
Auth hierarchy: superadmin > admin > owner > faction > access list
```

A player can use a door if any of the following are true (checked in order):
1. They have the `s` (superadmin) flag.
2. They have the `o` (door admin) flag.
3. They are the door's owner.
4. Their faction matches the door's faction.
5. Their character ID is in the door's access list.

**Hooks:** `ICanUseDoorListener`, `IDoorUsedListener`, `IDoorOwnerChangedListener`.

#### StorageComponent

World containers with grid inventories. Place this component on a prop in your scene.

| Property | Type | Description |
|---|---|---|
| `StorageName` | `string` | Display name for the storage container. |
| `Width` | `int` | Grid width. |
| `Height` | `int` | Grid height. |

When a player presses the storage, their client opens the `StoragePanel` and they are added as a receiver of the storage inventory.

**Hooks:** `ICanOpenStorageListener`, `IStorageOpenedListener`, `IStorageClosedListener`.

#### VendorComponent

Buy/sell NPCs with item catalogs. Place this component on an NPC model in your scene and configure its item catalog.

When a player presses the vendor, their client opens the `VendorPanel` showing available items.

**Hooks:** `ICanBuyItemListener`, `ICanSellItemListener`, `IItemBoughtListener`, `IItemSoldListener`, `IVendorOpenedListener`.
