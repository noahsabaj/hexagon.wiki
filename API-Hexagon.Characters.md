# Hexagon.Characters

### CharacterCrudComponent (sealed) : Component

Handles character CRUD RPCs (list, create, load, delete). Satellite component on the player GameObject alongside HexPlayerComponent.

```csharp
List<CharacterListEntry> ClientCharacterList { get; set; }
[Rpc.Host] void RequestCharacterList()
[Rpc.Host] void RequestLoadCharacter( string characterId )
[Rpc.Host] void RequestCreateCharacter( string json )
[Rpc.Host] void RequestDeleteCharacter( string characterId )
```

| Member | Description |
|--------|-------------|
| `ClientCharacterList` | Client-side character list received from the server. |
| `RequestCharacterList` | Client requests their character list from the server. |
| `RequestLoadCharacter` | Client requests to load a specific character. |
| `RequestCreateCharacter` | Client requests to create a new character from JSON data. |
| `RequestDeleteCharacter` | Client requests to delete a character. |

### CharacterManager (sealed) : GameObjectSystem<CharacterManager>

Manages character CRUD operations and CharVar metadata discovery. Converted from a static class to a GameObjectSystem so that per-scene mutable state (_characterLists, _activeCharacters) is scoped to the scene and cleared on scene reload. CharVar metadata (_charVars, _characterDataType) is discovered once and held for the scene's lifetime. All public methods remain static via facades — callers need no changes. Auto-save is handled by <see cref="Persistence.AutoSaveSystem"/>.

```csharp
override void Dispose()
static IReadOnlyDictionary<string, CharVarInfo> CharVars
static CharVarInfo GetCharVarInfo( string name )
static IEnumerable<CharVarInfo> GetPublicCharVars()
static IEnumerable<CharVarInfo> GetLocalCharVars()
static HexCharacter CreateCharacter( HexPlayerComponent player, HexCharacterData data )
static bool LoadCharacter( HexPlayerComponent player, string characterId )
static void UnloadCharacter( HexPlayerComponent player )
static bool DeleteCharacter( HexPlayerComponent player, string characterId )
static List<HexCharacterData> GetCharacterList( ulong steamId )
static HexCharacter GetActiveCharacter( string characterId )
static IReadOnlyDictionary<string, HexCharacter> GetActiveCharacters()
static string ValidateCharacterData( HexCharacterData data )
static void SaveAll()
static HexCharacterData CreateDefaultData()
```

| Member | Description |
|--------|-------------|
| `Dispose` |  |
| `CharVars` | All discovered CharVar metadata. |
| `GetCharVarInfo` | Get CharVar metadata by property name. |
| `GetPublicCharVars` | Get all CharVars that are public (not Local, not NoNetworking). |
| `GetLocalCharVars` | Get all CharVars that are Local (owner-only networking). |
| `CreateCharacter` | Create a new character for a player. |
| `LoadCharacter` | Load a character for a player by character ID. |
| `UnloadCharacter` | Unload the active character from a player (save + disconnect). |
| `DeleteCharacter` | Delete a character permanently. |
| `GetCharacterList` | Get the character list for a player by Steam ID. |
| `GetActiveCharacter` | Get an active character by ID. |
| `GetActiveCharacters` | Get all active characters. |
| `ValidateCharacterData` | Validate character data against CharVar constraints. Returns null if valid, or an error message string if invalid. |
| `SaveAll` | Save all active characters that have dirty data. |
| `CreateDefaultData` | Create an instance of the schema's character data type with defaults applied. |

### CharSyncTarget (enum)

Which HexPlayerComponent [Sync] property this CharVar should feed. Decouples the property name on HexCharacterData from the network sync target — the schema dev's property can be named anything; the SyncTarget declaration is the compile-time mapping.

### CharVarAttribute : Attribute

Marks a property on a HexCharacterData subclass as a character variable. The framework handles persistence, networking, and validation automatically. Usage: [CharVar(Default = "John Doe")] public string Name { get; set; } [CharVar(Local = true)] public int Money { get; set; }  // Owner-only [CharVar(NoNetworking = true)] public Dictionary&lt;string, object&gt; ServerData { get; set; }

```csharp
object Default { get; set; }
bool Local { get; set; }
bool NoNetworking { get; set; }
int MinLength { get; set; }
int MaxLength { get; set; }
bool ReadOnly { get; set; }
int Order { get; set; }
bool ShowInCreation { get; set; }
CharSyncTarget SyncTarget { get; set; }
```

