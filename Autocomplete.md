# Autocomplete

Tab completes command names, then argument values. `bool` and `enum` parameters complete with zero setup.

## Per-parameter attributes (preferred)

```csharp
public static void GiveCommand(Action<string> reply,
    [Suggest(typeof(Players), nameof(Players.Suggest))] string target,
    [SuggestValues("Sword", "Shield")] string item)
```

| Attribute | Use |
|---|---|
| `[SuggestValues("a", "b")]` | Fixed list, any parameter type. |
| `[Suggest(nameof(MyMethod))]` | Same-class static method: `()` or `(AutoCompleteContext)`. |
| `[Suggest(typeof(Shared), nameof(Shared.Method))]` | Shared across classes. |

Providers return candidates; UniTerminal filters and sorts them. `AutoCompleteContext` carries `Prefix`, `ArgIndex` (as typed — response callback skipped), `ParamName`, `TypedArgs`.

## Examples

**Fixed list** — works on any parameter type, even `int`:

```csharp
[ConsoleCommand("coins", Description = "Grants coins.")]
public static void CoinsCommand(Action<string, bool> response,
    [SuggestValues("50", "250", "1000", "5000")] int amount = 250)
```

**Same-class provider** — static method returning candidates:

```csharp
[ConsoleCommand("spawn", Description = "Spawns an entity.")]
public static void SpawnCommand([Suggest(nameof(GetEntityNames))] string entityName)
{ ... }

private static IEnumerable<string> GetEntityNames()
{
    return new[] { "Slime", "Goblin", "Dragon" };
}
```

**Shared provider** — one source reused across commands:

```csharp
public static void GiveCommand(Action<string> reply,
    [Suggest(typeof(Players), nameof(Players.Suggest))] string target)
{ ... }

static class Players
{
    public static IEnumerable<string> Suggest(AutoCompleteContext ctx) => AllPlayers;
}
```

## Code-registered providers

Attributes can't hold function references, so anything else — lambdas closing over live game data, method groups, existing static methods — is registered at startup instead:

```csharp
UniTerminal.RegisterSuggestions<FoodId>(ctx => FoodDb.AllNames); // every FoodId param
UniTerminal.RegisterSuggestions("give", "item", ctx => ItemDb.FindMatches(ctx.Prefix)); // one param
```

Resolution order: attributes → registered providers → `bool`/`enum` built-ins.

## Legacy (obsolete)

`AutoCompleteProvider = nameof(Method)` on `[ConsoleCommand]` still works (one provider per command, you filter `string` variants yourself), but migrate to per-parameter attributes when you touch those commands.
