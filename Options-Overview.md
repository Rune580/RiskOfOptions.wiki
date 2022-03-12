Currently there are 2 types of Options available for use with RiskOfOptions, Simple Options, and Complex Options.

"Simple Options" refers to options that take a `ConfigEntry<T>` as a parameter. These options are called simple because they visually represent what the underlying value is, and they are simple for a developer to use.

"Complex Options" are options that don't directly wrap a `ConfigEntry<T>`. These include Buttons that invoke an action when pressed. (Todo : this summary is lacking since there is currently only 1 Complex Option available for use).

Use the sidebar to view more info on each option, including any additional configuration that they may have.

### Configuration

All Options have a Config parameter in their constructor. The Config for each option inherits from a base class `BaseOptionConfig`. Listed below are the configurable Fields in `BaseOptionConfig`.

| Field Name | Type | Default Value | Description |
| ---------- | ---- | ------------- | ----------- |
| name | string | "" | Overrides the name shown |
| description | string | "" | Overrides the description shown |
| category | string | "" | Overrides the section/category |
| restartRequired | bool | false | If set to true, when the option is modified, shows a restart required warning |
| checkIfDisabled | bool delegate | null | If set, the delegate is used to determine if the option should show up as non-interactable if said delegate returns true[^1] |

[^1]: Not all options have fully implemented disabling behavior yet.