| Member | Description |
|--------|-------------|
| `Default` | Default value for this variable when creating a new character. |
| `Local` | If true, this variable is only networked to the owning player (not broadcast). Use for private data like money, flags, attributes. |
| `NoNetworking` | If true, this variable is never networked. Server-only data. |
| `MinLength` | Minimum string length for validation. Only applies to string properties. |
| `MaxLength` | Maximum string length for validation. Only applies to string properties. |
| `ReadOnly` | If true, this variable cannot be modified after character creation. |
| `Order` | Display order in character creation UI. Lower numbers appear first. |
| `ShowInCreation` | If true, this variable is shown in character creation UI. |
| `SyncTarget` | Which HexPlayerComponent [Sync] property this variable feeds. Only applies to public (non-Local, non-NoNetworking) CharVars. Defaults to None (not mapped to a sync slot). |

### HexCharacter

Runtime wrapper around a character's persistent data. Provides gameplay methods, dirty tracking for efficient saves, and networking helpers. Created when a player loads a character. One active HexCharacter per player at a time.

```csharp
HexCharacterData Data { get; }
HexPlayerComponent Player { get; set; }
bool IsDirty { get; set; }
string Id
ulong SteamId
string Faction
string Class
bool HasFlag( string flag )
bool HasFlags( string flags )
void GiveFlag( string flag )
void TakeFlag( string flag )
T GetData<T>( string key, T defaultValue )
void SetData( string key, object value )
T GetVar<T>( string name, T defaultValue )
void SetVar( string name, object value )
void SetFaction( string factionId )
void SetClass( string classId )
void Ban( TimeSpan? duration )
void Unban()
HashSet<string> GetRecognizedIds()
void AddRecognized( string characterId )
void MarkDirty( string fieldName )
void Save()
IReadOnlySet<string> GetDirtyFields()
```

| Member | Description |
|--------|-------------|
| `Data` | The underlying persistent data. |
| `Player` | The player component this character is attached to. Null if character is not active. |
| `IsDirty` | Whether any data has changed since last save. |
| `Id` |  |
| `SteamId` |  |
| `Faction` |  |
| `Class` |  |
| `HasFlag` | Check if this character has a specific permission flag. |
| `HasFlags` | Check if this character has all flags represented by each character in the string (e.g. HasFlags("as") checks for both "a" and "s"). |
| `GiveFlag` | Grant a permission flag to this character. |
| `TakeFlag` | Remove a permission flag from this character. |
| `GetData` | Get a value from the character's generic data store. |
| `SetData` | Set a value in the character's generic data store. |
| `GetVar` | Get a character variable value by name using reflection. Prefer using the typed property on your HexCharacterData subclass directly. |
| `SetVar` | Set a character variable value by name using reflection. Prefer using the typed property on your HexCharacterData subclass directly, then calling MarkDirty(). |
| `SetFaction` | Set this character's faction. |
| `SetClass` | Set this character's class within their current faction. |
| `Ban` | Ban this character. Pass null duration for permanent ban. |
| `Unban` | Unban this character. |
| `GetRecognizedIds` | Get the set of character IDs this character recognizes. |
| `AddRecognized` | Add a character ID to this character's recognition list. |
| `MarkDirty` | Mark a field as dirty (changed since last save). Call this after modifying character data properties directly. |
| `Save` | Save this character to the database if dirty. |
| `GetDirtyFields` | Get the list of fields that have changed since last save. |

### HexCharacterData (abstract)

Base class for character data. Schema devs extend this with [CharVar] properties to define their character fields. Usage: public class MyCharacter : HexCharacterData { [CharVar(Default = "John Doe", MinLength = 3, MaxLength = 64, Order = 1, SyncTarget = CharSyncTarget.CharacterName)] public string Name { get; set; } [CharVar(Default = "A mysterious stranger.", MinLength = 16, MaxLength = 512, Order = 2, SyncTarget = CharSyncTarget.CharacterDescription)] public string Description { get; set; } [CharVar(Order = 3, SyncTarget = CharSyncTarget.CharacterModel)] public string Model { get; set; } [CharVar(Local = true)] public int Money { get; set; } } The framework auto-discovers the concrete subclass at startup and uses it for all character creation, persistence, and networking.

```csharp
string Id { get; set; }
ulong SteamId { get; set; }
int Slot { get; set; }
string Faction { get; set; }
string Class { get; set; }
HashSet<string> Flags { get; set; }
HashSet<string> RecognizedIds { get; set; }
Dictionary<string, float> AttributeValues { get; set; }
Dictionary<string, object> Data { get; set; }
DateTime CreatedAt { get; set; }
DateTime LastPlayedAt { get; set; }
bool IsBanned { get; set; }
DateTime? BanExpiry { get; set; }
```

