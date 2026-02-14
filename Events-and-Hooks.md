# Events & Hooks

Hexagon uses **listener interfaces** for event hooks. Implement these interfaces on a `Component` and add the component to a GameObject in the scene (typically the `HexagonFramework` GameObject). The framework discovers listeners automatically via `Scene.GetAll<T>()`.

### Hook Priority

When multiple listeners exist for the same event, they execute in this order:

```
Plugins (by priority) -> Schema -> Framework defaults
```

### Firing Events

Hexagon provides three event-firing patterns:

```csharp
// Fire: call a method on all listeners
HexEvents.Fire<ICharacterLoadedListener>( x => x.OnCharacterLoaded( player, character ) );

// CanAll: return true only if ALL listeners return true (gating checks)
bool allowed = HexEvents.CanAll<ICanCharacterCreate>( x => x.CanCharacterCreate( player, data ) );

// Reduce: transform a value through all listeners
Vector3 spawnPos = HexEvents.Reduce<IPlayerSpawnListener, Vector3>(
    defaultPos,
    ( listener, pos ) => listener.GetSpawnPosition( connection, pos )
);
```

### All Listener Interfaces

#### Framework Lifecycle

```csharp
public interface IFrameworkInitListener
{
    void OnFrameworkInit();
}

public interface IFrameworkShutdownListener
{
    void OnFrameworkShutdown();
}
```

#### Players

```csharp
public interface IPlayerConnectedListener
{
    void OnPlayerConnected( HexPlayerComponent player, Connection connection );
}

public interface IPlayerDisconnectedListener
{
    void OnPlayerDisconnected( HexPlayerComponent player, Connection connection );
}

public interface IPlayerSpawnListener
{
    Vector3 GetSpawnPosition( Connection connection, Vector3 currentPosition );
}
```

#### Characters

```csharp
public interface ICanCharacterCreate
{
    bool CanCharacterCreate( HexPlayerComponent player, HexCharacterData data );
}

public interface ICharacterCreatedListener
{
    void OnCharacterCreated( HexPlayerComponent player, HexCharacter character );
}

public interface ICharacterLoadedListener
{
    void OnCharacterLoaded( HexPlayerComponent player, HexCharacter character );
}

public interface ICharacterUnloadedListener
{
    void OnCharacterUnloaded( HexPlayerComponent player, HexCharacter character );
}
```

#### Chat

```csharp
public interface ICanSendChatMessage
{
    bool CanSendChatMessage( HexPlayerComponent player, string message );
}

public interface IChatMessageListener
{
    void OnChatMessage( HexPlayerComponent player, string message, IChatClass chatClass );
}

public interface IChatMessageReceivedListener
{
    void OnChatMessageReceived( string playerName, string message, Color color );
}
```

#### Commands

```csharp
public interface ICanRunCommandListener
{
    bool CanRunCommand( HexPlayerComponent player, HexCommand command );
}
```

#### Currency

```csharp
public interface ICanMoneyChangeListener
{
    bool CanMoneyChange( HexCharacter character, int oldAmount, int newAmount );
}

public interface IMoneyChangedListener
{
    void OnMoneyChanged( HexCharacter character, int oldAmount, int newAmount );
}
```

#### Permissions

```csharp
public interface IPermissionCheckListener
{
    bool CanPerformAction( HexCharacter character, string permission );
}
```

#### Doors

```csharp
public interface ICanUseDoorListener
{
    bool CanUseDoor( HexPlayerComponent player, DoorComponent door );
}

public interface IDoorUsedListener
{
    void OnDoorUsed( HexPlayerComponent player, DoorComponent door );
}

public interface IDoorOwnerChangedListener
{
    void OnDoorOwnerChanged( DoorComponent door, string oldOwnerId, string newOwnerId, bool isFaction );
}

public interface IDoorDamagedListener
{
    void OnDoorDamaged( HexPlayerComponent attacker, DoorComponent door, float damage, int remainingHealth );
}

public interface IDoorBreachedListener
{
    void OnDoorBreached( HexPlayerComponent attacker, DoorComponent door );
}

public interface ICanKickDoorListener
{
    bool CanKickDoor( HexPlayerComponent player, DoorComponent door );
}
```

#### Items

```csharp
public interface IItemConsumedListener
{
    void OnItemConsumed( HexPlayerComponent player, ItemInstance item );
}
```

#### Loadouts

```csharp
public interface ICanApplyLoadoutListener
{
    bool CanApplyLoadout( HexPlayerComponent player, HexCharacter character, ClassDefinition classDef );
}

public interface ILoadoutAppliedListener
{
    void OnLoadoutApplied( HexPlayerComponent player, HexCharacter character, List<ItemInstance> items );
}
```

#### Storage

```csharp
public interface ICanOpenStorageListener
{
    bool CanOpenStorage( HexPlayerComponent player, StorageComponent storage );
}

public interface IStorageOpenedListener
{
    void OnStorageOpened( HexPlayerComponent player, StorageComponent storage );
}

public interface IStorageClosedListener
{
    void OnStorageClosed( HexPlayerComponent player, StorageComponent storage );
}
```

#### Vendors

```csharp
public interface ICanBuyItemListener
{
    bool CanBuyItem( HexPlayerComponent player, VendorComponent vendor, string itemDefId );
}

public interface ICanSellItemListener
{
    bool CanSellItem( HexPlayerComponent player, VendorComponent vendor, ItemInstance item );
}

public interface IItemBoughtListener
{
    void OnItemBought( HexPlayerComponent player, VendorComponent vendor, ItemInstance item );
}

public interface IItemSoldListener
{
    void OnItemSold( HexPlayerComponent player, VendorComponent vendor, ItemInstance item );
}

public interface IVendorOpenedListener
{
    void OnVendorOpened( HexPlayerComponent player, VendorComponent vendor );
}
```

#### UI

```csharp
public interface IDeathScreenRespawnListener
{
    void OnRespawnRequested( HexPlayerComponent player );
}

public interface IChatFocusRequestListener
{
    void OnChatFocusRequested();
}

public interface INotificationReceivedListener
{
    void OnNotificationReceived( string message, float duration );
}
```

#### Logging

```csharp
public interface ILogListener
{
    void OnLog( LogEntry entry );
}
```
