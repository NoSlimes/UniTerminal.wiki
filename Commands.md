# Commands

## Anatomy

```csharp
[ConsoleCommand("coins", Description = "Grants coins.", Flags = CommandFlags.Cheat)]
public static void CoinsCommand(Action<string, bool> response, int amount = 250)
```

- **Name** (`"coins"`) plus optional `Group` (`"application.quit"` style: `Group = "application"`).
- **Response callback** (optional, first parameter): `Action<string>`, `Action<string, bool>`, or `CommandResponseDelegate`. Skipped for argument indexing in help and autocomplete.
- **Arguments**: any convertible type, `params` arrays, optional defaults.

## Flags (`CommandFlags`)

`None`, `DebugOnly` (debug builds only), `EditorOnly`, `Cheat` (needs `UniTerminal.CheatsEnabled`, toggled by the built-in `enablecheats` command), `Hidden` (excluded from help), `Mod`.

## Aliases

```csharp
[ConsoleCommand("help", Description = "...")]
[CommandAlias("h")]
```

## Custom types

```csharp
UniTerminal.RegisterArgConverter<FoodId>(s => new FoodId(s));
```

After that, any `FoodId` parameter parses from a string automatically.

## Invoking from code

```csharp
UniTerminal.ExecuteCommand("coins 500");
UniTerminal.Log("Hello console.");
```

## Built-ins

`help [command]`, `clear`, `toggleUnityLogs`, plus optional packs (time scale, graphics, physics, prefs, system info) toggled in `Tools → UniTerminal → UniTerminal Window`.