| Member | Description |
|--------|-------------|
| `Id` | Unique character ID (generated by the framework). |
| `SteamId` | Steam ID of the player who owns this character. |
| `Slot` | Character slot index (0-based) for this player. |
| `Faction` | The faction this character belongs to (references FactionDefinition name). |
| `Class` | The class within the faction (references ClassDefinition name). Empty if no class. |
| `Flags` | Permission flags assigned to this character (e.g. "a" = admin, "s" = superadmin). |
| `RecognizedIds` | Character IDs this character has been introduced to and can recognize by name. |
| `AttributeValues` | Base attribute values keyed by attribute ID. |
| `Data` | Generic data store for plugin/schema-specific persistent data that doesn't fit into typed CharVar properties. |
| `CreatedAt` | When this character was created. |
| `LastPlayedAt` | When this character was last played. |
| `IsBanned` | Whether this character is currently banned. |
| `BanExpiry` | When the ban expires (null = permanent). |

### CharVarInfo

Metadata about a character variable, discovered via sbox TypeLibrary at startup.

```csharp
string Name { get; set; }
Type PropertyType { get; set; }
CharVarAttribute Attribute { get; set; }
PropertyDescription Property { get; set; }
object GetValue( HexCharacterData data )
void SetValue( HexCharacterData data, object value )
```

### HexModelHandler (sealed) : Component, IHexCharacterEvent

Listens for character load events and applies character model/speeds to the player. Added to the Hexagon Services GameObject during initialization. Potential optimization: This could be converted to a per-player satellite component placed on each player's GameObject, using PostToGameObject() to only receive events for its own player. However, the current scene-wide listener approach works correctly and the overhead is negligible since only one instance processes the event for the correct player via the player parameter. The conversion would also require changing the IHexCharacterEvent broadcast mechanism in CharacterManager, which affects all other listeners (HexUIManager, RecognitionManager, etc.).

### CharacterListEntry

Lightweight DTO for character list sent to clients.

```csharp
string Id { get; set; }
string Name { get; set; }
string Description { get; set; }
string Faction { get; set; }
string Class { get; set; }
DateTime LastPlayed { get; set; }
```

### HexPlayerComponent (sealed) : Component

Core player component. Holds networked character identity data visible to all players, plus server-side references to the full character and connection. Satellite components handle specific subsystems: <list type="bullet"> <item><see cref="CharacterCrudComponent"/> — character list/create/load/delete RPCs</item> <item><see cref="Interaction.ActionBarPlayerComponent"/> — action bar client state</item> <item><see cref="RecognitionPlayerComponent"/> — recognition client state</item> <item><see cref="IntroducePlayerComponent"/> — introduce mechanic RPC</item> <item><see cref="UI.NotificationPlayerComponent"/> — notification RPC</item> </list>

```csharp
[Sync] ulong SteamId { get; set; }
[Sync] string DisplayName { get; set; }
[Sync] string CharacterName { get; set; }
[Sync] string CharacterModel { get; set; }
[Sync] string CharacterDescription { get; set; }
[Sync] string FactionId { get; set; }
[Sync] string ClassId { get; set; }
[Sync] string CharacterId { get; set; }
[Sync] bool HasActiveCharacter { get; set; }
[Sync] bool IsDead { get; set; }
HexCharacter Character { get; set; }
Connection Connection { get; set; }
T GetPrivateVar<T>( string name, T defaultValue )
```

| Member | Description |
|--------|-------------|
| `SteamId` |  |
| `DisplayName` |  |
| `CharacterName` |  |
| `CharacterModel` |  |
| `CharacterDescription` |  |
| `FactionId` |  |
| `ClassId` |  |
| `CharacterId` |  |
| `HasActiveCharacter` |  |
| `IsDead` |  |
| `Character` | The active character for this player. Only valid on the server. |
| `Connection` | The network connection for this player. |
| `GetPrivateVar` | Client-side: get a private CharVar value that was synced from the server. |

### HexPlayerSetup (static)

Static helper that builds and tears down player bodies. On connect, players are bare networked objects. When a character loads, BuildPlayerBody() adds the full player (PlayerController, model, Dresser). When a character unloads, StripPlayerBody() removes everything.

```csharp
static void BuildPlayerBody( HexPlayerComponent player, GameObject prefab )
static void StripPlayerBody( GameObject playerGo )
static void BuildDefaultPlayer( GameObject playerGo )
static void ApplyCharacterToPlayer( HexPlayerComponent player, HexCharacter character )
```

