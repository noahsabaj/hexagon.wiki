# Inventory

Hexagon uses a **grid-based inventory** system. Items occupy `Width x Height` cells in a 2D grid.

### Creating Inventories

```csharp
// Create a default-sized inventory for a character (uses config values)
var inv = InventoryManager.CreateDefault( characterId );

// Create a custom-sized inventory
var inv = InventoryManager.Create( 6, 4, characterId, "main" );
```

### Adding Items

```csharp
// Auto-find an empty slot that fits the item
inv.Add( item );

// Place at a specific grid position
inv.AddAt( item, 0, 0 );

// Find a slot before adding (useful for validation)
var slot = inv.FindEmptySlot( def.Width, def.Height );
if ( slot.HasValue )
{
    inv.AddAt( item, slot.Value.X, slot.Value.Y );
}
```

### Querying

```csharp
bool has = inv.HasItem( "weapon_pistol" );       // has at least one?
int count = inv.CountItem( "weapon_pistol" );     // how many?
ItemInstance found = inv.FindItem( "weapon_pistol" ); // get first match
bool full = inv.IsFull;                           // no empty space at all?
int total = inv.ItemCount;                        // total items in inventory
```

### Transferring Items

```csharp
inv.Transfer( itemId, targetInventory );
```

### Loading Character Inventories

```csharp
List<HexInventory> inventories = InventoryManager.LoadForCharacter( characterId );
```

### Receiver Networking

Inventories use a **receiver system** for selective networking. Only players added as receivers can see the inventory contents. This prevents leaking other players' inventory data.

```csharp
// Grant visibility (typically done in OnCharacterLoaded)
inv.AddReceiver( player.Connection );

// Revoke visibility (typically done in OnCharacterUnloaded or when closing storage)
inv.RemoveReceiver( player.Connection );
```

Dirty inventories are automatically flushed to receivers each frame by `HexInventoryComponent`.
