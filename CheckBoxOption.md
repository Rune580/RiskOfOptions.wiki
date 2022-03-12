## ![Preview](https://thumbs.gfycat.com/JoyfulIllfatedAngelfish-size_restricted.gif)

One of the simplest options available. Displays the underlying bool value as a checkbox.

# Usage

The simplest way to use this option:
```C#
ConfigEntry<bool> YourConfigEntryHere = Config.Bind(...); 

ModSettingsManager.AddOption(new CheckBoxOption(YourConfigEntryHere));
```

## Constructors
```C#
public CheckBoxOption(ConfigEntry<bool> configEntry)
public CheckBoxOption(ConfigEntry<bool> configEntry, bool restartRequired) // Shorthand for new CheckBoxConfig() { restartRequired = true }
public CheckBoxOption(ConfigEntry<bool> configEntry, CheckBoxConfig config) // Mostly Redundant
```

## Configuration
The CheckBoxOption does not have any additional configuration.