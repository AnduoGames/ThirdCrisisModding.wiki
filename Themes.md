# Setting Themes
Themes in Third Crisis change UI colors and images at runtime. A prime example of this being used in Third Crisis is during one of the endings (can you guess which one?).

The default theme is the Airship theme, but there are two other themes available to pick from!
1. Theme_Default
2. Theme_BarEnding
3. Theme_Peitho

Switching theme is easy, all you have to do is fetch the theme and apply it like so:
```c#
var theme = ScriptableManager.Get<Theme>("Theme_BarEnding");
ThemeManager.SetTheme(theme);
```