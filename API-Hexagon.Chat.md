# Hexagon.Chat

### ICChat : IChatClass

Default in-character chat. No prefix. Range-limited. Format: {Name} says "{message}"

```csharp
string Name
string Prefix
float Range
Color Color
bool CanHear( HexPlayerComponent speaker, HexPlayerComponent listener )
bool CanSay( HexPlayerComponent speaker, string message )
string Format( HexPlayerComponent speaker, string message )
```

### YellChat : IChatClass

Yell chat. Prefix: /y. Extended range. Format: {Name} yells "{message}!"

```csharp
string Name
string Prefix
float Range
Color Color
bool CanHear( HexPlayerComponent speaker, HexPlayerComponent listener )
bool CanSay( HexPlayerComponent speaker, string message )
string Format( HexPlayerComponent speaker, string message )
```

### WhisperChat : IChatClass

Whisper chat. Prefix: /w. Short range. Format: {Name} whispers "{message}"

```csharp
string Name
string Prefix
float Range
Color Color
bool CanHear( HexPlayerComponent speaker, HexPlayerComponent listener )
bool CanSay( HexPlayerComponent speaker, string message )
string Format( HexPlayerComponent speaker, string message )
```

### MeChat : IChatClass

Action/emote chat. Prefix: /me. IC range. Format: ** {Name} {message} **

```csharp
string Name
string Prefix
float Range
Color Color
bool CanHear( HexPlayerComponent speaker, HexPlayerComponent listener )
bool CanSay( HexPlayerComponent speaker, string message )
string Format( HexPlayerComponent speaker, string message )
```

### ItChat : IChatClass

Impersonal action chat. Prefix: /it. IC range. Format: ** {message} **

```csharp
string Name
string Prefix
float Range
Color Color
bool CanHear( HexPlayerComponent speaker, HexPlayerComponent listener )
bool CanSay( HexPlayerComponent speaker, string message )
string Format( HexPlayerComponent speaker, string message )
```

### OOCChat : IChatClass

