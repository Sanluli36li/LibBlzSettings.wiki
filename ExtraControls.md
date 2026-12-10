# Extra Controls (ExtraControls)

`ExtraControls.lua` is an optional add-on file for LibBlzSettings. Using the `LibBlzSettings.RegisterControl` API from the core, it adds the two controls Blizzard never implemented for the settings UI:

| Control | Value | Description |
| --- | --- | --- |
| `EDITBOX` | 4 | Single-line text input |
| `CHECKBOX_AND_EDITBOX` | 24 | Checkbox + editbox; the editbox is disabled while the checkbox is unchecked |

Both controls require a **caller-provided XML template**. The core deliberately ships no default template, because the same library may be embedded by several addons and hardcoded template names would collide.

## Loading

The default `LibBlzSettings-1.0.xml` loads the core first and then `ExtraControls.lua`, so it works out of the box:

```
Libs\LibStub\LibStub.lua
Libs\LibBlzSettings-1.0\LibBlzSettings-1.0.xml
```

If you do not need those two controls, skip `ExtraControls.lua` and load only the core file — it is smaller:

```
Libs\LibStub\LibStub.lua
Libs\LibBlzSettings-1.0\LibBlzSettings-1.0.lua
```

Difference between the two:

| Loaded file | Available controls | Notes |
| --- | --- | --- |
| `LibBlzSettings-1.0.xml` | All | Core + extras |
| `LibBlzSettings-1.0.lua` | All except `EDITBOX` and `CHECKBOX_AND_EDITBOX` | Those two constants are also defined in `ExtraControls.lua`, so they are `nil` here; entries using them are skipped as an unknown `controlType` and recorded in `LibBlzSettings.invalidSettings` |

With only the core loaded, everything else still works: categories and sub-categories, `settingType`, `COLOR`, the 22/23/29 composite controls, `LIB_SHARED_MEDIA_DROPDOWN` and `OpenToCategory`. `LibStub` is always required.

## EDITBOX (4)

A single-line editbox. The value is a string, and both `ADDON_VARIABLE` and `PROXY` work.

Define a template in your own XML: inherit `SettingsListElementTemplate`, set the mixin to `LibBlzSettingsEditboxControlMixin` (also defined in `ExtraControls.lua`), and call `OnLoad` from the `OnLoad` script. Replace the `_____` prefix with your own unique one so it cannot clash with another addon.

```xml
<Frame name="_____EditboxControlTemplate" inherits="SettingsListElementTemplate" mixin="LibBlzSettingsEditboxControlMixin" virtual="true">
    <Size x="280" y="26"/>
    <Scripts>
        <OnLoad method="OnLoad"/>
    </Scripts>
</Frame>
```

![Editbox](image/editbox.png)

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.EDITBOX,
    settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
    name = "Editbox",
    tooltip = "Editbox tooltip",
    key = "editbox",
    default = "Hello, LibBlzSettings",
    template = "_____EditboxControlTemplate",
},
```

When `template` is missing or does not resolve to a template, the entry is skipped (turn on `LibBlzSettings.debug` to see why). The editbox width follows the row width, the caret no longer jumps to the end while typing, and Enter / Escape clear focus.

## CHECKBOX_AND_EDITBOX (24)

A checkbox plus an editbox: the parent entry is a boolean and the `editbox` child is a string. The editbox is disabled while the checkbox is unchecked, and both are disabled when the whole entry is disabled.

`template` goes on the **parent**. Its structure matches the editbox template above; only the mixin changes to `LibBlzSettingsCheckboxEditboxControlMixin`:

```xml
<Frame name="_____CheckboxEditboxControlTemplate" inherits="SettingsListElementTemplate" mixin="LibBlzSettingsCheckboxEditboxControlMixin" virtual="true">
    <Size x="280" y="26"/>
    <Scripts>
        <OnLoad method="OnLoad"/>
    </Scripts>
</Frame>
```

![Checkbox and editbox](image/checkbox_and_editbox.png)

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.CHECKBOX_AND_EDITBOX,
    settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
    name = "Checkbox and Editbox",
    tooltip = "Checkbox tooltip",
    key = "checkboxEditbox.checkbox",
    default = true,
    template = "_____CheckboxEditboxControlTemplate",
    editbox = {
        settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
        key = "checkboxEditbox.editbox",
        default = "abc",
        -- name / tooltip are optional and default to the parent's
    },
},
```

Besides its own `settingType` / `key` / `default`, the `editbox` child accepts `name` and `tooltip` to override the labels; omit them to reuse the parent's.

## Adding your own controls

`ExtraControls.lua` gets no special treatment — it is just the public API used to implement the two controls above:

```lua
LibBlzSettings.RegisterControl(name, buildFunction, requireArguments, settingMeta)
```

Use `ExtraControls.lua` as the reference: it contains one plain control (the editbox, registering only itself) and one composite control (checkbox + editbox, declaring its child dependency through `requireArguments`). A control registered this way behaves exactly like a built-in one and takes part in `invalidSettings` validation, `isVisible` / `isModifiable` and the rest.

---

Back to [Getting Started](Getting-Started).
