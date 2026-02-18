# Hexagon.Inventory

### HexInventory

A grid-based inventory. Items occupy Width x Height cells at specific (X, Y) positions. Supports receiver-based networking - only players who should see this inventory receive its contents. Inventories are persisted to the database and restored when characters load.

```csharp
string Id { get; set; }
int Width { get; set; }
int Height { get; set; }
string OwnerId { get; set; }
string Type { get; set; }
List<string> ItemIds { get; set; }
bool CanItemFit( int x, int y, int w, int h, string excludeItemId )
bool AddAt( Items.ItemInstance item, int x, int y )
bool Add( Items.ItemInstance item )
bool Remove( string itemId )
bool Move( string itemId, int newX, int newY )
bool Transfer( string itemId, HexInventory target, int? targetX, int? targetY )
bool HasItem( string definitionId )
int CountItem( string definitionId )
bool IsFull
int ItemCount
void AddReceiver( Connection conn )
void RemoveReceiver( Connection conn )
IReadOnlySet<Connection> GetReceivers()
void Save()
```

| Member | Description |
|--------|-------------|
| `Id` | Unique database ID for this inventory. |
| `Width` | Grid width in cells. |
| `Height` | Grid height in cells. |
| `OwnerId` | The character ID that owns this inventory. Empty for world containers. |
| `Type` | Inventory type identifier (e.g. "main", "bag", "container"). |
| `ItemIds` | IDs of items in this inventory (for persistence). |
| `CanItemFit` | Check if an item of given size can fit at position (x, y). |
| `AddAt` | Add an item instance to this inventory at a specific position. Returns true if successful. |
| `Add` | Add an item instance to the first available slot. Returns true if successful. |
| `Remove` | Remove an item from this inventory. |
| `Move` | Move an item within this inventory to a new position. |
| `Transfer` | Transfer an item from this inventory to another. |
| `HasItem` | Check if this inventory has an item with the given definition ID. |
| `CountItem` | Count items with the given definition ID. |
| `IsFull` | Check if the inventory is full (no 1x1 slot available). |
| `ItemCount` | Number of items in the inventory. |
| `AddReceiver` | Add a player as a receiver of this inventory's contents. They will receive the full inventory state. |
| `RemoveReceiver` | Remove a player from this inventory's receivers. |
| `GetReceivers` | Get all current receivers. |
| `Save` | Save this inventory's metadata to the database. |

### InventorySnapshot

Snapshot of an inventory's state for client-side caching.

```csharp
string Id { get; set; }
string OwnerId { get; set; }
string Type { get; set; }
int Width { get; set; }
int Height { get; set; }
List<ItemSnapshot> Items { get; set; }
```

### ItemSnapshot

Snapshot of a single item instance within an inventory.

```csharp
string Id { get; set; }
string DefinitionId { get; set; }
int X { get; set; }
int Y { get; set; }
Dictionary<string, object> Data { get; set; }
```

### VendorCatalogEntry

Catalog entry sent to clients when opening a vendor.

```csharp
string DefinitionId { get; set; }
string DisplayName { get; set; }
string Description { get; set; }
string Category { get; set; }
int BuyPrice { get; set; }
int SellPrice { get; set; }
```

### HexInventoryComponent (sealed) : Component

Singleton network bridge for the inventory system. Lives on the Hexagon Services GameObject. Server-side: flushes dirty inventories to receivers via RPCs. Client-side: caches inventory snapshots for UI consumption. Also handles item action RPCs (move, transfer, drop, use) and vendor buy/sell RPCs.

