# Mods & DLC

Commands are baked into the build cache, so assemblies loaded **after** startup (mods, DLC, Addressables) need explicit registration.

## Self-registering mod

```csharp
using System.Reflection;
using NoSlimes.Util.UniTerminal;

public class MyMod : MonoBehaviour
{
    private void Awake()
    {
        UniTerminal.DiscoverCommandsInAssembly(Assembly.GetExecutingAssembly());
    }

    [ConsoleCommand("mod_hello", Description = "Says hello from the mod.")]
    public static void HelloCommand()
    {
        Debug.Log("Hello from MyMod!");
    }
}
```

## External mod loader

```csharp
public void LoadMod(string path)
{
    Assembly modAssembly = Assembly.LoadFrom(path);
    UniTerminal.DiscoverCommandsInAssembly(modAssembly);
}
```

Only for dynamically loaded code — the main game assembly is already cached, don't re-scan it.
