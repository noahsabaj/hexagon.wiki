# Currency

The currency system wraps the character's `Money` CharVar with convenience methods and hooks.

### API

```csharp
int money = CurrencyManager.GetMoney( character );
CurrencyManager.GiveMoney( character, 100 );       // add 100
CurrencyManager.TakeMoney( character, 50 );         // subtract 50
CurrencyManager.SetMoney( character, 500 );          // set to exactly 500
bool canBuy = CurrencyManager.CanAfford( character, 200 ); // has >= 200?
string display = CurrencyManager.Format( 1500 );     // "$1,500"
```

### Hooks

Use listener interfaces to intercept or react to money changes:

```csharp
public class MoneyHooks : Component, ICanMoneyChangeListener, IMoneyChangedListener
{
    public bool CanMoneyChange( HexCharacter character, int oldAmount, int newAmount )
    {
        // Prevent going below 0
        if ( newAmount < 0 ) return false;
        return true;
    }

    public void OnMoneyChanged( HexCharacter character, int oldAmount, int newAmount )
    {
        Log.Info( $"{character.GetVar<string>( "Name" )} money: {oldAmount} -> {newAmount}" );
    }
}
```

### Physical Currency

Use `CurrencyItemDef` to create droppable money items. When a player uses the item, its `DefaultAmount` is added to their character's money and the item is consumed.

```csharp
var cash = TypeLibrary.Create<CurrencyItemDef>();
cash.UniqueId = "money_cash";
cash.DisplayName = "Cash";
cash.Width = 1;
cash.Height = 1;
cash.Category = "Currency";
cash.DefaultAmount = 100; // adds $100 when picked up
ItemManager.Register( cash );
```
