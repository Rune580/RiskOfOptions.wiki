# THIS IS OUT OF DATE

# Overview
**Risk Of Options 2.0 is still in development as such these documents may be out of date. This document was last edited for commit [a341eb8](https://github.com/RuneMasterGaming/RiskOfOptions/commit/a341eb838a7a76f011e8b45ea0f2ab0e0a8f6ac0) on April 17 2021.**

TODO write incredible overview on the different options available.

| Options |
| -------- |
| [Check Box](#check-box) |
| [Slider](#slider) |
| [Step Slider](#step-slider) |
| [Key Bind](#key-bind) |

## Check Box
![Check Box Preview Image]()

The check box option displays a UI Element resembling a check box (Shocking I know).  
A check box option invokes a `UnityAction<bool>()` when its value has changed.

| Properties | Value |
| -------- | -------- |
| Type | bool |
| UnityAction on value change | &#9745; |
| Can prompt restart | &#9745; |
| Can be overridden | &#9745; |
| Can override | &#9745; |
| Can be hidden | &#9745; |

### Methods
```CSharp
AddCheckBox(string name, string description, bool defaultValue, string categoryName, CheckBoxOverride checkBoxOverride, bool restartRequired = false, bool visibility = true)
AddCheckBox(string name, string description, bool defaultValue, string categoryName, bool restartRequired = false, bool visibility = true)
AddCheckBox(string name, object[] description, bool defaultValue, string categoryName, CheckBoxOverride checkBoxOverride, bool restartRequired = false, bool visibility = true)
AddCheckBox(string name, object[] description, bool defaultValue, string categoryName, bool restartRequired = false, bool visibility = true)

```

### Examples

**TODO: Add images to examples**

#### Example 1
Let's take a look at a simple example to begin with.
```CSharp
ModSettingsManager.AddCheckBox("Example Check Box 1", "Example Check Box 1 Description", false, "Examples");
```
The first 2 parameters are the name and description of the check box.  
The string passed in for the name is used as both the display name and the name of the option. The string passed in for the description
will be displayed on the mod options screen when said option is selected.  

The 3rd parameter is the default value of the check box. This is used either when the mod is installed for the first time, or the option was not found in the options.dat file.

The 4th parameter is the name of the category that the check box belongs to. Generally a category needs to be made beforehand with `CreateCategory("Examples")` but it can be omitted as RiskOfOptions will generate one if said category is not found.

Said example will create a check box on the mod options menu, under the category `Examples`, with the name `Example Check Box 1`, and if this is the first time the game has been launched with this check box, it will be unchecked by default.

#### Example 2
Now let's look at something more complex.

**TODO: put more complex example here**

## Slider
![Slider Preview Image]()

A slider option invokes a `UnityAction<float>()` when it's value has changed.

| Properties | Value |
| -------- | -------- |
| Type | float |
| UnityAction on value change | &#9745; |
| Can prompt restart | &#9746; |
| Can be overridden | &#9745; |
| Can override | &#9746; |
| Can be hidden | &#9745; |

### Methods
**TODO: Insert methods.**

### Examples
**TODO: Insert examples.**

## Step Slider
![Step Slider Preview Image]()

A step slider is visually similar to a normal slider, but instead can only move in increments or steps.
Invokes a `UnityAction<float>()` when it's value has changed.

| Properties | Value |
| -------- | -------- |
| Type | float |
| UnityAction on value change | &#9745; |
| Can prompt restart | &#9746; |
| Can be overridden | &#9745; |
| Can override | &#9746; |
| Can be hidden | &#9745; |

### Methods
**TODO: Insert methods.**

### Examples
**TODO: Insert examples.**

## Key Bind
![Key Bind Preview Image]()

A key bind option on the mod user end lets a user change a keybind to a specific key, on the developers end this provides a keycode.  
**This does not fire off an event when the specific key is pressed! This only fires an event when the keycode has changed! It is up to the mod developer to handle detecting the button press, this only provides the keycode they should check against.**  

A key bind option invokes a `UnityAction<KeyCode>()` when the keycode has changed.

| Properties | Value |
| -------- | -------- |
| Type | KeyCode |
| UnityAction on value change | &#9745; |
| Can prompt restart | &#9746; |
| Can be overridden | &#9746; |
| Can override | &#9746; |
| Can be hidden | &#9745; |

### Methods
**TODO: Insert methods.**

### Examples
**TODO: Insert examples.**