Out-of-character global chat. Prefix: /ooc (alias: //). Format: (OOC) {Name}: {message} Rate-limited by chat.oocDelay config.

```csharp
string Name
string Prefix
float Range
Color Color
bool CanHear( HexPlayerComponent speaker, HexPlayerComponent listener )
bool CanSay( HexPlayerComponent speaker, string message )
string Format( HexPlayerComponent speaker, string message )
```

### LOOCChat : IChatClass

Local out-of-character chat. Prefix: /looc (alias: .//). Format: (LOOC) {Name}: {message}

```csharp
string Name
string Prefix
float Range
Color Color
bool CanHear( HexPlayerComponent speaker, HexPlayerComponent listener )
bool CanSay( HexPlayerComponent speaker, string message )
string Format( HexPlayerComponent speaker, string message )
```

### RollChat : IChatClass

Dice roll chat. Prefix: /roll. IC range. Format: ** {Name} rolled {1-100} out of 100 ** The message text is ignored; a random roll is generated.

```csharp
string Name
string Prefix
float Range
Color Color
bool CanHear( HexPlayerComponent speaker, HexPlayerComponent listener )
bool CanSay( HexPlayerComponent speaker, string message )
string Format( HexPlayerComponent speaker, string message )
```

### PMChat : IChatClass

Private message chat. Prefix: /pm. Direct to a single player. First word after prefix is the target player name. Format: [PM from {Name}]: {message}

```csharp
string Name
string Prefix
float Range
Color Color
bool CanHear( HexPlayerComponent speaker, HexPlayerComponent listener )
bool CanSay( HexPlayerComponent speaker, string message )
string Format( HexPlayerComponent speaker, string message )
```

### EventChat : IChatClass

Event announcer chat. Prefix: /event. Global range. Requires admin flag. Format: ** {message} **

```csharp
string Name
string Prefix
float Range
Color Color
bool CanHear( HexPlayerComponent speaker, HexPlayerComponent listener )
bool CanSay( HexPlayerComponent speaker, string message )
string Format( HexPlayerComponent speaker, string message )
```

### ChatManager (sealed) : GameObjectSystem<ChatManager>

Central chat routing system. Registers chat classes, parses prefixes, routes messages to the correct chat class, and delegates to CommandManager for non-chat / prefixed input.

```csharp
static event Func<HexPlayerComponent, IChatClass
static void Register( IChatClass chatClass )
static void RegisterAlias( string alias, string targetPrefix )
static IChatClass GetChatClass( string prefix )
static IChatClass GetDefaultChat()
static IReadOnlyDictionary<string, IChatClass> GetAllChatClasses()
static void ProcessMessage( HexPlayerComponent sender, string rawMessage )
static void SendSystemMessage( HexPlayerComponent target, string message )
static void SendDirectMessage( HexPlayerComponent sender, Connection target, IChatClass chatClass, string formatted )
```

| Member | Description |
|--------|-------------|
| `IChatClass` |  |
| `Register` | Register a chat class. If prefix is empty, it becomes the default IC chat. |
| `RegisterAlias` | Register an alias for a chat class prefix (e.g. "//" → "ooc"). |
| `GetChatClass` | Get a registered chat class by prefix. |
| `GetDefaultChat` | Get the default (no-prefix) chat class. |
| `GetAllChatClasses` | Get all registered chat classes. |
| `ProcessMessage` | Process a raw message from a player. Handles prefix parsing, chat class routing, and falls through to CommandManager for unrecognized / prefixed input. |
| `SendSystemMessage` | Send a system message to a specific player only. |
| `SendDirectMessage` | Send a formatted message to specific recipients with a given chat class appearance. Useful for PM and other targeted chat. |

### HexChatComponent (sealed) : Component

Network bridge for the chat system. Singleton component that lives on the Hexagon Services GameObject. Provides RPCs for sending and receiving chat messages. Color is passed as 3 floats (r, g, b) for RPC safety.

```csharp
static HexChatComponent Instance { get; set; }
[Rpc.Host] void SendMessage( string rawMessage )
void ReceiveMessage( string senderName, string chatClassName, string formattedMessage, float colorR, float colorG, float colorB )
```

| Member | Description |
|--------|-------------|
| `Instance` |  |
| `SendMessage` | Called by clients to send a raw chat message to the server. The server will parse, permission-check, and route it. |
| `ReceiveMessage` | Server-to-client broadcast of a formatted chat message. Only sent to filtered recipients via Rpc.FilterInclude. |

### IChatClass (interface)

Defines a chat class (IC, OOC, Yell, Whisper, etc.). Implement this interface and register with ChatManager to add custom chat types.

```csharp
string Name { get; }
string Prefix { get; }
float Range { get; }
Color Color { get; }
bool CanHear( HexPlayerComponent speaker, HexPlayerComponent listener )
bool CanSay( HexPlayerComponent speaker, string message )
string Format( HexPlayerComponent speaker, string message )
```

| Member | Description |
|--------|-------------|
| `Name` | Display name of this chat class (e.g. "In-Character", "OOC"). |
| `Prefix` | The prefix that triggers this chat class (e.g. "/y", "/w", "/me"). Empty string means this is the default chat class (no prefix needed). |
| `Range` | Maximum range in units. 0 = global (all players). |
| `Color` | The color of this chat class in the chat panel. |
| `CanHear` | Check if a listener can hear a message from this speaker. Called per-recipient after range filtering. |
| `CanSay` | Check if a speaker is allowed to send a message in this chat class. Return false to block (e.g. rate limits, permissions). |
| `Format` | Format the message for display (e.g. '{Name} says "{message}"'). |

### IHexChatEvent (interface) : ISceneEvent<IHexChatEvent>

Chat message events — permission, server-side dispatch, client-side receipt, focus.

```csharp
bool CanSendChatMessage( HexPlayerComponent sender, IChatClass chatClass, string message )
void OnChatMessage( HexPlayerComponent sender, IChatClass chatClass, string rawMessage, string formattedMessage )
void OnChatMessageReceived( string senderName, string chatClassName, string formattedMessage, Color color )
void OnChatFocusRequested()
```

---
