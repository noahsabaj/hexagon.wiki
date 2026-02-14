# UI Customization

Hexagon ships with a full set of default Razor UI panels. All panels are overridable by schema developers.

### State Machine

The UI follows a state machine with these states:

```
Loading -> CharacterSelect -> CharacterCreate -> Gameplay -> Dead
```

Transitions:
- **Loading** -- shown while the framework initializes.
- **CharacterSelect** -- player picks from their existing characters (when `character.autoLoad` is false).
- **CharacterCreate** -- player creates a new character.
- **Gameplay** -- the main HUD with chat, inventory, etc.
- **Dead** -- death screen with respawn button.

### Built-In Panels

| Panel Name | State | Description |
|---|---|---|
| `CharacterSelect` | CharacterSelect | List of existing characters to load. |
| `CharacterCreate` | CharacterCreate | Form for creating a new character. |
| `HUD` | Gameplay | Main HUD overlay. |
| `Chat` | Gameplay | Chat input and message history. |
| `Inventory` | Gameplay | Grid inventory panel. |
| `Storage` | Gameplay | Storage container panel (opens alongside inventory). |
| `Vendor` | Gameplay | Vendor buy/sell panel. |
| `Scoreboard` | Gameplay | Player list. |
| `DeathScreen` | Dead | Death overlay with respawn button. |
| `NotificationPanel` | Always | Toast notifications (top-right, auto-dismiss). |
| `CrosshairPanel` | Gameplay | Screen-center crosshair (hides when weapon lowered). |

### IHexPanel Interface

All panels implement `IHexPanel`:

```csharp
public interface IHexPanel
{
    string PanelName { get; }
    bool IsOpen { get; }
    void Open();
    void Close();
}
```

### Auto-Setup

By default, `HexagonFramework.Initialize()` calls `HexUISetup.EnsureUI()` which creates a `ScreenPanel` root with `HexUIManager` and all 9 default panels. If you place a `HexUIManager` in your scene manually, the auto-creation is skipped.

### Replacing a Panel

To replace a built-in panel with your own:

1. Disable the default panel component on the auto-created UI (or place your own `HexUIManager` and panels manually).
2. Create your own Razor `PanelComponent` that implements `IHexPanel` with the same `PanelName`.
3. Add it to a GameObject with a `ScreenPanel` in your scene.

```csharp
public class MyCustomHud : PanelComponent, IHexPanel
{
    public string PanelName => "HUD";
    public bool IsOpen { get; private set; }

    public void Open()
    {
        IsOpen = true;
        StateHasChanged();
    }

    public void Close()
    {
        IsOpen = false;
        StateHasChanged();
    }

    protected override int BuildHash() => HashCode.Combine( IsOpen );
}
```

### Controlling UI State

```csharp
// Switch state
HexUIManager.Instance.SetState( UIState.Gameplay );
HexUIManager.Instance.SetState( UIState.Dead );

// Open/close specific panels
HexUIManager.Instance.OpenPanel( "Inventory" );
HexUIManager.Instance.ClosePanel( "Inventory" );
```

### Input Bindings

| Key | Action |
|---|---|
| TAB | Toggle Scoreboard |
| I | Toggle Inventory |
| ENTER | Focus Chat input |
| ESC | Close topmost open panel |

### Accessing the Local Player

When writing client-side UI code, use the static helper instead of `Scene.Active`:

```csharp
HexPlayerComponent localPlayer = HexUIManager.GetLocalPlayer();
```

This uses `HexUIManager.Instance.Scene` internally, which is more reliable than `Scene.Active`.

### Notification Toasts

Hexagon includes a toast notification system for transient player feedback (command results, errors, confirmations). Notifications stack in the top-right corner with a purple progress bar that depletes over time.

#### Sending Notifications (Server-Side)

```csharp
// Send with default duration (notification.defaultDuration config, default 8s)
NotificationManager.Send( player, "Item added to inventory." );

// Send with custom duration
NotificationManager.Send( player, "You have been warned.", 12f );

// Send to all connected players
NotificationManager.SendAll( "Server restarting in 5 minutes." );
NotificationManager.SendAll( "Event starting!", 15f );
```

Command results (from `CommandManager.Execute`) are automatically routed to toast notifications instead of chat messages.

#### Listening for Notifications (Client-Side)

Implement `INotificationReceivedListener` on a Component to react to incoming toasts:

```csharp
public class MyNotificationLogger : Component, INotificationReceivedListener
{
    public void OnNotificationReceived( string message, float duration )
    {
        Log.Info( $"Toast received: {message} ({duration}s)" );
    }
}
```

#### Hover-to-Pause

Players can hover over a notification to pause its timer. The progress bar freezes and the toast won't dismiss until the mouse leaves.

### Crosshair

Hexagon provides a simple Razor-based crosshair panel (white cross with center dot). It integrates with the weapon raise/lower system.

The crosshair is visible when:
- The player has an active character and is alive
- `crosshair.enabled` config is true (default)
- The weapon is raised (when `crosshair.hideWhenLowered` is true, default)

To replace the crosshair with a custom design, remove the `CrosshairPanel` component from the UI GameObject and add your own `PanelComponent` with custom SCSS.
