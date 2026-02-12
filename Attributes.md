# Attributes

Attributes are named numerical stats on characters (e.g., hunger, health, strength). They support a **boost system** for temporary buffs and debuffs.

### Defining Attributes

Create `.attrib` asset files in the editor, or register programmatically:

```csharp
var hunger = TypeLibrary.Create<AttributeDefinition>();
hunger.UniqueId = "hunger";
hunger.DisplayName = "Hunger";
hunger.MinValue = 0;
hunger.MaxValue = 100;
hunger.StartValue = 100; // new characters start at 100
AttributeManager.Register( hunger );
```

### API

```csharp
// Get/Set base value
float val = AttributeManager.GetAttribute( character, "hunger" );
AttributeManager.SetAttribute( character, "hunger", 100 );
AttributeManager.AddAttribute( character, "hunger", -10 ); // subtract 10

// Boosts (named, stackable)
AttributeManager.AddBoost( character, "strength", "buff_potion", 15 );
AttributeManager.RemoveBoost( character, "strength", "buff_potion" );
```

### Boost System

Boosts are named bonuses that stack on top of the base value. The **effective value** of an attribute is:

```
effective = base + sum(all boosts)
```

Each boost has a unique key so it can be individually added and removed. This is useful for temporary effects like potions, equipment bonuses, or debuffs.

```csharp
// Base strength is 10
AttributeManager.SetAttribute( character, "strength", 10 );

// Add a potion boost (+15) and an armor boost (+5)
AttributeManager.AddBoost( character, "strength", "potion_of_might", 15 );
AttributeManager.AddBoost( character, "strength", "iron_armor", 5 );

// Effective strength is now 30 (10 + 15 + 5)
float effective = AttributeManager.GetAttribute( character, "strength" );

// Remove the potion boost when it expires
AttributeManager.RemoveBoost( character, "strength", "potion_of_might" );

// Effective strength is now 15 (10 + 5)
```
