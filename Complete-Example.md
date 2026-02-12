# Complete Example

This section walks through the **Skeleton Schema**, the reference implementation that ships with Hexagon. It demonstrates how all the pieces connect.

### SkeletonCharacter.cs -- Character Data

```csharp
namespace Hexagon.Schema;

public class SkeletonCharacter : HexCharacterData
{
    [CharVar( Default = "John Doe", MinLength = 3, MaxLength = 64, Order = 1, ShowInCreation = true )]
    public string Name { get; set; }

    [CharVar( Default = "A mysterious stranger.", MinLength = 16, MaxLength = 512, Order = 2, ShowInCreation = true )]
    public string Description { get; set; }

    [CharVar( Order = 3, ShowInCreation = true )]
    public string Model { get; set; }

    [CharVar( Local = true, Default = 0 )]
    public int Money { get; set; }
}
```

**What this does:**
- `Name` and `Description` are visible to all players (not `Local`), validated by length, and appear in the character creation form.
- `Model` appears in creation so the player can pick a citizen model.
- `Money` is `Local = true`, so only the owning player sees it (other players cannot see your balance).

### SkeletonPlugin.cs -- Plugin Registration

```csharp
namespace Hexagon.Schema;

[HexPlugin( "Skeleton Schema", Description = "Reference RP schema demonstrating all Hexagon features", Author = "Hexagon", Version = "1.0", Priority = 50 )]
public class SkeletonPlugin : IHexPlugin
{
    public void OnPluginLoaded()
    {
        RegisterFactions();
        RegisterClasses();
        RegisterItems();
        RegisterConfigs();

        // Add SkeletonHooks component to the framework GO for event hooks.
        // Must be a Component so Scene.GetAll<T>() discovers it for listener interfaces.
        var framework = HexagonFramework.Instance;
        if ( framework != null )
        {
            framework.GameObject.GetOrAddComponent<SkeletonHooks>();
        }
    }

    private void RegisterFactions()
    {
        var citizens = TypeLibrary.Create<FactionDefinition>();
        citizens.UniqueId = "citizen";
        citizens.Name = "Citizens";
        citizens.Description = "Regular citizens of the city.";
        citizens.IsDefault = true;
        citizens.MaxPlayers = 0;
        citizens.Color = new Color( 0.29f, 0.565f, 0.886f );
        citizens.StartingMoney = 100;
        citizens.Order = 1;
        FactionManager.Register( citizens );

        var police = TypeLibrary.Create<FactionDefinition>();
        police.UniqueId = "police";
        police.Name = "Civil Protection";
        police.Description = "Law enforcement officers protecting the city.";
        police.IsDefault = false;
        police.MaxPlayers = 4;
        police.Color = new Color( 0.886f, 0.29f, 0.29f );
        police.StartingMoney = 200;
        police.Order = 2;
        FactionManager.Register( police );
    }

    private void RegisterClasses()
    {
        var civilian = TypeLibrary.Create<ClassDefinition>();
        civilian.UniqueId = "civilian";
        civilian.Name = "Civilian";
        civilian.Description = "An ordinary citizen.";
        civilian.FactionId = "citizen";
        civilian.MaxPlayers = 0;
        civilian.Order = 1;
        FactionManager.RegisterClass( civilian );

        var officer = TypeLibrary.Create<ClassDefinition>();
        officer.UniqueId = "officer";
        officer.Name = "Officer";
        officer.Description = "A Civil Protection officer.";
        officer.FactionId = "police";
        officer.MaxPlayers = 0;
        officer.Order = 1;
        FactionManager.RegisterClass( officer );

        var chief = TypeLibrary.Create<ClassDefinition>();
        chief.UniqueId = "chief";
        chief.Name = "Chief";
        chief.Description = "The Chief of Civil Protection.";
        chief.FactionId = "police";
        chief.MaxPlayers = 1;
        chief.Order = 2;
        FactionManager.RegisterClass( chief );
    }

    private void RegisterItems()
    {
        var pistol = TypeLibrary.Create<WeaponItemDef>();
        pistol.UniqueId = "weapon_pistol";
        pistol.DisplayName = "Pistol";
        pistol.Description = "A standard 9mm pistol.";
        pistol.Width = 1;
        pistol.Height = 2;
        pistol.Category = "Weapons";
        pistol.ClipSize = 12;
        pistol.AmmoType = "9mm";
        ItemManager.Register( pistol );

        var baton = TypeLibrary.Create<WeaponItemDef>();
        baton.UniqueId = "weapon_baton";
        baton.DisplayName = "Baton";
        baton.Description = "A standard-issue police baton.";
        baton.Width = 1;
        baton.Height = 2;
        baton.Category = "Weapons";
        baton.ClipSize = 0;
        baton.AmmoType = "";
        ItemManager.Register( baton );

        var cash = TypeLibrary.Create<CurrencyItemDef>();
        cash.UniqueId = "money_cash";
        cash.DisplayName = "Cash";
        cash.Description = "A stack of bills.";
        cash.Width = 1;
        cash.Height = 1;
        cash.Category = "Currency";
        cash.DefaultAmount = 100;
        ItemManager.Register( cash );

        var backpack = TypeLibrary.Create<BagItemDef>();
        backpack.UniqueId = "bag_backpack";
        backpack.DisplayName = "Backpack";
        backpack.Description = "A sturdy backpack for extra storage.";
        backpack.Width = 1;
        backpack.Height = 2;
        backpack.Category = "Storage";
        backpack.BagWidth = 6;
        backpack.BagHeight = 4;
        ItemManager.Register( backpack );

        var policeUniform = TypeLibrary.Create<OutfitItemDef>();
        policeUniform.UniqueId = "outfit_police";
        policeUniform.DisplayName = "Police Uniform";
        policeUniform.Description = "A standard Civil Protection uniform.";
        policeUniform.Width = 1;
        policeUniform.Height = 2;
        policeUniform.Category = "Clothing";
        policeUniform.Slot = "torso";
        ItemManager.Register( policeUniform );

        var ammo = TypeLibrary.Create<AmmoItemDef>();
        ammo.UniqueId = "ammo_9mm";
        ammo.DisplayName = "9mm Ammo";
        ammo.Description = "A box of 9mm rounds.";
        ammo.Width = 1;
        ammo.Height = 1;
        ammo.Category = "Ammo";
        ammo.AmmoType = "9mm";
        ammo.AmmoAmount = 12;
        ItemManager.Register( ammo );
    }

    private void RegisterConfigs()
    {
        Config.HexConfig.Add( "gameplay.walkSpeed", 200f, "Default walk speed", "Gameplay" );
        Config.HexConfig.Add( "gameplay.runSpeed", 320f, "Default run speed", "Gameplay" );
    }
}
```

