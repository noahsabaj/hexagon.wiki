# Logging

Hexagon includes a server-side logging system for tracking player actions and system events. Logs are date-partitioned into separate database collections for efficient storage and querying.

### Writing Logs

```csharp
// Log with a player reference
HexLog.Add( LogType.Chat, player, "said something in IC" );
HexLog.Add( LogType.Admin, adminPlayer, "banned character xyz" );
HexLog.Add( LogType.Item, player, "picked up Pistol" );

// Log a system event (no player)
HexLog.Add( LogType.System, "Server started" );
```

### Log Types

| Type | Use Case |
|---|---|
| `Chat` | Chat messages. |
| `Command` | Command execution. |
| `Item` | Item creation, transfer, destruction. |
| `Character` | Character creation, loading, deletion. |
| `Door` | Door lock/unlock, ownership changes. |
| `Vendor` | Buy/sell transactions. |
| `Money` | Currency transfers. |
| `Admin` | Administrative actions. |
| `System` | Framework events, errors. |

### Querying Logs

```csharp
// All logs for today
List<LogEntry> todayLogs = HexLog.GetLogs( DateTime.UtcNow );

// Filtered by type
List<LogEntry> chatLogs = HexLog.GetLogs( DateTime.UtcNow, LogType.Chat );

// Filtered by player
List<LogEntry> playerLogs = HexLog.GetLogsForPlayer( DateTime.UtcNow, steamId );
```

### LogEntry Structure

```csharp
public class LogEntry
{
    public DateTime Timestamp { get; set; }
    public LogType Type { get; set; }
    public ulong SteamId { get; set; }
    public string PlayerName { get; set; }
    public string Message { get; set; }
}
```

### Real-Time Log Monitoring

Implement `ILogListener` on a Component to receive log entries as they are created:

```csharp
public class AdminLogMonitor : Component, ILogListener
{
    public void OnLog( LogEntry entry )
    {
        if ( entry.Type == LogType.Admin )
        {
            // Notify online admins, write to external system, etc.
        }
    }
}
```