| Member | Description |
|--------|-------------|
| `BuildPlayerBody` | Build the full player body on an existing networked GameObject. Called when a character is loaded for the first time (or after switching characters). |
| `StripPlayerBody` | Strip the player body back to a bare networked object. Removes PlayerController, WeaponRaise, and all child objects (Body, etc.). |
| `BuildDefaultPlayer` | Configure a bare GameObject as a fully functional first-person player. Adds PlayerController, SkinnedModelRenderer (citizen), and Dresser. |
| `ApplyCharacterToPlayer` | Apply character-specific data to an existing player (model, speeds). Called when a character loads or changes. |

### IntroducePlayerComponent (sealed) : Component

Handles the introduce mechanic RPC. Satellite component on the player GameObject alongside HexPlayerComponent.

```csharp
[Rpc.Host] void RequestIntroduce( int level )
```

| Member | Description |
|--------|-------------|
| `RequestIntroduce` | Client requests to introduce themselves. Level: 0=look-at, 1=whisper, 2=talk, 3=yell. |

### RecognitionManager (sealed) : GameObjectSystem<RecognitionManager>

Manages the recognizable names system. Characters are "Unknown" to others until formally introduced. Recognition is one-way and persists across sessions. Factions with IsGloballyRecognized are always known (e.g., police uniforms).

```csharp
static bool DoesRecognize( HexCharacter observer, HexCharacter target )
static bool Recognize( HexCharacter observer, string targetCharacterId )
static int IntroduceToRange( HexPlayerComponent player, float range )
static bool IntroduceToTarget( HexPlayerComponent player, HexPlayerComponent target )
static string GetDisplayName( HexPlayerComponent observer, HexPlayerComponent target )
static string GetDisplayNameForChat( HexPlayerComponent observer, HexPlayerComponent target )
static string FormatForListener( HexPlayerComponent observer, HexPlayerComponent speaker, string formatted )
```

| Member | Description |
|--------|-------------|
| `DoesRecognize` | Server-side: check if observer recognizes target. |
| `Recognize` | Server-side: add target to observer's recognition list. Returns true if newly recognized, false if already known. |
| `IntroduceToRange` | Server-side: introduce a character to all players within range. Returns the number of players who newly recognized the introducer. |
| `IntroduceToTarget` | Server-side: introduce to a specific player. Returns true if the target newly recognized the introducer. |
| `GetDisplayName` | Server-side: get the display name for a target as seen by an observer. Returns "Unknown" if not recognized. |
| `GetDisplayNameForChat` | Server-side: get a chat-friendly display name with truncated description for unknowns. |
| `FormatForListener` | Server-side: format a pre-formatted message replacing the speaker's real name with the recognition-aware name for a specific listener. |

### RecognitionPlayerComponent (sealed) : Component

Client-side character recognition state. Satellite component on the player GameObject alongside HexPlayerComponent. Uses a [Sync] NetList for delta-compressed networking — no JSON, no RPC needed.

```csharp
[Sync] NetList<string> RecognizedIds { get; set; }
bool DoesRecognizeLocal( HexPlayerComponent target )
```

| Member | Description |
|--------|-------------|
| `RecognizedIds` | Synced list of recognized character IDs. Server writes directly; client reads directly. NetList sends only deltas, so no full resync on each change. |
| `DoesRecognizeLocal` | Client-side: check if this player recognizes a target player. |

### IHexCharacterEvent (interface) : ISceneEvent<IHexCharacterEvent>

Character lifecycle events — creation, loading, unloading, recognition.

```csharp
void OnCharacterLoaded( HexPlayerComponent player, HexCharacter character )
void OnCharacterUnloaded( HexPlayerComponent player, HexCharacter character )
void OnCharacterCreated( HexPlayerComponent player, HexCharacter character )
bool CanCharacterCreate( HexPlayerComponent player, HexCharacterData data )
bool CanRecognize( HexCharacter observer, HexCharacter target )
void OnCharacterRecognized( HexPlayerComponent introducer, HexPlayerComponent recognizer )
```

### IHexCrudEvent (interface) : ISceneEvent<IHexCrudEvent>

Character CRUD result events, dispatched on the client after server round-trips. Panels listen for these via ISceneEvent instead of subscribing to C# delegates on CharacterCrudComponent directly.

```csharp
void OnCharacterListReceived()
void OnCharacterCreateResult( bool success, string message )
```

### IHexPlayerEvent (interface) : ISceneEvent<IHexPlayerEvent>

Player connection lifecycle events.

```csharp
void OnPlayerConnected( HexPlayerComponent player, Connection connection )
void OnPlayerDisconnected( HexPlayerComponent player, Connection connection )
Vector3 GetSpawnPosition( Connection connection, Vector3 currentPosition )
```

---
