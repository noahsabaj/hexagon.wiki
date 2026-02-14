# Hexagon.Items.Bases

### AmmoItemDef : ItemDefinition

Base definition for ammo items. When used, loads ammo into a compatible weapon in the player's inventory, or adds to a reserve ammo pool.

```csharp
[Property] string AmmoType { get; set; }
[Property] int AmmoAmount { get; set; }
override Dictionary<string, ItemAction> GetActions()
override bool OnUse( HexPlayerComponent player, ItemInstance item )
```

| Member | Description |
|--------|-------------|
| `AmmoType` | The ammo type identifier. Must match WeaponItemDef.AmmoType to be compatible. |
| `AmmoAmount` | How much ammo this item gives when used. |
| `GetActions` |  |
| `OnUse` |  |

### BagItemDef : ItemDefinition

Base definition for bag/container items. When used, creates a nested inventory that the player can store additional items in.

```csharp
[Property] int BagWidth { get; set; }
[Property] int BagHeight { get; set; }
override Dictionary<string, ItemAction> GetActions()
void OpenBag( HexPlayerComponent player, ItemInstance item )
void CloseBag( HexPlayerComponent player, ItemInstance item )
override void OnRemoved( ItemInstance item )
```

| Member | Description |
|--------|-------------|
| `BagWidth` | Width of the bag's internal inventory grid. |
| `BagHeight` | Height of the bag's internal inventory grid. |
| `GetActions` |  |
| `OpenBag` | Open this bag for a player (adds them as a receiver of the bag's inventory). |
| `CloseBag` | Close this bag for a player. |
| `OnRemoved` |  |

### ConsumableItemDef : ItemDefinition

Base definition for consumable items (food, drinks, medical supplies, etc.). When used, runs a timed action (if UseTime > 0) then calls OnConsume for schema-defined effects. Return true from OnConsume to destroy the item, false to keep it.

```csharp
[Property] float UseTime { get; set; }
[Property] string UseSound { get; set; }
[Property] string ConsumeVerb { get; set; }
override Dictionary<string, ItemAction> GetActions()
override bool OnUse( HexPlayerComponent player, ItemInstance item )
virtual bool OnConsume( HexPlayerComponent player, ItemInstance item )
```

| Member | Description |
|--------|-------------|
| `UseTime` | Time in seconds to consume the item. 0 = instant consumption. If > 0, uses ActionBarManager.DoStaredAction with the ConsumeVerb text. |
| `UseSound` | Optional sound to play when consumption starts. |
| `ConsumeVerb` | Action bar text shown during timed consumption (e.g. "Eating...", "Drinking..."). |
| `GetActions` |  |
| `OnUse` |  |
| `OnConsume` | Called when consumption completes. Override in schema subclasses for custom effects (healing, buffs, etc.). Return true to destroy the item, false to keep it. |

### CurrencyItemDef : ItemDefinition

Base definition for physical currency items. When picked up or used, adds to the character's money. Supports split/merge for different denominations.

```csharp
[Property] int DefaultAmount { get; set; }
override Dictionary<string, ItemAction> GetActions()
int GetAmount( ItemInstance item )
void SetAmount( ItemInstance item, int amount )
override bool OnUse( HexPlayerComponent player, ItemInstance item )
override void OnInstanced( ItemInstance item )
static ItemInstance CreateWithAmount( string definitionId, int amount, string characterId )
```

| Member | Description |
|--------|-------------|
| `DefaultAmount` | Default value of a newly created currency item. The actual value is stored per-instance in Data["amount"]. |
| `GetActions` |  |
| `GetAmount` | Get the amount of money this currency item represents. |
| `SetAmount` | Set the amount of money this currency item represents. |
| `OnUse` |  |
| `OnInstanced` |  |
| `CreateWithAmount` | Create a currency item with a specific amount. |

### OutfitItemDef : ItemDefinition

Base definition for outfit/clothing items. When equipped, changes the player's model or bodygroups. Handles equip/unequip with model restoration.

```csharp
[Property] Model OutfitModel { get; set; }
[Property] Dictionary<string, int> Bodygroups { get; set; }
[Property] string Slot { get; set; }
override Dictionary<string, ItemAction> GetActions()
override void OnEquip( HexPlayerComponent player, ItemInstance item )
override void OnUnequip( HexPlayerComponent player, ItemInstance item )
```

| Member | Description |
|--------|-------------|
| `OutfitModel` | The model to apply when this outfit is equipped. If null, the player keeps their current model. |
| `Bodygroups` | Bodygroup overrides to apply when equipped. Key = bodygroup name, Value = choice index. |
| `Slot` | Equipment slot this outfit occupies (e.g. "head", "torso", "legs", "feet"). |
| `GetActions` |  |
| `OnEquip` |  |
| `OnUnequip` |  |

### WeaponItemDef : ItemDefinition

Base definition for weapon items. Handles equip/unequip lifecycle and ammo tracking. Schema devs can subclass this for specific weapon types or use it directly via .item assets.

```csharp
[Property] string AmmoType { get; set; }
[Property] int ClipSize { get; set; }
[Property] Model WeaponModel { get; set; }
[Property] bool TwoHanded { get; set; }
[Property] bool AlwaysRaised { get; set; }
[Property] bool FireWhenLowered { get; set; }
override Dictionary<string, ItemAction> GetActions()
int GetClipAmmo( ItemInstance item )
void SetClipAmmo( ItemInstance item, int amount )
override void OnInstanced( ItemInstance item )
```

| Member | Description |
|--------|-------------|
| `AmmoType` | The ammo definition ID this weapon uses. Empty for melee weapons. |
| `ClipSize` | Maximum ammo this weapon can hold in its magazine. |
| `WeaponModel` | Model used when the weapon is held (viewmodel or world attachment). |
| `TwoHanded` | Whether this weapon is two-handed (prevents offhand use). |
| `AlwaysRaised` | If true, this weapon skips raise/lower (e.g., toolgun, physgun). |
| `FireWhenLowered` | If true, this weapon can fire even when lowered (e.g., fists). |
| `GetActions` |  |
| `GetClipAmmo` | Get the current ammo in this weapon's clip. |
| `SetClipAmmo` | Set the current ammo in this weapon's clip. |
| `OnInstanced` |  |

---