```csharp
static HexInventoryComponent Instance { get; set; }
IReadOnlyDictionary<string, InventorySnapshot> ClientInventories
InventorySnapshot GetClientInventory( string id )
List<VendorCatalogEntry> CurrentVendorCatalog { get; set; }
string CurrentVendorId { get; set; }
string CurrentVendorName { get; set; }
void ReceiveInventorySnapshot( InventorySnapshot snapshot )
void ReceiveInventoryRemoved( string inventoryId )
void ReceiveVendorCatalog( string vendorId, string vendorName, List<VendorCatalogEntry> catalog )
void ReceiveVendorResult( bool success, string message )
[Rpc.Host] void RequestMoveItem( string inventoryId, string itemId, int newX, int newY )
[Rpc.Host] void RequestTransferItem( string sourceInvId, string itemId, string targetInvId, int x, int y )
[Rpc.Host] void RequestDropItem( string inventoryId, string itemId )
[Rpc.Host] void RequestUseItem( string inventoryId, string itemId )
[Rpc.Host] void RequestBuyItem( string vendorId, string definitionId )
[Rpc.Host] void RequestSellItem( string vendorId, string itemInstanceId )
```

| Member | Description |
|--------|-------------|
| `Instance` |  |
| `ClientInventories` | Client-side inventory cache, keyed by inventory ID. |
| `GetClientInventory` | Get a cached inventory snapshot by ID (client-side). |
| `CurrentVendorCatalog` | The most recently received vendor catalog (client-side). |
| `CurrentVendorId` | The vendor ID for the currently open vendor (client-side). |
| `CurrentVendorName` | The vendor name for the currently open vendor (client-side). |
| `ReceiveInventorySnapshot` | Server sends an inventory snapshot to filtered receivers. InventorySnapshot is passed as a typed parameter — no JSON serialization in the RPC path. |
| `ReceiveInventoryRemoved` | Server notifies clients that an inventory is no longer available. |
| `ReceiveVendorCatalog` | Server sends a vendor catalog to the client. Catalog is passed as a typed List — no JSON serialization in the RPC path. |
| `ReceiveVendorResult` | Server sends a vendor operation result to the client. |
| `RequestMoveItem` | Client requests to move an item within an inventory. |
| `RequestTransferItem` | Client requests to transfer an item between inventories. |
| `RequestDropItem` | Client requests to drop an item from an inventory into the world. |
| `RequestUseItem` | Client requests to use an item from an inventory. |
| `RequestBuyItem` | Client requests to buy an item from a vendor. |
| `RequestSellItem` | Client requests to sell an item to a vendor. |

### InventoryManager (sealed) : GameObjectSystem<InventoryManager>

Manages inventory lifecycle: creation, restoration, persistence, and dirty tracking. Converted from a static class to a GameObjectSystem so that per-scene mutable state (_inventories, _dirtyInventories) is scoped to the scene and cleared on scene reload. All public methods remain static via facades — callers need no changes.

```csharp
override void Dispose()
static IReadOnlyDictionary<string, HexInventory> Inventories
static HexInventory Create( int width, int height, string ownerId, string type )
static HexInventory CreateDefault( string ownerId, string type )
static HexInventory Get( string inventoryId )
static List<HexInventory> GetForCharacter( string characterId )
static List<HexInventory> LoadForCharacter( string characterId )
static void Delete( string inventoryId )
static void SaveAll()
static void Unload( string inventoryId )
```

| Member | Description |
|--------|-------------|
| `Dispose` |  |
| `Inventories` | All active inventories. |
| `Create` | Create a new inventory and persist it. |
| `CreateDefault` | Create an inventory using the default config dimensions. |
| `Get` | Get an inventory by ID. Loads from database if not in memory. |
| `GetForCharacter` | Get already-loaded inventories for a character from the in-memory cache. Use this for active players whose inventories are guaranteed to be loaded. Use LoadForCharacter() only on first load or for offline characters. |
| `LoadForCharacter` | Load all inventories for a character. |
| `Delete` | Delete an inventory and all its items. |
| `SaveAll` | Save all active inventories and their items. |
| `Unload` | Unload an inventory from memory (e.g. when a character disconnects). Saves first. |

### IHexInventoryEvent (interface) : ISceneEvent<IHexInventoryEvent>

Client-side inventory update/removal and vendor catalog events.

```csharp
void OnInventoryUpdated( string inventoryId )
void OnInventoryRemoved( string inventoryId )
void OnVendorCatalogReceived( string vendorId, string vendorName, List<VendorCatalogEntry> items )
void OnVendorResult( bool success, string message )
```

---
