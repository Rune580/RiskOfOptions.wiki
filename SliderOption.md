## ![Preview](https://thumbs.gfycat.com/LimpingSlimyHedgehog-size_restricted.gif)

Maps the float value to a slider.

# Usage

```C#
ConfigEntry<float> YourConfigEntryHere = Config.Bind(...); 

ModSettingsManager.AddOption(new SliderOption(YourConfigEntryHere));
```
or
```C#
ConfigEntry<float> YourConfigEntryHere = Config.Bind(...); 

ModSettingsManager.AddOption(new SliderOption(YourConfigEntryHere, new SliderConfig() { /* Configure stuff here */ }));
```

## Constructors
```C#
SliderOption(ConfigEntry<float> configEntry)
SliderOption(ConfigEntry<float> configEntry, bool restartRequired)
SliderOption(ConfigEntry<float> configEntry, SliderConfig config)
```

## Configuration
| Field Name | Type | Default Value | Description |
| ---------- | ---- | ------------- | ----------- |
| min | float | 0 | The minimum value of the slider |
| max | float | 100 | The maximum value of the slider |
| formatString | string | "{0:0}%" | The format string used for the numeric label. Don't know what this is or how to use it? Check out this [doc](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings#use-standard-numeric-format-strings) |