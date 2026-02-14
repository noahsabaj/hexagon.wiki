# Hexagon.Interaction

### ActionBarManager (static)

Manages timed actions with progress bars. Supports basic timed actions and stared actions that cancel if the player looks away from the target. Usage: ActionBarManager.SetAction(player, "Searching...", 3f, callback) Stared: ActionBarManager.DoStaredAction(player, target, "Lockpicking...", 5f, callback, onCancel)

```csharp
string Text
float StartTime
float EndTime
Action<HexPlayerComponent> Callback
GameObject StareTarget
Action OnCancel
float MaxDistance
static void SetAction( HexPlayerComponent player, string text, float time, Action<HexPlayerComponent> callback )
static void DoStaredAction( HexPlayerComponent player, GameObject target, string text, float time, Action<HexPlayerComponent> callback, Action onCancel, float maxDistance )
static void CancelAction( HexPlayerComponent player )
static bool HasAction( HexPlayerComponent player )
```

| Member | Description |
|--------|-------------|
| `Text` |  |
| `StartTime` |  |
| `EndTime` |  |
| `Callback` |  |
| `StareTarget` |  |
| `OnCancel` |  |
| `MaxDistance` |  |
| `SetAction` | Start a timed action with a progress bar for the given player. Any existing action is replaced. |
| `DoStaredAction` | Start a stared action that cancels if the player looks away from the target or moves too far. |
| `CancelAction` | Cancel the current action for a player. Fires the cancel callback if set. |
| `HasAction` | Returns true if the player has an active timed action. |

### WeaponRaiseComponent (sealed) : Component

Per-player component handling weapon raise/lower state. Weapons default to lowered (cannot fire). Hold R for configurable duration to toggle. When raised, there's a short delay before firing is allowed. Schema weapon code should check CanFire before allowing shots. Special weapons can set AlwaysRaised or FireWhenLowered on WeaponItemDef.

```csharp
[Sync] bool IsWeaponRaised { get; set; }
bool CanFire { get; set; }
[Rpc.Host] void RequestToggleRaise()
void SetRaised( bool raised )
void ToggleRaised()
```

| Member | Description |
|--------|-------------|
| `IsWeaponRaised` | Whether the weapon is currently raised. Synced to all players for animations. |
| `CanFire` | Server-side: whether the player can fire right now. Only true when raised and the fire delay has elapsed. |
| `RequestToggleRaise` | Server RPC: client requests to toggle weapon raise state. |
| `SetRaised` | Server-side: explicitly set the raise state. |
| `ToggleRaised` | Server-side: toggle between raised and lowered. |

---
