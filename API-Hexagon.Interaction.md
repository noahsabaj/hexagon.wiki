# Hexagon.Interaction

### ActionBarComponent (sealed) : Component

Per-player server-side action bar logic. Holds the active timed action, performs per-frame stare/distance validation, and fires completion/cancellation. Added to the player GameObject alongside HexPlayerComponent.

```csharp
string Text
float StartTime
float EndTime
Action<HexPlayerComponent> Callback
GameObject StareTarget
Action OnCancel
float MaxDistance
bool HasAction
void SetAction( string text, float time, Action<HexPlayerComponent> callback )
void DoStaredAction( GameObject target, string text, float time, Action<HexPlayerComponent> callback, Action onCancel, float maxDistance )
void CancelAction()
static event Func<HexPlayerComponent, string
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
| `HasAction` | Returns true if this player has an active timed action. |
| `SetAction` | Start a timed action with a progress bar. Any existing action is replaced. |
| `DoStaredAction` | Start a stared action that cancels if the player looks away or moves too far. |
| `CancelAction` | Cancel the current action. Fires the cancel callback if set. |
| `string` |  |

### ActionBarManager (static)

Thin facade over per-player <see cref="ActionBarComponent"/> instances. Preserves the existing static API so callers don't need changes. Usage: ActionBarManager.SetAction(player, "Searching...", 3f, callback) Stared: ActionBarManager.DoStaredAction(player, target, "Lockpicking...", 5f, callback, onCancel)

```csharp
static void SetAction( HexPlayerComponent player, string text, float time, Action<HexPlayerComponent> callback )
static void DoStaredAction( HexPlayerComponent player, GameObject target, string text, float time, Action<HexPlayerComponent> callback, Action onCancel, float maxDistance )
static void CancelAction( HexPlayerComponent player )
static bool HasAction( HexPlayerComponent player )
```

| Member | Description |
|--------|-------------|
| `SetAction` | Start a timed action with a progress bar for the given player. Any existing action is replaced. |
| `DoStaredAction` | Start a stared action that cancels if the player looks away from the target or moves too far. |
| `CancelAction` | Cancel the current action for a player. Fires the cancel callback if set. |
| `HasAction` | Returns true if the player has an active timed action. |

### ActionBarPlayerComponent (sealed) : Component

Client-side action bar state and RPCs. Satellite component on the player GameObject alongside HexPlayerComponent.

```csharp
float ActionStartTime { get; set; }
float ActionEndTime { get; set; }
string ActionText { get; set; }
event Action OnActionBarChanged
```

| Member | Description |
|--------|-------------|
| `ActionStartTime` | Client-side: start time of the current action bar. |
| `ActionEndTime` | Client-side: end time of the current action bar. |
| `ActionText` | Client-side: text label for the current action bar. |
| `OnActionBarChanged` | Client-side: fired when action bar state changes. |

### WeaponRaiseComponent (sealed) : Component

Per-player component handling weapon raise/lower state. Weapons default to lowered (cannot fire). Hold R for configurable duration to toggle. When raised, there's a short delay before firing is allowed. Schema weapon code should check CanFire before allowing shots. Special weapons can set AlwaysRaised or FireWhenLowered on WeaponItemDef.

```csharp
static event Func<HexPlayerComponent, bool
[Sync] bool IsWeaponRaised { get; set; }
bool CanFire { get; set; }
[Rpc.Host] void RequestToggleRaise()
void SetRaised( bool raised )
void ToggleRaised()
```

| Member | Description |
|--------|-------------|
| `bool` |  |
| `IsWeaponRaised` | Whether the weapon is currently raised. Synced to all players for animations. |
| `CanFire` | Server-side: whether the player can fire right now. Only true when raised and the fire delay has elapsed. |
| `RequestToggleRaise` | Server RPC: client requests to toggle weapon raise state. |
| `SetRaised` | Server-side: explicitly set the raise state. |
| `ToggleRaised` | Server-side: toggle between raised and lowered. |

### IHexActionEvent (interface) : ISceneEvent<IHexActionEvent>

Timed action bar events — start permission, completion, cancellation, UI updates.

```csharp
bool CanStartAction( HexPlayerComponent player, string actionText )
void OnActionCompleted( HexPlayerComponent player, string actionText )
void OnActionCancelled( HexPlayerComponent player, string actionText )
void OnActionBarUpdated( HexPlayerComponent player )
```

### IHexWeaponEvent (interface) : ISceneEvent<IHexWeaponEvent>

Weapon raise/fire permission and state change events.

```csharp
bool CanRaiseWeapon( HexPlayerComponent player )
void OnWeaponRaised( HexPlayerComponent player, bool isRaised )
bool CanFireWeapon( HexPlayerComponent player )
```

---
