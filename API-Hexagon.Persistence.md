# Hexagon.Persistence

### DatabaseManager (static)

JSON-based persistence layer using s&box's FileSystem.Data. Documents are organized into collections (directories) and identified by string keys. All data is cached in memory for fast reads, with writes going to disk. Structure on disk: hexagon/{collection}/{key}.json

```csharp
static void Save<T>( string collection, string key, T document )
static T Load<T>( string collection, string key )
static void Delete( string collection, string key )
static bool Exists( string collection, string key )
static List<T> LoadAll<T>( string collection )
static List<T> Select<T>( string collection, Func<T, bool> predicate )
static List<string> GetKeys( string collection )
static string NewId()
```

| Member | Description |
|--------|-------------|
| `Save` | Save a document to a collection. Serializes to JSON and writes to disk. |
| `Load` | Load a document from a collection. Checks cache first, then disk. Returns default(T) if not found. |
| `Delete` | Delete a document from a collection. |
| `Exists` | Check if a document exists in a collection. |
| `LoadAll` | Load all documents from a collection. Scans the collection directory for JSON files. |
| `Select` | Load all documents from a collection that match a predicate. |
| `GetKeys` | Get all document keys in a collection. |
| `NewId` | Generate a unique ID for a new document. |

---
