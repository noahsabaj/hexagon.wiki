# Configuration

The `HexConfig` system provides persistent, admin-controlled server settings.

### Registering Config Values

Register your config keys in `OnPluginLoaded()`:

```csharp
public void OnPluginLoaded()
{
    HexConfig.Add( "gameplay.walkSpeed", 200f, "Default walk speed", "Gameplay" );
    HexConfig.Add( "gameplay.runSpeed", 320f, "Default run speed", "Gameplay" );
    HexConfig.Add( "gameplay.maxCarryWeight", 50, "Max carry weight in kg", "Gameplay" );
}
```

### Reading Values

```csharp
float speed = HexConfig.Get<float>( "gameplay.walkSpeed", 200f );
int maxWeight = HexConfig.Get<int>( "gameplay.maxCarryWeight", 50 );
```

The second parameter is a fallback value used if the key has no registered default and no override.

### Writing Values (Admin)

```csharp
HexConfig.Set( "gameplay.walkSpeed", 150f );
```

### Resetting to Default

```csharp
HexConfig.Reset( "gameplay.walkSpeed" );
```

### Change Callbacks

You can register a callback that fires when a config value changes:

```csharp
HexConfig.Add( "gameplay.walkSpeed", 200f, "Walk speed", "Gameplay",
    onChange: ( oldVal, newVal ) =>
    {
        Log.Info( $"Walk speed changed from {oldVal} to {newVal}" );
    }
);
```

### Built-In Config Keys

| Key | Default | Description |
|---|---|---|
| `framework.saveInterval` | 300 | Auto-save interval in seconds. |
| `framework.debug` | false | Enable debug logging. |
| `character.maxPerPlayer` | 5 | Max characters per player. |
| `character.autoLoad` | false | Auto-load last character on connect (false = show character list). |
| `chat.icRange` | 600 | IC chat hearing range in units. |
| `chat.yellRange` | 1200 | Yell chat hearing range. |
| `chat.whisperRange` | 200 | Whisper chat hearing range. |
| `inventory.defaultWidth` | 6 | Default inventory grid width. |
| `inventory.defaultHeight` | 4 | Default inventory grid height. |
| `currency.symbol` | "$" | Currency display symbol. |
| `currency.startingAmount` | 0 | Default starting money. |
| `notification.defaultDuration` | 8 | Toast notification duration in seconds. |
| `notification.maxVisible` | 5 | Max simultaneous toast notifications. |
| `crosshair.enabled` | true | Show crosshair on screen. |
| `crosshair.hideWhenLowered` | true | Hide crosshair when weapon is lowered. |
| `door.breachable` | true | Enable shootlock (lock damage) globally. |
| `door.lockHealth` | 100 | Default lock HP for breachable doors. |
| `door.kickEnabled` | true | Enable door kicking globally. |
| `door.kickDamage` | 34 | Damage per kick (3 kicks to breach at default). |
| `door.kickTime` | 3.0 | Kick action duration in seconds. |
