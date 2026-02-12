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