### SkeletonHooks -- Event Handling

```csharp
namespace Hexagon.Schema;

public class SkeletonHooks : Component,
    ICharacterCreatedListener,
    ICharacterLoadedListener,
    IDeathScreenRespawnListener
{
    // --- Character Created ---

    public void OnCharacterCreated( HexPlayerComponent player, HexCharacter character )
    {
        // Create default inventory for the new character
        var inventory = InventoryManager.CreateDefault( character.Id );

        // Give starting cash
        var cash = ItemManager.CreateInstance( "money_cash", character.Id );
        if ( cash != null )
            inventory.Add( cash );

        // Police faction gets extra starting gear
        if ( character.Data.Faction == "police" )
        {
            var baton = ItemManager.CreateInstance( "weapon_baton", character.Id );
            if ( baton != null )
                inventory.Add( baton );

            var uniform = ItemManager.CreateInstance( "outfit_police", character.Id );
            if ( uniform != null )
                inventory.Add( uniform );
        }
    }

    // --- Character Loaded ---

    public void OnCharacterLoaded( HexPlayerComponent player, HexCharacter character )
    {
        // Apply movement speeds from config
        var walkSpeed = Config.HexConfig.Get<float>( "gameplay.walkSpeed", 200f );
        var runSpeed = Config.HexConfig.Get<float>( "gameplay.runSpeed", 320f );

        character.SetData( "walkSpeed", walkSpeed );
        character.SetData( "runSpeed", runSpeed );

        // Load and sync inventory to the player
        var inventories = InventoryManager.LoadForCharacter( character.Data.Id );
        foreach ( var inv in inventories )
        {
            inv.AddReceiver( player.Connection );
        }
    }

    // --- Death Screen Respawn ---

    public void OnRespawnRequested( HexPlayerComponent player )
    {
        ServerRespawn();
    }

    [Rpc.Host]
    private void ServerRespawn()
    {
        var caller = Rpc.Caller;
        if ( caller == null ) return;

        var player = HexGameManager.GetPlayer( caller );
        if ( player == null || !player.IsDead ) return;

        player.IsDead = false;

        // Teleport to spawn position
        var spawnPos = new Vector3( 0, 0, 100 );
        foreach ( var gm in Scene.GetAll<HexGameManager>() )
        {
            spawnPos = gm.SpawnPosition;
            break;
        }

        player.GameObject.WorldPosition = spawnPos;
    }
}
```

### How It All Connects

1. **SkeletonCharacter** defines four CharVars: `Name`, `Description`, `Model`, and `Money`. The first three appear in the character creation UI (`ShowInCreation = true`). `Money` is `Local = true` so only the owning player sees it.

2. **SkeletonPlugin** is discovered by `PluginManager` via the `[HexPlugin]` attribute. At priority 50, it loads before default-priority plugins. During `OnPluginLoaded()`, it:
   - Registers two factions (Citizens and Civil Protection) with `FactionManager`.
   - Registers three classes (Civilian, Officer, Chief) linked to those factions.
   - Registers six item definitions covering all built-in item types.
   - Registers two config values for movement speed.
   - Attaches `SkeletonHooks` to the framework GameObject for event handling.

3. **SkeletonHooks** implements three listener interfaces:
   - `ICharacterCreatedListener` -- gives new characters a default inventory and starting items. Police faction characters also receive a baton and uniform.
   - `ICharacterLoadedListener` -- applies config-based movement speeds and syncs inventory to the player's client by adding them as a receiver.
   - `IDeathScreenRespawnListener` -- handles the respawn button from the death screen by sending an `[Rpc.Host]` call to the server, which resets the dead state and teleports the player to the spawn point.

This pattern -- **data class + plugin + hooks component** -- is the standard structure for any Hexagon schema. Scale it up by adding more factions, items, commands, chat classes, and hook implementations as your gamemode requires.
