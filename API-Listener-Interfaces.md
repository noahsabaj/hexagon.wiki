# Listener Interfaces

All listener interfaces for the Hexagon event system. Implement on a Component for auto-discovery via `Scene.GetAll<T>()`.

### Core

```csharp
// Called when the Hexagon framework has finished initializing all systems.
interface IFrameworkInitListener
{
    void OnFrameworkInit();
}

// Called when the Hexagon framework is shutting down.
interface IFrameworkShutdownListener
{
    void OnFrameworkShutdown();
}

```

### Attributes

```csharp
// Fired when a character's effective attribute value changes (base or boost change).
interface IAttributeChangedListener
{
    void OnAttributeChanged( HexCharacter character, string attributeId, float oldValue, float newValue );
}

```

### Characters

```csharp
// Called when a player has fully connected and their GameObject is spawned.
interface IPlayerConnectedListener
{
    void OnPlayerConnected( HexPlayerComponent player, Connection connection );
}

// Called when a player disconnects.
interface IPlayerDisconnectedListener
{
    void OnPlayerDisconnected( HexPlayerComponent player, Connection connection );
}

// Override spawn positions for connecting players.
interface IPlayerSpawnListener
{
    Vector3 GetSpawnPosition( Connection connection, Vector3 currentPosition );
}

// Called when a character is loaded for a player.
interface ICharacterLoadedListener
{
    void OnCharacterLoaded( HexPlayerComponent player, HexCharacter character );
}

// Called when a character is unloaded (player switches or disconnects).
interface ICharacterUnloadedListener
{
    void OnCharacterUnloaded( HexPlayerComponent player, HexCharacter character );
}

// Permission hook: can a player create a character? Return false to block.
interface ICanCharacterCreate
{
    bool CanCharacterCreate( HexPlayerComponent player, HexCharacterData data );
}

// Called after a new character is created.
interface ICharacterCreatedListener
{
    void OnCharacterCreated( HexPlayerComponent player, HexCharacter character );
}

// Permission hook: can a character be recognized? Return false to block (e.g., disguise system).
interface ICanRecognizeListener
{
    bool CanRecognize( HexCharacter observer, HexCharacter target );
}

// Fired after a character is recognized by another through introduction.
interface ICharacterRecognizedListener
{
    void OnCharacterRecognized( HexPlayerComponent introducer, HexPlayerComponent recognizer );
}

```

### Chat

```csharp
// Permission hook: can a player send a chat message? Return false to block.
interface ICanSendChatMessage
{
    bool CanSendChatMessage( HexPlayerComponent sender, IChatClass chatClass, string message );
}

// Server-side: fired after a chat message is sent.
interface IChatMessageListener
{
    void OnChatMessage( HexPlayerComponent sender, IChatClass chatClass, string rawMessage, string formattedMessage );
}

// Client-side: fired when a chat message is received.
interface IChatMessageReceivedListener
{
    void OnChatMessageReceived( string senderName, string chatClassName, string formattedMessage, Color color );
}

```

### Commands

```csharp
// Permission hook: can a player run a command? Return false to block.
interface ICanRunCommandListener
{
    bool CanRunCommand( HexPlayerComponent player, HexCommand command );
}

```

### Currency

```csharp
// Permission hook: can a money change occur? Return false to block.
interface ICanMoneyChangeListener
{
    bool CanMoneyChange( HexCharacter character, int oldAmount, int newAmount, string reason );
}

// Fired after a money change has occurred.
interface IMoneyChangedListener
{
    void OnMoneyChanged( HexCharacter character, int oldAmount, int newAmount, string reason );
}

```

### Doors

```csharp
// Permission hook: can a player use this door? Return false to block.
interface ICanUseDoorListener
{
    bool CanUseDoor( HexPlayerComponent player, DoorComponent door );
}

// Fired after a player uses a door (toggle, lock/unlock).
interface IDoorUsedListener
{
    void OnDoorUsed( HexPlayerComponent player, DoorComponent door );
}

// Fired when door ownership changes.
interface IDoorOwnerChangedListener
{
    void OnDoorOwnerChanged( DoorComponent door, string oldOwnerId, string newOwnerId, bool isFaction );
}

// Fired when a door's lock takes damage from shooting or kicking.
interface IDoorDamagedListener
{
    void OnDoorDamaged( HexPlayerComponent attacker, DoorComponent door, float damage, int remainingHealth ); // Called when a door's lock is damaged.
}

// Fired when a door's lock is destroyed and the door is breached open.
interface IDoorBreachedListener
{
    void OnDoorBreached( HexPlayerComponent attacker, DoorComponent door ); // Called when a door's lock breaks and the door swings open.
}

// Permission hook: can a player kick this door? Return false to block.
interface ICanKickDoorListener
{
    bool CanKickDoor( HexPlayerComponent player, DoorComponent door ); // Called before a player attempts to kick a door.
}

```

### Factions

