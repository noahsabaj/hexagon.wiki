# Items

The item system has two distinct layers:

- **`ItemDefinition`** (template) -- defines an item type: its name, size, category, and behavior.
- **`ItemInstance`** (database-backed) -- a specific item owned by a character, created from a definition.

Think of `ItemDefinition` as a blueprint and `ItemInstance` as a manufactured copy.

### Built-In Item Types

Hexagon ships with several `ItemDefinition` subclasses for common RP item types:

| Class | Key Properties | Behavior |
|---|---|---|
| `WeaponItemDef` | `AmmoType`, `ClipSize`, `WeaponModel`, `TwoHanded` | Equip/unequip actions. |
| `BagItemDef` | `BagWidth`, `BagHeight` | Creates a nested inventory when used. Open action. |
| `OutfitItemDef` | `OutfitModel`, `Bodygroups`, `Slot` | Wear/take off actions. Applies clothing to the character model. |
| `CurrencyItemDef` | `DefaultAmount` | Adds to character money on use. Pick up action. |
| `AmmoItemDef` | `AmmoType`, `AmmoAmount` | Loads into compatible weapons. Use action. |
| `ConsumableItemDef` | `UseTime`, `UseSound`, `ConsumeVerb` | Timed or instant consumption. Override `OnConsume` for effects. |

### Registering Items

```csharp
// Weapon
var pistol = TypeLibrary.Create<WeaponItemDef>();
pistol.UniqueId = "weapon_pistol";
pistol.DisplayName = "Pistol";
pistol.Description = "A standard 9mm pistol.";
pistol.Width = 1;
pistol.Height = 2;
pistol.Category = "Weapons";
pistol.ClipSize = 12;
pistol.AmmoType = "9mm";
ItemManager.Register( pistol );

// Bag
var backpack = TypeLibrary.Create<BagItemDef>();
backpack.UniqueId = "bag_backpack";
backpack.DisplayName = "Backpack";
backpack.Description = "A sturdy backpack for extra storage.";
backpack.Width = 1;
backpack.Height = 2;
backpack.Category = "Storage";
backpack.BagWidth = 6;
backpack.BagHeight = 4;
ItemManager.Register( backpack );

// Outfit
var uniform = TypeLibrary.Create<OutfitItemDef>();
uniform.UniqueId = "outfit_police";
uniform.DisplayName = "Police Uniform";
uniform.Description = "A standard Civil Protection uniform.";
uniform.Width = 1;
uniform.Height = 2;
uniform.Category = "Clothing";
uniform.Slot = "torso";
ItemManager.Register( uniform );

// Currency
var cash = TypeLibrary.Create<CurrencyItemDef>();
cash.UniqueId = "money_cash";
cash.DisplayName = "Cash";
cash.Description = "A stack of bills.";
cash.Width = 1;
cash.Height = 1;
cash.Category = "Currency";
cash.DefaultAmount = 100;
ItemManager.Register( cash );

// Ammo
var ammo = TypeLibrary.Create<AmmoItemDef>();
ammo.UniqueId = "ammo_9mm";
ammo.DisplayName = "9mm Ammo";
ammo.Description = "A box of 9mm rounds.";
ammo.Width = 1;
ammo.Height = 1;
ammo.Category = "Ammo";
ammo.AmmoType = "9mm";
ammo.AmmoAmount = 12;
ItemManager.Register( ammo );

// Consumable
var medkit = TypeLibrary.Create<ConsumableItemDef>();
medkit.UniqueId = "consumable_medkit";
medkit.DisplayName = "Medkit";
medkit.Description = "A first-aid kit. Restores health.";
medkit.Width = 1;
medkit.Height = 1;
medkit.Category = "Medical";
medkit.UseTime = 3f;
medkit.ConsumeVerb = "Healing...";
ItemManager.Register( medkit );
```

**Note:** Use `DisplayName` (not `Name`) for the item's display name.

### Creating Item Instances

```csharp
ItemInstance item = ItemManager.CreateInstance( "weapon_pistol", characterId );
```

This creates a new database-backed instance of the "weapon_pistol" definition, owned by the specified character.

### Consumable Items

`ConsumableItemDef` provides a base class for food, drinks, medical supplies, and other items consumed on use. It supports both instant and timed consumption with an action bar.

**Creating a custom consumable:**

