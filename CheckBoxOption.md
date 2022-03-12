## ![Preview](https://thumbs.gfycat.com/JoyfulIllfatedAngelfish-size_restricted.gif)

One of the simplest options available. Displays the underlying bool value as a checkbox.

# Usage

```C#
ConfigEntry<bool> YourConfigEntryHere = Config.Bind(...); 

ModSettingsManager.AddOption(new CheckBoxOption(YourConfigEntryHere));
```

## Constructors
```C#
CheckBoxOption(ConfigEntry<bool> configEntry)
CheckBoxOption(ConfigEntry<bool> configEntry, bool restartRequired)
CheckBoxOption(ConfigEntry<bool> configEntry, CheckBoxConfig config) // Mostly Redundant
```

## Configuration
The CheckBoxOption does not have any additional configuration.