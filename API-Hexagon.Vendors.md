# Hexagon.Vendors

### VendorComponent (sealed) : Component, Component.IPressable

A world-placed vendor NPC that players can interact with to buy and sell items. Interacted with via the USE key (IPressable). Place on any GameObject in the scene. Set VendorId in the editor or let it auto-generate. Configure the catalog via admin commands or the public API.

```csharp
[Property] string VendorId { get; set; }
[Property] string VendorName { get; set; }
VendorData Data
bool CanPress( Component.IPressable.Event e )
bool Press( Component.IPressable.Event e )
void AddItem( string definitionId, int buyPrice, int sellPrice )
bool RemoveItem( string definitionId )
List<VendorItem> GetItems()
VendorItem GetVendorItem( string definitionId )
```

| Member | Description |
|--------|-------------|
| `VendorId` | Unique identifier for this vendor. Auto-generated if empty on enable. |
| `VendorName` | Display name shown in the tooltip and UI. |
| `Data` | The underlying vendor data loaded from the database. |
| `CanPress` |  |
| `Press` |  |
| `AddItem` | Add or update an item in the vendor's catalog. |
| `RemoveItem` | Remove an item from the vendor's catalog. |
| `GetItems` | Get all items in the vendor's catalog. |
| `GetVendorItem` | Get a specific vendor item by definition ID. |

### VendorItem

A single item entry in a vendor's catalog with buy/sell prices.

```csharp
string DefinitionId { get; set; }
int BuyPrice { get; set; }
int SellPrice { get; set; }
```

| Member | Description |
|--------|-------------|
| `DefinitionId` | The ItemDefinition unique ID for this vendor listing. |
| `BuyPrice` | Price a player pays to buy this item. 0 = not for sale. |
| `SellPrice` | Price a player receives when selling this item. 0 = cannot sell. |

### VendorData

Serializable vendor catalog persisted to the database.

```csharp
string VendorId { get; set; }
string VendorName { get; set; }
List<VendorItem> Items { get; set; }
```

| Member | Description |
|--------|-------------|
| `VendorId` | Unique identifier for this vendor. Matches the VendorComponent's VendorId. |
| `VendorName` | Display name of the vendor. |
| `Items` | The items this vendor buys and sells. |

### VendorManager (sealed) : GameObjectSystem<VendorManager>

Manages vendor registration, buy/sell operations, and lookup. VendorComponents register/unregister themselves on enable/disable. Persistence is handled directly by each VendorComponent via DatabaseManager.

```csharp
static event Func<HexPlayerComponent, VendorComponent
static event Func<HexPlayerComponent, VendorComponent
override void Dispose()
static VendorComponent GetVendor( string vendorId )
static IReadOnlyDictionary<string, VendorComponent> GetAllVendors()
```

| Member | Description |
|--------|-------------|
| `VendorComponent` |  |
| `VendorComponent` |  |
| `Dispose` |  |
| `GetVendor` | Get a vendor component by its ID. |
| `GetAllVendors` | Get all registered vendors. |

### IHexVendorEvent (interface) : ISceneEvent<IHexVendorEvent>

Vendor buy/sell permission, transaction, and interaction events.

```csharp
bool CanBuyItem( HexPlayerComponent player, VendorComponent vendor, VendorItem item )
bool CanSellItem( HexPlayerComponent player, VendorComponent vendor, VendorItem item, ItemInstance instance )
void OnItemBought( HexPlayerComponent player, VendorComponent vendor, VendorItem item, ItemInstance instance )
void OnItemSold( HexPlayerComponent player, VendorComponent vendor, VendorItem item )
void OnVendorOpened( HexPlayerComponent player, VendorComponent vendor )
```

---