```csharp
public class MedkitDef : ConsumableItemDef
{
    [Property] public int HealAmount { get; set; } = 50;

    public override bool OnConsume( HexPlayerComponent player, ItemInstance item )
    {
        // Apply healing effect
        var health = AttributeManager.GetAttribute( player.Character, "health" );
        AttributeManager.SetAttribute( player.Character, "health", health + HealAmount );
        return true; // true = destroy the item, false = keep it
    }
}
```

**ConsumableItemDef properties:**

| Property | Type | Default | Description |
|---|---|---|---|
| `UseTime` | `float` | 0 | Seconds to consume. 0 = instant. |
| `UseSound` | `string` | "" | Sound to play when consumption starts. |
| `ConsumeVerb` | `string` | "Using" | Action bar text (e.g. "Eating...", "Drinking..."). |

If `UseTime > 0`, the framework uses `ActionBarManager.DoStaredAction` -- the player must stay still and looking at their target for the duration. If they move or look away, consumption is cancelled.

**Hook:** `IItemConsumedListener` fires after successful consumption:

```csharp
public interface IItemConsumedListener
{
    void OnItemConsumed( HexPlayerComponent player, ItemInstance item );
}
```

### Custom Item Behavior

To create items with custom behavior, subclass one of the built-in types (or `ItemDefinition` directly) and override the virtual methods:

```csharp
public class HealingItemDef : ItemDefinition
{
    public int HealAmount { get; set; } = 25;

    public override List<ItemAction> GetActions()
    {
        return new List<ItemAction>
        {
            new ItemAction
            {
                Name = "Use",
                Icon = "healing",
                OnCanRun = ( player, item ) => player.Character != null,
                OnRun = ( player, item ) =>
                {
                    // Heal the character
                    var health = AttributeManager.GetAttribute( player.Character, "health" );
                    AttributeManager.SetAttribute( player.Character, "health", health + HealAmount );
                    return true; // consume the item
                }
            }
        };
    }

    public override void OnInstanced( ItemInstance instance )
    {
        // Called when a new instance is created from this definition
    }

    public override void OnRemoved( ItemInstance instance )
    {
        // Called when an instance is deleted
    }
}
```

### Virtual Methods on ItemDefinition

| Method | Description |
|---|---|
| `GetActions()` | Returns the list of context-menu actions for this item type. |
| `OnUse( player, item )` | Called when the item is used. |
| `OnEquip( player, item )` | Called when the item is equipped. |
| `OnUnequip( player, item )` | Called when the item is unequipped. |
| `OnDrop( player, item )` | Called when the item is dropped into the world. |
| `OnPickup( player, item )` | Called when the item is picked up from the world. |
| `OnCanUse( player, item )` | Return false to prevent usage. |
| `OnInstanced( item )` | Called when a new instance is created from this definition. |
| `OnRemoved( item )` | Called when an instance is permanently deleted. |
| `OnTransferred( item, from, to )` | Called when an item moves between inventories. |

### ItemAction Structure

```csharp
new ItemAction
{
    Name = "Eat",                                          // Display name
    Icon = "food",                                         // Icon identifier
    OnRun = ( player, item ) => { /* do stuff */ return true; },  // Action logic; return true to consume
    OnCanRun = ( player, item ) => true                    // Visibility/availability check
}
```

### Action Bar / Timed Actions

Hexagon provides a **progress bar system** for timed actions like lockpicking, searching, and crafting. The server controls the action; the client shows a centered progress bar.

#### Basic Timed Action

```csharp
// Show a 3-second progress bar, then run callback
ActionBarManager.SetAction( player, "Searching container...", 3f, ( p ) =>
{
    // Action completed — open the container
    inventory.AddReceiver( p.Connection );
} );
```

#### Stared Action (Must Keep Looking)

```csharp
// Cancel if player looks away from the target or moves too far
ActionBarManager.DoStaredAction( player, doorGameObject, "Lockpicking...", 5f,
    callback: ( p ) => { door.SetLocked( false ); },
    onCancel: () => { ChatManager.SendSystemMessage( player, "Lockpicking cancelled." ); },
    maxDistance: 130f
);
```

#### Cancel

```csharp
ActionBarManager.CancelAction( player );
```

#### Hooks

- `ICanStartActionListener` — return false to block an action from starting
- `IActionCompletedListener` — fired when an action completes successfully
- `IActionCancelledListener` — fired when an action is cancelled
- `IActionBarUpdatedListener` — client-side, fired when the progress bar state changes
