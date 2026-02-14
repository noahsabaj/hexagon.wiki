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

##### Door Breach System

Doors support lock breaching via damage (shootlock) and kicking. When a locked door's `LockHealth` reaches 0, the lock breaks and the door swings open.

**Shootlock:** `DoorComponent` implements `Component.IDamageable`. Any damage source (bullets, explosions) reduces lock health when the door is locked and `door.breachable` is enabled.

**Kicking:** Call `DoorComponent.TryKick(player)` to start a timed kick action. The framework handles the action bar and damage. Schema decides how to trigger it (keybind, alt-use, command, etc.).

```csharp
// In a command or keybind handler:
var door = trace.GameObject?.GetComponent<DoorComponent>();
if ( door != null )
    door.TryKick( player );

// Repair a breached lock:
door.RepairLock(); // Resets health to max and re-locks
```

**Breach config:**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `door.breachable` | bool | true | Enable shootlock globally. |
| `door.lockHealth` | int | 100 | Default lock HP. |
| `door.kickEnabled` | bool | true | Enable door kicking. |
| `door.kickDamage` | int | 34 | Damage per kick (3 kicks to breach at default). |
| `door.kickTime` | float | 3.0 | Kick action duration in seconds. |

Per-door lock health is persisted in `DoorData.LockHealth` and `DoorData.MaxLockHealth`. Set to -1 to use config defaults.

**Breach hooks:**

- `IDoorDamagedListener` -- fired when a lock takes damage.
- `IDoorBreachedListener` -- fired when a lock breaks.
- `ICanKickDoorListener` -- return false to prevent kicking.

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

### Weapon Raise/Lower

Weapons default to **lowered** (cannot fire). Players **hold R** for a configurable duration to toggle between raised and lowered states. This prevents instant combat and encourages roleplay.

#### How It Works

- `WeaponRaiseComponent` is auto-added to every player via `HexPlayerSetup`
- **Hold R** (configurable `weapon.raiseTime`) to toggle raise/lower
- When raised, there's a short `weapon.fireDelay` before firing is allowed
- `[Sync] IsWeaponRaised` replicates to all players for animations
- When lowered: holdtype set to 0 (passive), `CanFire = false`

#### Weapon Exemptions

On `WeaponItemDef`:
- `AlwaysRaised = true` — weapon skips raise/lower entirely (toolgun, physgun)
- `FireWhenLowered = true` — weapon can fire even when lowered (fists)

#### Schema Integration

```csharp
// In your weapon's fire logic:
var raise = player.GetComponent<WeaponRaiseComponent>();
if ( raise != null && !raise.CanFire )
    return; // Weapon is lowered or raise delay hasn't elapsed

// Programmatic control:
raise.SetRaised( true );
raise.ToggleRaised();
```

#### Hooks

- `ICanRaiseWeaponListener` — return false to prevent raising
- `IWeaponRaisedListener` — fired when raise state changes
- `ICanFireWeaponListener` — additional permission check for firing

#### Configuration

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `weapon.raiseTime` | float | 0.5 | Seconds to hold R to toggle |
| `weapon.alwaysRaised` | bool | false | Disable raise/lower globally |
| `weapon.fireDelay` | float | 0.5 | Delay after raising before can fire |
