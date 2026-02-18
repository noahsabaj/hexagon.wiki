# Hexagon.Persistence

### AutoSaveSystem (sealed) : GameObjectSystem<AutoSaveSystem>

Periodically auto-saves all dirty characters and inventories. Replaces the manual tick that was previously in CharacterManager.Update(). The save interval is read from config: "framework.saveInterval" (default 300 seconds).

### CollectionIndex (sealed)

In-memory index for a DatabaseManager collection field. Speeds up DatabaseManager.Select() for frequently queried fields (e.g., SteamId on characters, OwnerId on inventories). Without an index, Select() does a full collection scan. With an index, it does a dictionary lookup. Register via DatabaseManager.RegisterIndex("characters", "SteamId"). The index is built lazily on first use and maintained on Save() / Delete() calls.

```csharp
bool IsBuilt
void Build( IEnumerable<(string key, T document )
void Invalidate()
List<string> Lookup( string fieldValue )
void OnSave( string docKey, T document )
void OnDelete( string docKey )
```

| Member | Description |
|--------|-------------|
| `IsBuilt` | Whether the index has been built yet. |
| `Build` | Build the index by scanning all documents in the collection. Called lazily on first use or explicitly via RegisterIndex. |
| `Invalidate` | Invalidate the index so it will be rebuilt on next use. Called when the collection changes (Save/Delete). |
| `Lookup` | Look up document keys by field value. Returns null if the index has not been built. |
| `OnSave` | Update the index after a document is saved. |
| `OnDelete` | Update the index after a document is deleted. |

### DatabaseManager (sealed) : GameObjectSystem<DatabaseManager>

JSON-based persistence layer using FileSystem.Data. Documents are organized into collections (directories) and identified by string keys. All data is cached in memory for fast reads, with writes going to disk. Converted from a static class to a GameObjectSystem so the in-memory cache is scoped to the scene and cleared on scene reload. All public methods remain static via facades — callers need no changes. Structure on disk: hexagon/{collection}/{key}.json

```csharp
override void Dispose()
static void Save<T>( string collection, string key, T document )
static T Load<T>( string collection, string key )
static void Delete( string collection, string key )
static bool Exists( string collection, string key )
static List<T> LoadAll<T>( string collection )
static List<T> Select<T>( string collection, Func<T, bool> predicate )
static List<string> GetKeys( string collection )
static string NewId()
static void RegisterIndex<T>( string collection, string fieldName, Func<T, string> keySelector )
static List<T> SelectByField<T>( string collection, string fieldName, string fieldValue )
```

| Member | Description |
|--------|-------------|
| `Dispose` |  |
| `Save` | Save a document to a collection. Serializes to JSON and writes to disk. |
| `Load` | Load a document from a collection. Checks cache first, then disk. Returns default(T) if not found. |
| `Delete` | Delete a document from a collection. |
| `Exists` | Check if a document exists in a collection. |
| `LoadAll` | Load all documents from a collection. Scans the collection directory for JSON files. |
| `Select` | Load all documents from a collection that match a predicate. |
| `GetKeys` | Get all document keys in a collection. |
| `NewId` | Generate a unique ID for a new document. |
| `RegisterIndex` | Register an in-memory index for fast field lookups on a collection. Must be called before any SelectByField() queries on this collection+field. The index is built lazily on first use and maintained on Save() / Delete(). |
| `SelectByField` | Select documents whose indexed field equals fieldValue. Requires a prior RegisterIndex() call for this collection + fieldName. The index is built lazily on first query and kept current via Save() / Delete(). |

---