```csharp
// Permission hook: can this loadout be applied? Return false to block.
interface ICanApplyLoadoutListener
{
    bool CanApplyLoadout( HexPlayerComponent player, Characters.HexCharacter character, ClassDefinition classDef ); // Called before a class loadout is applied to a character.
}

// Fired after a class loadout has been applied to a character.
interface ILoadoutAppliedListener
{
    void OnLoadoutApplied( HexPlayerComponent player, Characters.HexCharacter character, List<Items.ItemInstance> items ); // Called after loadout items have been granted to a character.
}

```

### Interaction

```csharp
// Permission hook: can this timed action start? Return false to block.
interface ICanStartActionListener
{
    bool CanStartAction( HexPlayerComponent player, string actionText );
}

// Fired when a timed action completes successfully.
interface IActionCompletedListener
{
    void OnActionCompleted( HexPlayerComponent player, string actionText );
}

// Fired when a timed action is cancelled (looked away, moved too far, or explicit cancel).
interface IActionCancelledListener
{
    void OnActionCancelled( HexPlayerComponent player, string actionText );
}

// Client-side: fired when action bar state changes (for UI updates).
interface IActionBarUpdatedListener
{
    void OnActionBarUpdated( HexPlayerComponent player );
}

// Permission hook: can this player raise their weapon? Return false to block.
interface ICanRaiseWeaponListener
{
    bool CanRaiseWeapon( HexPlayerComponent player );
}

// Fired when a player's weapon raise state changes.
interface IWeaponRaisedListener
{
    void OnWeaponRaised( HexPlayerComponent player, bool isRaised );
}

// Permission hook: can this player fire their weapon? Schema weapon code should check both this hook and WeaponRaiseComponent.CanFire.
interface ICanFireWeaponListener
{
    bool CanFireWeapon( HexPlayerComponent player );
}

```

### Inventory

```csharp
// Client-side: fired when an inventory snapshot is received or updated.
interface IInventoryUpdatedListener
{
    void OnInventoryUpdated( string inventoryId );
}

// Client-side: fired when an inventory is no longer available (e.g. closed storage).
interface IInventoryRemovedListener
{
    void OnInventoryRemoved( string inventoryId );
}

// Client-side: fired when a vendor catalog is received.
interface IVendorCatalogReceivedListener
{
    void OnVendorCatalogReceived( string vendorId, string vendorName, List<VendorCatalogEntry> items );
}

// Client-side: fired when a vendor buy/sell result is received.
interface IVendorResultListener
{
    void OnVendorResult( bool success, string message );
}

```

### Items.Bases

```csharp
// Fired after a consumable item is successfully consumed.
interface IItemConsumedListener
{
    void OnItemConsumed( HexPlayerComponent player, ItemInstance item ); // Called after a consumable item has been used and consumed.
}

```

### Logging

```csharp
// Listener interface for receiving log entries in real-time.
interface ILogListener
{
    void OnLog( LogEntry entry );
}

```

### Permissions

```csharp
// Hook for schema-defined permission checks beyond simple flags. Return false to deny the permission.
interface IPermissionCheckListener
{
    bool OnPermissionCheck( HexPlayerComponent player, string permission );
}

```

### Storage

```csharp
// Permission hook: can a player open this storage container? Return false to block.
interface ICanOpenStorageListener
{
    bool CanOpenStorage( HexPlayerComponent player, StorageComponent storage );
}

// Fired when a player opens a storage container.
interface IStorageOpenedListener
{
    void OnStorageOpened( HexPlayerComponent player, StorageComponent storage );
}

// Fired when a player closes a storage container (release or look away).
interface IStorageClosedListener
{
    void OnStorageClosed( HexPlayerComponent player, StorageComponent storage );
}

```

### UI

```csharp
// Client-side: fired when the chat input should be focused (ENTER pressed).
interface IChatFocusRequestListener
{
    void OnChatFocusRequested();
}

// Fired when the death screen respawn button is pressed. Schema devs implement this to handle respawn logic.
interface IDeathScreenRespawnListener
{
    void OnRespawnRequested( HexPlayerComponent player );
}

// Client-side: fired when a notification toast is received.
interface INotificationReceivedListener
{
    void OnNotificationReceived( string message, float duration ); // Called on the client when a toast notification arrives.
}

```

### Vendors

```csharp
// Permission hook: can a player buy this item? Return false to block.
interface ICanBuyItemListener
{
    bool CanBuyItem( HexPlayerComponent player, VendorComponent vendor, VendorItem item );
}

// Permission hook: can a player sell this item? Return false to block.
interface ICanSellItemListener
{
    bool CanSellItem( HexPlayerComponent player, VendorComponent vendor, VendorItem item, ItemInstance instance );
}

// Fired after a player buys an item from a vendor.
interface IItemBoughtListener
{
    void OnItemBought( HexPlayerComponent player, VendorComponent vendor, VendorItem item, ItemInstance instance );
}

// Fired after a player sells an item to a vendor.
interface IItemSoldListener
{
    void OnItemSold( HexPlayerComponent player, VendorComponent vendor, VendorItem item );
}

// Fired when a player opens/interacts with a vendor.
interface IVendorOpenedListener
{
    void OnVendorOpened( HexPlayerComponent player, VendorComponent vendor );
}

```
