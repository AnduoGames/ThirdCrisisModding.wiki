<h1>Adding a custom Stat</h1>

Every character has stats. By default, the game assigns each character 12 stats that we hardcoded. You can add stats on top of that to specific characters yourself:

```csharp
var stat = new Stat()
{
    Name = "Modded Stat",
    BaseMax = 40,
    ID = "stat_unique_modded_stat_name",
    DisplayColor = Color.magenta
};

// Add the stat to the global pool of stats. Do this during the OnModInitialized method call. Required to have the stat persist saving and loading.
stat.Initialize();

// Get Jennas Character
var jenna = Character.Get("Jenna");

// Add the stat
stat.AddToCharacter(jenna);

// Set a default value
jenna.GetStat(stat.ID).BaseValue = 20;
```

![image](https://github.com/AnduoGames/ThirdCrisisModding/assets/63800758/af03e1bc-1e5f-4da6-8b21-b962f40e4050)

<h1>Stat Events</h1>

You can hook into a few events on Stats. Globally, you can listen for any Stat's value changing:
```csharp
Stat.OnStatValueChanged.AddListener((info) =>
{
    if(info.Stat.ID == "stat_unique_modded_stat_name")
    {
        Debug.Log("My stat was changed by " + info.Difference);
    }
});
```

Stats also have instanced Eventlisteners:
```csharp
Character.Get("Jenna").GetStat("stat_perversion").OnValueChanged.AddListener((info) =>
{
    Debug.Log("Jenna's perversion changed to " + info.NewAmount);
});
```