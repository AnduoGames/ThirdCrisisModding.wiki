Perversion is a Stat on Characters. To get Jennas Perversion, we need to get her character and get her perversion stat.

```csharp
var perversionStat = Character.Get("Jenna").GetStat("stat_perversion");
if (perversionStat.Value >= 100)
{
    Debug.Log("Jenna has at least 100 perversion!");

    // Increase Perversion by 10
    perversionStat.BaseValue += 10;
}
```