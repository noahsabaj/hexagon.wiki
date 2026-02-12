# Plugins

Plugins are the primary extension point for Hexagon. Your schema itself is a plugin.

### Defining a Plugin

```csharp
[HexPlugin( "My Plugin", Description = "Does stuff", Author = "Me", Version = "1.0", Priority = 50 )]
public class MyPlugin : IHexPlugin
{
    public void OnPluginLoaded()
    {
        // Register items, factions, commands, config, etc.
    }

    public void OnPluginUnloaded()
    {
        // Cleanup (optional)
    }
}
```

### Priority

The `Priority` value controls load order. **Lower numbers load first.**

| Priority | Use Case |
|---|---|
| 1-49 | Core/foundation plugins that other plugins depend on. |
| 50 | Recommended for schemas. |
| 100 | Default. Use for optional addon plugins. |
| 100+ | Plugins that need to override schema behavior. |

### Adding Event Hooks

Listener interfaces must live on **Components** so that `Scene.GetAll<T>()` can discover them. The standard pattern is to create a hooks Component and attach it to the `HexagonFramework` GameObject:

```csharp
[HexPlugin( "My Schema", Priority = 50 )]
public class MyPlugin : IHexPlugin
{
    public void OnPluginLoaded()
    {
        // Attach hooks component to the framework GameObject
        HexagonFramework.Instance.GameObject.GetOrAddComponent<MyHooks>();
    }

    public void OnPluginUnloaded() { }
}

public class MyHooks : Component, ICharacterLoadedListener, ICharacterCreatedListener
{
    public void OnCharacterLoaded( HexPlayerComponent player, HexCharacter character )
    {
        // Handle character load
    }

    public void OnCharacterCreated( HexPlayerComponent player, HexCharacter character )
    {
        // Handle character creation
    }
}
```

### Plugin vs Schema

There is no technical difference between a "plugin" and a "schema" -- both use `[HexPlugin]` and `IHexPlugin`. The distinction is conceptual:

- A **schema** is the main gamemode (priority 50, defines factions/items/rules).
- A **plugin** is an optional addon (priority 100+, adds features on top of the schema).
