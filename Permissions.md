# Permissions

Hexagon uses a **flag-based** permission system. Each character has a `Flags` string where each character represents a permission.

### Default Flags

| Flag | Name | Description |
|---|---|---|
| `p` | Physgun | Can use the physics gun. |
| `t` | Toolgun | Can use the tool gun. |
| `e` | Entity | Can spawn entities. |
| `o` | Door | Can manage any door. |
| `v` | Vendor | Can manage any vendor. |
| `a` | Admin | Server administrator. |
| `s` | Superadmin | Bypasses all permission checks. |

### API

```csharp
// Check
bool isAdmin = character.HasFlag( 'a' );
bool canBuild = PermissionManager.HasPermission( character, "pet" ); // has p, e, AND t?

// Grant/Revoke
character.GiveFlag( 'a' );
character.TakeFlag( 'a' );
```

### Custom Permission Logic

For dynamic permission checks (e.g., VIP status, time-based access), implement `IPermissionCheckListener` on a Component:

```csharp
public class VipPermissions : Component, IPermissionCheckListener
{
    public bool CanPerformAction( HexCharacter character, string permission )
    {
        // VIP characters bypass certain checks
        if ( character.GetData<bool>( "isVip" ) && permission == "e" )
            return true;

        return character.HasFlag( permission[0] );
    }
}
```
