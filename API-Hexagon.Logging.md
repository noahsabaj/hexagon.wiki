# Hexagon.Logging

### LogType (enum)

Types of log entries for categorization and filtering.

### LogEntry

A single log entry recording a player action or system event.

```csharp
DateTime Timestamp { get; set; }
LogType Type { get; set; }
ulong SteamId { get; set; }
string PlayerName { get; set; }
string Message { get; set; }
```

### HexLog (static)

Server-side logging system for tracking player actions and system events. Logs are date-partitioned into separate database collections for efficient querying. Storage: hexagon/logs_YYYY-MM-DD/{guid}.json

```csharp
static void Add( LogType type, HexPlayerComponent player, string message )
static void Add( LogType type, string message )
static List<LogEntry> GetLogs( DateTime date )
static List<LogEntry> GetLogs( DateTime date, LogType type )
static List<LogEntry> GetLogsForPlayer( DateTime date, ulong steamId )
```

| Member | Description |
|--------|-------------|
| `Add` | Record a log entry for a player action. |
| `Add` | Record a system log entry with no associated player. |
| `GetLogs` | Get all log entries for a specific date. |
| `GetLogs` | Get all log entries for a specific date and type. |
| `GetLogsForPlayer` | Get all log entries for a specific date and player. |

### IHexLogEvent (interface) : ISceneEvent<IHexLogEvent>

Real-time log entry events.

```csharp
void OnLog( LogEntry entry )
```

---
