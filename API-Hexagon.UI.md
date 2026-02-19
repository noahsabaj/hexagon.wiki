# Hexagon.UI

### HexUIManager (sealed) : GameObjectSystem<HexUIManager>

Central UI coordinator. Manages panel visibility, input dispatch, cursor state, and the UI state machine. Scene-level singleton (GameObjectSystem). Schema devs can replace individual panels by adding their own IHexPanel implementations anywhere in the scene. HexUIManager discovers all panels via Scene.GetAll and automatically disables framework defaults that share a PanelName.

```csharp
static HexUIManager Instance
string State { get; set; }
override void Dispose()
void RegisterState( string name, UIStateConfig config )
void SetState( string newState )
IHexPanel FindPanel( string name )
void OpenPanel( string name )
void ClosePanel( string name )
void TogglePanel( string name )
void CloseTopmostPanel()
static HexPlayerComponent GetLocalPlayer()
```

| Member | Description |
|--------|-------------|
| `Instance` | Active HexUIManager instance. |
| `State` | Current UI state. |
| `Dispose` |  |
| `RegisterState` |  |
| `SetState` | Transition to a new UI state. Closes all open panels, then opens those appropriate for the new state. |
| `FindPanel` | Find a panel by name. Schema panels (non-framework) take priority over defaults. |
| `OpenPanel` | Open a panel by name. |
| `ClosePanel` | Close a panel by name. |
| `TogglePanel` | Toggle a panel open/closed by name. |
| `CloseTopmostPanel` | Close the topmost open overlay panel (ESC behavior). |
| `GetLocalPlayer` | Get the local player's HexPlayerComponent. |

### HexUISetup (static)

Static helper that auto-creates the Hexagon UI panel hierarchy if not already present. Creates a ScreenPanel root with a character event bridge and all 13 default panels, each on their own child GameObject. HexUIManager is a GameObjectSystem and is auto-created by the scene — this method only constructs the visual hierarchy (ScreenPanel + panel components).

```csharp
static GameObject UIObject { get; set; }
static void EnsureUI( Scene scene )
```

| Member | Description |
|--------|-------------|
| `UIObject` | The runtime-created UI root GameObject. Any panel that is a descendant of this object is considered a framework default. Schema overrides live elsewhere. |
| `EnsureUI` | Ensure the Hexagon UI panel hierarchy exists in the scene. If the hierarchy already exists (UIObject is valid), this is a no-op. Uses IsValid() instead of null check because UIObject is static and can hold stale references to destroyed GameObjects across editor play/stop cycles. |

### HexUIStates (static)

Default UI states used by the framework.

```csharp
const string Loading
const string Intro
const string CharacterSelect
const string CharacterCreate
const string Gameplay
const string Dead
```

### IHexPanel (interface)

Interface for all Hexagon UI panels. Implement on PanelComponents to allow HexUIManager to discover and coordinate them. To override a default panel, create your own PanelComponent implementing IHexPanel with the same PanelName (e.g. "CharacterSelect") on any GameObject in your scene. The framework default is automatically disabled — no configuration needed.

```csharp
string PanelName { get; }
bool IsOpen { get; }
void Open()
void Close()
```

| Member | Description |
|--------|-------------|
| `PanelName` | Unique name for this panel (e.g. "CharacterSelect", "Inventory"). |
| `IsOpen` | Whether this panel is currently visible. |
| `Open` | Show the panel. |
| `Close` | Hide the panel. |

### NotificationManager (static)

Server-side notification system. Sends toast notifications to specific players. Use this for transient feedback (command results, errors) instead of chat messages.

```csharp
static void Send( HexPlayerComponent target, string message )
static void Send( HexPlayerComponent target, string message, float duration )
static void SendAll( string message )
static void SendAll( string message, float duration )
```

| Member | Description |
|--------|-------------|
| `Send` | Send a notification to a specific player with the default duration. |
| `Send` | Send a notification to a specific player with a custom duration in seconds. |
| `SendAll` | Send a notification to all connected players with the default duration. |
| `SendAll` | Send a notification to all connected players with a custom duration. |

### NotificationPlayerComponent (sealed) : Component

Receives toast notifications from the server. Satellite component on the player GameObject alongside HexPlayerComponent.

### UIStateConfig

Configuration for a UI state.

```csharp
Action OnEnter { get; set; }
bool ForceCursorVisible { get; set; }
bool AllowGameplayInput { get; set; }
```

| Member | Description |
|--------|-------------|
| `OnEnter` | The callback executed when the state is activated (typically used to Open target panels) |
| `ForceCursorVisible` | If true, the mouse cursor is permanently visible (e.g. Character Select, Death Screen) |
| `AllowGameplayInput` | If true, core HUD mechanics (Tab for Scoreboard, I for Inventory) are permitted |

### IHexUIEvent (interface) : ISceneEvent<IHexUIEvent>

UI notification and death screen events.

```csharp
void OnNotificationReceived( string message, float duration )
void OnRespawnRequested( HexPlayerComponent player )
```

---
