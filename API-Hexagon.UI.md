# Hexagon.UI

### UIState (enum)

UI state machine states.

### HexUIManager (sealed) : Component, IHexCharacterEvent

Central UI coordinator. Manages panel visibility, input dispatch, cursor state, and the UI state machine. Lives on the ScreenPanel GameObject. Schema devs can replace individual panels by disabling the defaults and adding their own IHexPanel implementations. HexUIManager discovers panels via Scene.GetAll&lt;IHexPanel&gt;().

```csharp
static HexUIManager Instance { get; set; }
UIState State { get; set; }
void SetState( UIState newState )
IHexPanel FindPanel( string name )
void OpenPanel( string name )
void ClosePanel( string name )
void TogglePanel( string name )
void CloseTopmostPanel()
static HexPlayerComponent GetLocalPlayer()
```

| Member | Description |
|--------|-------------|
| `Instance` |  |
| `State` | Current UI state. |
| `SetState` | Transition to a new UI state. Hides/shows panels appropriate to that state. |
| `FindPanel` | Find a panel by name. Schema panels take priority over framework defaults. |
| `OpenPanel` | Open a panel by name. |
| `ClosePanel` | Close a panel by name. |
| `TogglePanel` | Toggle a panel open/closed by name. |
| `CloseTopmostPanel` | Close the topmost open overlay panel. |
| `GetLocalPlayer` | Get the local player's HexPlayerComponent. |

### HexUISetup (static)

Static helper that auto-creates the full Hexagon UI hierarchy if not already present. Creates a ScreenPanel root with HexUIManager and all 9 default panels.

```csharp
static GameObject UIObject { get; set; }
static void EnsureUI( Scene scene )
```

| Member | Description |
|--------|-------------|
| `UIObject` | The runtime-created UI GameObject containing all default panels. Used by HexUIManager to identify framework defaults vs schema overrides. |
| `EnsureUI` | Ensure HexUIManager and all default panels exist in the scene. If a HexUIManager is already present, this is a no-op. |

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

### IHexUIEvent (interface) : ISceneEvent<IHexUIEvent>

UI notification and death screen events.

```csharp
void OnNotificationReceived( string message, float duration )
void OnRespawnRequested( HexPlayerComponent player )
```

---
