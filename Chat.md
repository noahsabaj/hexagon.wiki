# Chat

Chat in Hexagon is routed through **chat classes**. Each class defines a communication channel with its own prefix, range, formatting, and color.

### Defining a Chat Class

Implement the `IChatClass` interface:

```csharp
public class RadioChat : IChatClass
{
    public string Name => "Radio";
    public string Prefix => "/r";            // players type "/r Hello" to use this channel
    public float Range => 0;                 // 0 = global (heard by everyone)
    public Color Color => new Color( 0.4f, 0.8f, 0.4f );

    public bool CanHear( HexPlayerComponent listener, HexPlayerComponent speaker )
    {
        // Only police faction can hear the radio
        return listener.Character?.Data.Faction == "police";
    }

    public bool CanSay( HexPlayerComponent player )
    {
        // Only police faction can transmit on the radio
        return player.Character?.Data.Faction == "police";
    }

    public string Format( HexPlayerComponent player, string message )
    {
        var name = player.Character?.GetVar<string>( "Name" ) ?? "Unknown";
        return $"[RADIO] {name}: {message}";
    }
}
```

### Registering

```csharp
ChatManager.Register( new RadioChat() );
```

### Built-In Chat Classes

| Class | Prefix | Range | Description |
|---|---|---|---|
| IC | *(none)* | Config-based | In-character speech. Default channel. |
| OOC | `//` | Global | Out-of-character. |
| Yell | `!` | Config-based (extended) | Loud in-character speech. |
| Whisper | `/w` | Config-based (short) | Quiet in-character speech. |
| Local | `/l` | Config-based | Alias for IC range. |

Chat ranges are controlled by config keys: `chat.icRange`, `chat.yellRange`, `chat.whisperRange`.
