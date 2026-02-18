# Hexagon.Attributes

### AttributeBoost

A temporary or permanent modifier to a character's attribute. Boosts stack additively and are evaluated at runtime.

```csharp
string Id { get; set; }
string AttributeId { get; set; }
float Amount { get; set; }
DateTime? ExpiresAt { get; set; }
bool IsExpired
```

| Member | Description |
|--------|-------------|
| `Id` | Unique identifier for this boost (for removal). |
| `AttributeId` | Which attribute this boost modifies (matches AttributeDefinition.UniqueId). |
| `Amount` | Flat amount to add (can be negative for debuffs). |
| `ExpiresAt` | When this boost expires. Null = permanent. |
| `IsExpired` | Whether this boost has expired. |

### AttributeDefinition : GameResource

Defines an attribute type (e.g. Hunger, Stamina, Health). Create .attrib asset files in the s&box editor to define attribute types. Auto-registers with AttributeManager when the asset loads.

```csharp
[Property] string UniqueId { get; set; }
[Property] string DisplayName { get; set; }
[Property] float MinValue { get; set; }
[Property] float MaxValue { get; set; }
[Property] float StartValue { get; set; }
```

| Member | Description |
|--------|-------------|
| `UniqueId` | Unique identifier for this attribute (e.g. "hunger", "stamina"). |
| `DisplayName` | Display name shown in UI. |
| `MinValue` | Minimum value this attribute can reach. |
| `MaxValue` | Maximum value this attribute can reach. |
| `StartValue` | Starting value for new characters. |

### AttributeManager (sealed) : GameObjectSystem<AttributeManager>

Manages attribute definitions and per-character attribute values + boosts. Base values stored in HexCharacterData.AttributeValues keyed by attribute ID. Boosts stored in HexCharacterData.Boosts as a typed list (no JSON double-serialization).

```csharp
static void RegisterDefinition( AttributeDefinition definition )
static AttributeDefinition GetDefinition( string id )
static IReadOnlyDictionary<string, AttributeDefinition> GetAllDefinitions()
static float GetAttribute( HexCharacter character, string attributeId )
static float GetBaseAttribute( HexCharacter character, string attributeId )
static void SetAttribute( HexCharacter character, string attributeId, float value )
static void AddAttribute( HexCharacter character, string attributeId, float amount )
static void AddBoost( HexCharacter character, string attributeId, float amount, TimeSpan? duration, string boostId )
static bool RemoveBoost( HexCharacter character, string boostId )
static void ClearBoosts( HexCharacter character, string attributeId )
static List<AttributeBoost> GetBoosts( HexCharacter character )
static void InitializeCharacter( HexCharacter character )
```

| Member | Description |
|--------|-------------|
| `RegisterDefinition` | Register an attribute definition (called by AttributeDefinition.PostLoad). |
| `GetDefinition` | Get an attribute definition by ID. |
| `GetAllDefinitions` | Get all registered attribute definitions. |
| `GetAttribute` | Get the effective attribute value for a character (base + boosts, clamped). Logs a warning if the attribute ID is not registered (helps catch typos). |
| `GetBaseAttribute` | Get the base attribute value (without boosts). |
| `SetAttribute` | Set the base attribute value. Fires IAttributeChangedListener. Logs a warning if the attribute ID is not registered (helps catch typos). |
| `AddAttribute` | Add to the base attribute value. |
| `AddBoost` | Add a boost to a character's attribute. |
| `RemoveBoost` | Remove a specific boost by ID. |
| `ClearBoosts` | Remove all boosts for a specific attribute. |
| `GetBoosts` | Get the boosts list for a character. The returned list is the live reference — mutating it does not automatically mark dirty; call MarkDirty("Boosts") after. |
| `InitializeCharacter` | Initialize all registered attributes on a character with their start values. Call this when a character is first created. |

### AttributeSet (sealed)

Typed accessor for a character's attributes. Provides indexer syntax as a convenience wrapper over AttributeManager, with no behavior change. Usage: character.Attributes["hunger"]          // get character.Attributes["hunger"] = 50f    // set (fires OnAttributeChanged) character.Attributes.Get("hunger")      // explicit get character.Attributes.Set("hunger", 50f) // explicit set

```csharp
float Get( string id )
void Set( string id, float value )
```

| Member | Description |
|--------|-------------|
| `Get` | Get the effective attribute value (base + boosts, clamped to definition range). |
| `Set` | Set the base attribute value. Fires IHexAttributeEvent.OnAttributeChanged. |

### IHexAttributeEvent (interface) : ISceneEvent<IHexAttributeEvent>

Character attribute value change events.

```csharp
void OnAttributeChanged( HexCharacter character, string attributeId, float oldValue, float newValue )
```

---
