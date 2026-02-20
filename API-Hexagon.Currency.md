# Hexagon.Currency

### CurrencyManager (static)

Manages character currency. Uses the "Money" CharVar on HexCharacterData for storage, which triggers existing dirty tracking and networking automatically.

```csharp
static event Func<Characters.HexCharacter, int
static string Format( int amount )
static int GetMoney( HexCharacter character )
static void GiveMoney( HexCharacter character, int amount, string reason )
static bool TakeMoney( HexCharacter character, int amount, string reason )
static void SetMoney( HexCharacter character, int amount, string reason )
static bool CanAfford( HexCharacter character, int amount )
```

| Member | Description |
|--------|-------------|
| `int` |  |
| `Format` | Format a money amount with the configured currency symbol (e.g. "$500"). |
| `GetMoney` | Get a character's current money. |
| `GiveMoney` | Give money to a character. Amount must be positive. |
| `TakeMoney` | Take money from a character. Returns false if they can't afford it. |
| `SetMoney` | Set a character's money to an exact amount. |
| `CanAfford` | Check if a character can afford a given amount. |

### IHexCurrencyEvent (interface) : ISceneEvent<IHexCurrencyEvent>

Currency/money permission and change events.

```csharp
bool CanMoneyChange( HexCharacter character, int oldAmount, int newAmount, string reason )
void OnMoneyChanged( HexCharacter character, int oldAmount, int newAmount, string reason )
```

---
