Every character has stats. By default, the game assigns each character 12 stats that we hardcoded. You can add stats on top of that to specific characters yourself:

```csharp
var stat = new Stat()
{
    Name = "Modded Stat",
    BaseMax = 40,
    ID = "stat_unique_modded_stat_name",
    DisplayColor = Color.magenta
};

// Get Jennas Character
var jenna = Character.Get("Jenna");

// Add the stat
stat.AddToCharacter(jenna);

// Set a default value
jenna.GetStat(stat.ID).BaseValue = 20;
```