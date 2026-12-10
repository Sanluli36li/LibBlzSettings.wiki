# Getting Started

## Dependencies and Loading

Before you begin, you need to add `LibStub` and `LibBlzSettings-1.0` to your addon folder, and add the following to your toc file:

```
Libs\LibStub\LibStub.lua
Libs\LibBlzSettings-1.0\LibBlzSettings-1.0.xml
```

The XML loads `LibBlzSettings-1.0.lua` (the library itself) followed by `ExtraControls.lua` (optional extras). `ExtraControls.lua` currently contains just the two controls Blizzard never implemented: the editbox `EDITBOX` (4) and the checkbox + editbox composite `CHECKBOX_AND_EDITBOX` (24); both require a caller-provided XML template.

If you do not need those two controls, load only the library file and skip `ExtraControls.lua` entirely:

```
Libs\LibStub\LibStub.lua
Libs\LibBlzSettings-1.0\LibBlzSettings-1.0.lua
```

Difference between the two ways:

| Loaded file | Available controls | Notes |
| --- | --- | --- |
| `LibBlzSettings-1.0.xml` | All | Library + extras, works out of the box |
| `LibBlzSettings-1.0.lua` | All except `EDITBOX` and `CHECKBOX_AND_EDITBOX` | Smaller; those two constants are defined in `ExtraControls.lua` as well, so they are `nil` here and configs using them are skipped as an unknown `controlType` (recorded in `invalidSettings`) |

`LibStub` is always required. Category structure, `settingType`, `COLOR`, the composite controls and `OpenToCategory` do not depend on `ExtraControls.lua`.

To call LibBlzSettings in lua:

```lua
local LibBlzSettings = LibStub("LibBlzSettings-1.0")
```

# Creating a Category

First, you need to create a table to serialize into a settings layout.

```lua
local category = {
    name = "LibBlzSettingsDemo",
    database = "LibBlzSettingsDB",
    settings = {
        {
            -- This is a setting entry
        },
        -- ...
    },
    subCategorys = {
        -- Optional
        -- ...
    },
}
```

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `string` | √ | Displayed as the category name under `ESC`->`Options`->`AddOns`, and used as the header. Falls back to the addon name for the root category |
| `settings` | array `table` | | This table should be an array, used to store setting entries |
| `subCategorys` | array `table` | | This table should be an array of sub-layouts. Each element has exactly the same structure as `category` |
| `database` | `table` or `string` | | The database table used to store variables, applied to all setting entries and sub-categories. If it is a `table`, variables are stored directly in it; if it is a `string` and the global variable with that name is a `table`, variables are stored in that table |
| `frame` | `Frame` or `string` | | If set, the category uses a canvas layout and shows this frame (frame object or frame name). Such a category is a leaf page: `settings` and sub-categories are not initialized |

> Note: the key is **`subCategorys`** (with a trailing s). The old wiki and samples wrote `subCategory`, which was a typo — with the wrong key the sub-categories simply never appear.

**About database:**

**For example:** you declare the addon's saved variables in the toc:

```
## SavedVariables: ItemInfoOverlayDB
```

Then you can directly use `database = "ItemInfoOverlayDB"`.

One important note: the SavedVariables declared by the addon are loaded only after the `ADDON_LOADED` event. If you need to use this variable, make sure you register the settings at or after that event, or define `## LoadSavedVariablesFirst: 1` in the toc.

If `database` is a string that does not resolve to a `table` (typo, or SavedVariables not loaded yet), the problem is recorded in `invalidSettings` and **none of the settings in that category will be saved**. A per-entry `database` that fails to resolve falls back to the inherited database instead.

# Creating Sub-Categories

Every element of `subCategorys` has exactly the same structure as `category`, and nesting can go to any depth:

```lua
local category = {
    name = "Item Overlay",
    database = "ItemInfoOverlayDB",
    settings = { --[[ ... ]] },
    subCategorys = {
        {
            name = "Advanced",
            settings = { --[[ ... ]] },
            subCategorys = {
                {
                    name = "Debug",
                    settings = { --[[ ... ]] },
                },
            },
        },
    },
}
```

![Sub-category nesting in the sidebar](image/subcategory-tree.png)

In the shot, `Debug` sits one level below `Advanced`, and `Profile` is a sibling of `Advanced`.

Constraints:

1. Every sub-category needs a string `name`, otherwise it is skipped.
2. Only vertical-layout categories (no `frame`) can nest further; canvas categories are leaf pages.
3. The internal registry key is built as `<addOnName>.<name>.<name>...`; `OpenToCategory` relies on this path.
4. Blizzard's settings search only reaches two levels deep. Entries deeper than that cannot be found by search, but the sidebar and jumping still work.

# Creating Setting Entries

Now we can define setting entries in `settings`. `settings` is an array-type `table`:

```lua
local category = {
    -- ...
    settings = {
        {
            controlType = LibBlzSettings.CONTROL_TYPE.CHECKBOX,
            settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
            name = "Name",
            tooltip = "Tooltip",
            key = "someSettingsKey",
            default = true,
        },
        -- ...
    }
    -- ...
}
```

Typically, you configure the following for each setting entry:

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `controlType` | `number` | √ | Determines what type of control is initialized for this entry |
| `settingType` | `number` | ? | Determines how the setting's variable is managed. **Required when the chosen `controlType` stores a variable** |
| `key` | `string` | √ | Key name used to store the setting variable. Not needed by pure UI elements (`BUTTON`, `SECTION_HEADER`, `CUSTOM_FRAME`) |
| `name` | `string` | | The name of the setting entry |
| `tooltip` | `string` | | The tooltip of the setting entry |
| `default` | depends on control | | Default value. Auto-filled by type when omitted, see below |
| `canSearch` | `boolean` | | If `false`, this entry cannot be found by search |
| `isVisible` | `function` | | If defined, the entry is shown only while the function returns `true` (evaluated every time it is displayed) |
| `isModifiable` | `function` | | If defined, the entry can only be modified while the function returns `true` |
| `require` | `function` | | Called once at **registration time**; returning `false` skips the entry silently. Good for "only register when a library is present"; use `isVisible` for dynamic visibility |
| `newFeature` | `boolean` | | If `true`, a "New" marker is shown next to the option |
| `onValueChanged` | `function` | | Called when the value changes, with the new value as the argument |
| `subSettings` | array `table` | | An array of additional setting entries. For a checkbox parent, sub-settings become editable only while the parent is checked |
| `subSettingsModifiable` | `function` | | Custom editability predicate for sub-settings. When omitted, the parent setting's value (checkbox state) is used |

## About default

- When `default` is omitted it is filled by type: `Boolean` → `false`, `Number` → `minValue` (or `1`), `String` → `""`.
- A `default` whose type does not match is converted: `Boolean` counts as on only for an explicit `true`; `Number` goes through `tonumber` and falls back to `minValue`; `String` goes through `tostring`. Conversions are recorded in `invalidSettings`.
- Numeric defaults are clamped into `[minValue, maxValue]` so the slider never starts out of range.

# controlType

Choose a `controlType` to decide how the entry is presented.

| Control | Value | Description | Needs `settingType`/`key` |
| --- | --- | --- | --- |
| `CHECKBOX` | 1 | Checkbox | Yes |
| `SLIDER` | 2 | Slider | Yes |
| `DROPDOWN` | 3 | Dropdown | Yes |
| `EDITBOX` | 4 | Editbox (bring your own XML template) | Yes |
| `COLOR` | 5 | Color swatch (Blizzard template) | Yes |
| `BUTTON` | 9 | Button | No |
| `SECTION_HEADER` | 10 | Section header | No |
| `CHECKBOX_AND_SLIDER` | 22 | Checkbox + slider | Yes (child `slider`) |
| `CHECKBOX_AND_DROPDOWN` | 23 | Checkbox + dropdown | Yes (child `dropdown`) |
| `CHECKBOX_AND_EDITBOX` | 24 | Checkbox + editbox (bring your own XML template) | Yes (child `editbox`) |
| `CHECKBOX_AND_BUTTON` | 29 | Checkbox + button | Yes (child `button`) |
| `CUSTOM_SETTINGS_CONTROL` | 51 | Custom control | Yes (plus `varType`) |
| `CUSTOM_FRAME` | 52 | Custom frame (not a control, e.g. preview/header) | No |
| `LIB_SHARED_MEDIA_DROPDOWN` | 101 | LibSharedMedia dropdown | Yes |

`EDITBOX` (4) and `CHECKBOX_AND_EDITBOX` (24) come from `ExtraControls.lua` and need that file loaded alongside the library; every other control in the table lives in the core `LibBlzSettings-1.0.lua`.

### 1. CHECKBOX

Initializes a checkbox. No extra parameters are needed.

![Checkbox](image/checkbox.png)

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.CHECKBOX,
    settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
    name = "Checkbox",
    tooltip = "A plain checkbox.",
    key = "checkbox",
    default = true,
    onValueChanged = function (value)
        print("checkbox =", value)
    end,
},
```

### 2. SLIDER

Initializes a slider. Extra parameters:

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `maxValue` | `number` | √ | Maximum value of the slider |
| `minValue` | `number` | √ | Minimum value of the slider |
| `step` | `number` | √ | Step size, must be greater than 0 |
| `format` | `function` | | Formatter for the text on the right of the slider. Raw value is shown when omitted |

An entry with `step <= 0` or `minValue > maxValue` is treated as a config error and skipped.

![Slider](image/slider.png)

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.SLIDER,
    settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
    name = "Slider",
    tooltip = "Slider with a custom right-side label.",
    key = "slider",
    default = 50,
    minValue = 0,
    maxValue = 100,
    step = 5,
    format = function (value)
        return value .. "%"
    end,
    onValueChanged = function (value)
        print("slider =", value)
    end,
},
```

### 3. DROPDOWN

Initializes a dropdown. Extra parameters:

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `options` | `table` | √ | The dropdown list; must be a non-empty array |
| `isCheckboxDropdown` | `boolean` | | When `true`, uses a multi-select (checkbox) dropdown and stores the option index as the flag bit |

`options` accepts the following shapes. The display text must be a string:

| Shape | Displayed | Stored value |
| --- | --- | --- |
| `"Text"` | Text | Index in the array |
| `{"Text"}` | Text | Index |
| `{"Text", "Tooltip"}` | Text, with the second value as tooltip | Index |
| `{value, "Text", "Tooltip"}` | Text, with the third value as tooltip | `value` |
| `{name = "Text", value = value, tooltip = "Tooltip"}` | Text, with `tooltip` | `value`, index when omitted |

- Array shapes accept at most 3 elements; longer ones are invalid.
- If the stored value is not a number (e.g. a string enum), the entry automatically switches to a string setting.
- In a checkbox dropdown, a numeric `value` from the three-element shape is used as-is; a non-number falls back to the index. With nothing selected the control shows "None".
- If any single option is malformed, the whole dropdown is skipped and the reason recorded — it is not dropped silently one option at a time.

**Single select (default)**

![Single select dropdown](image/dropdown.png)

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.DROPDOWN,
    settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
    name = "Dropdown (Single Select)",
    key = "dropdown.single",
    default = 1,
    options = {
        "Option 1",
        { "Option 2", "Option 2 tooltip" },
        "Option 3",
    },
},
```

**Multi select (`isCheckboxDropdown = true`)**

![Multi select dropdown](image/dropdown-multi-select.png)

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.DROPDOWN,
    settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
    isCheckboxDropdown = true,
    name = "Dropdown (Multi Select)",
    key = "dropdown.multi",
    default = 1,    -- 1 = only the first option is checked
    options = { "Option 1", "Option 2", "Option 3", "Option 4" },
},
```

### 4. EDITBOX

**This control comes from `ExtraControls.lua`** and needs that file loaded (the default `LibBlzSettings-1.0.xml` already includes it). With only `LibBlzSettings-1.0.lua` the control does not exist and such an entry is skipped.

Initializes an editbox. The library intentionally ships no default template (identical template names would collide when several addons embed the library), so define one in your own XML with the mixin (`LibBlzSettingsEditboxControlMixin`, also defined in `ExtraControls.lua`).

![Editbox](image/editbox.png)

XML template:

```xml
<Frame name="_____EditboxControlTemplate" inherits="SettingsListElementTemplate" mixin="LibBlzSettingsEditboxControlMixin" virtual="true">
    <Size x="280" y="26"/>
    <Scripts>
        <OnLoad method="OnLoad"/>
    </Scripts>
</Frame>
```

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.EDITBOX,
    settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
    name = "Editbox",
    key = "editbox",
    default = "Hello, LibBlzSettings",
    template = "_____EditboxControlTemplate",
},
```

Replace `_____` with your own unique prefix. The entry is skipped when `template` is missing or unknown. The editbox width follows the row width, and the caret no longer jumps to the end while typing.

### 5. COLOR

Initializes a color swatch built on Blizzard's `SettingsColorSwatchControlTemplate`:

- You do **not** need to declare a template or mixin in XML anymore. The old `LibBlzSettingsColorControlMixin` still exists only as an empty mixin so legacy XML keeps loading.
- The saved format is `#rrggbb` (6-digit hex, no alpha). Blizzard's control does not support alpha and the library does no alpha conversion.
- `default` is also `#rrggbb`; unparsable values fall back to white.
- `onValueChanged` receives a `#rrggbb` string.
- Both `ADDON_VARIABLE` and `PROXY` are supported.

![Color](image/color.png)

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.COLOR,
    settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
    name = "Color",
    key = "color",
    default = "#ffd100",
},
```

### 9. BUTTON

Initializes a button. It needs neither `settingType` nor `key`, but does need:

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `execute` | `function` | √ | Function executed when pressed |
| `buttonText` | `string` | | Text shown on the button |

`name` may be omitted; no empty title bar is drawn then, and search tags use `buttonText`.

![Button](image/button.png)

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.BUTTON,
    name = "Button",
    buttonText = "Click Me",
    tooltip = "Buttons need neither settingType nor key.",
    execute = function ()
        print("button clicked")
    end,
},
```

### 10. SECTION_HEADER

Initializes a section header. It needs neither `settingType` nor `key`; `name` (string) is required and `tooltip` is optional.

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.SECTION_HEADER,
    name = "Basic Controls",
},
```

### Composite Controls

A composite control is a checkbox (the main control) plus one child control. Define it like a `CHECKBOX` and put the child in the matching key; the child is exactly like a regular entry except it does not specify `controlType`, and its `name` / `tooltip` fall back to the parent's when omitted.

**Supported composite controls:**

| No. | Name | Main Control | Child Control | Child Key | Description |
| --- | --- | --- | --- | --- | --- |
| 22 | `CHECKBOX_AND_SLIDER` | [CHECKBOX](#1-checkbox) | [SLIDER](#2-slider) | `slider` | Checkbox and slider |
| 23 | `CHECKBOX_AND_DROPDOWN` | [CHECKBOX](#1-checkbox) | [DROPDOWN](#3-dropdown) | `dropdown` | Checkbox and dropdown |
| 24 | `CHECKBOX_AND_EDITBOX` | [CHECKBOX](#1-checkbox) | [EDITBOX](#4-editbox) | `editbox` | Checkbox and editbox (`template` goes on the parent) |
| 29 | `CHECKBOX_AND_BUTTON` | [CHECKBOX](#1-checkbox) | [BUTTON](#9-button) | `button` | Checkbox and button |

`CHECKBOX_AND_EDITBOX` (24) likewise relies on `ExtraControls.lua`; do not use it when only the library file is loaded. The other composite controls are part of the core.

The `CHECKBOX_AND_BUTTON` child also accepts `requireSet` (`boolean`), passed to the template as `clickRequiresSet` so the button follows the checkbox state.

#### CHECKBOX_AND_SLIDER (22)

![Checkbox and slider](image/checkbox_and_slider.png)

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.CHECKBOX_AND_SLIDER,
    settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
    name = "Checkbox and Slider",
    key = "checkboxSlider.checkbox",
    default = true,
    slider = {
        settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
        key = "checkboxSlider.slider",
        default = 10,
        minValue = 1,
        maxValue = 10,
        step = 1,
        format = function (value)
            return value .. "x"
        end,
    },
},
```

#### CHECKBOX_AND_DROPDOWN (23)

![Checkbox and dropdown](image/checkbox_and_dropdown.png)

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.CHECKBOX_AND_DROPDOWN,
    settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
    name = "Checkbox and Dropdown",
    key = "checkboxDropdown.checkbox",
    default = true,
    dropdown = {
        settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
        key = "checkboxDropdown.dropdown",
        default = 1,
        options = {
            "Option 1",
            { "Option 2", "Option 2 tooltip" },
        },
    },
},
```

#### CHECKBOX_AND_EDITBOX (24)

![Checkbox and editbox](image/checkbox_and_editbox.png)

`template` lives on the parent; see [EDITBOX](#4-editbox) above for the template itself.

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.CHECKBOX_AND_EDITBOX,
    settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
    name = "Checkbox and Editbox",
    key = "checkboxEditbox.checkbox",
    default = true,
    template = "_____CheckboxEditboxControlTemplate",
    editbox = {
        settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
        key = "checkboxEditbox.editbox",
        default = "abc",
    },
},
```

#### CHECKBOX_AND_BUTTON (29)

![Checkbox and button](image/checkbox_and_button.png)

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.CHECKBOX_AND_BUTTON,
    settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
    name = "Checkbox and Button",
    key = "checkboxButton.checkbox",
    default = false,
    button = {
        buttonText = "Run",
        requireSet = true,      -- button stays disabled until the checkbox is checked
        execute = function ()
            print("button clicked")
        end,
    },
},
```

### 51. CUSTOM_SETTINGS_CONTROL

Uses your own template as a standard setting entry. The template is expected to consume `name` / `tooltip` / `setting` / `options`.

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `template` | `string` | √ | Template used to create the control |
| `varType` | `string` | √ | `Settings.VarType.Boolean` / `Number` / `String` |

`settingType` and `key` are still required.

### 52. CUSTOM_FRAME

Adds a custom frame to the page. It registers no setting and produces no variable.

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `template` | `string` | √ | Template used to create the frame |

The whole entry table is passed to `Settings.CreatePanelInitializer` as `data`, so custom fields are readable inside the template.

### 101. LIB_SHARED_MEDIA_DROPDOWN

A special dropdown that lets the user pick a media asset registered in LibSharedMedia-3.0. You must ship LibSharedMedia-3.0 to use it:

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mediaType` | `string` | √ | Media type to list from LibSharedMedia-3.0 |

When LibSharedMedia-3.0 is absent the control is skipped silently and the rest of the category still registers. For the font media type a live font preview is shown on the right.

![LibSharedMedia font dropdown](image/dropdown-shared-media.png)

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.LIB_SHARED_MEDIA_DROPDOWN,
    settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
    name = "Shared Media (Font)",
    key = "sharedMedia.font",
    mediaType = "font",
    default = "",
},
```

# settingType

After choosing a control type, define how the variable is stored. `settingType` has two options: `ADDON_VARIABLE` and `PROXY`.

### 1. ADDON_VARIABLE

With `ADDON_VARIABLE`, values are stored in the `database` declared on the category; you can also give an individual entry its own `database`.

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `default` | depends on `controlType` | | Default value |
| `database` | `table` or `string` | | Same rules as the category `database` key; decides which table the variable lives in |

### 2. PROXY

`PROXY` reads and writes values through functions:

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `getValue` | `function` | √ | Returns the current value |
| `setValue` | `function` | √ | Called when the value changes |

```lua
{
    controlType = LibBlzSettings.CONTROL_TYPE.CHECKBOX,
    settingType = LibBlzSettings.SETTING_TYPE.PROXY,
    name = "Proxy Checkbox",
    key = "proxy.checkbox",
    default = false,
    getValue = function ()
        return MyAddonDB.proxyCheckbox == true
    end,
    setValue = function (value)
        MyAddonDB.proxyCheckbox = value
    end,
},
```

# Registering the Layout

After the category table is ready, register the settings page:

```lua
LibBlzSettings:RegisterVerticalSettingsTable("YourAddOnName", category)
```

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `addOnName` | `string` | √ | Addon name, also the key prefix for settings |
| `dataTbl` | `table` | √ | The category table defined above |
| `database` | `table` or `string` | | Extra database argument; the category's own `database` takes precedence |
| `addToOptions` | `boolean` | | Defaults to `true`, which attaches the category under `Options`->`AddOns`; `false` only creates it |

The function returns `category, layout` so you can keep them for later use.

Once registered, the category shows up under `ESC` -> `Options` -> `AddOns` (red box below):

![Category in the options panel](image/category.png)

Note: make sure the database table is initialized before registering, otherwise settings may never be saved.

# Opening a Category

Once registered, you can jump straight to a page by addon name, optionally with a sub-category path:

```lua
-- Root category
LibBlzSettings:OpenToCategory("YourAddOnName")

-- Nested sub-category, levels joined with "."
LibBlzSettings:OpenToCategory("YourAddOnName", "Item Overlay.Advanced")
```

- Returns `true` when the category was located; returns `false` when it does not exist or the player is in combat.
- If the settings panel is already open (for example an "Edit" button inside the panel), the panel switches category directly instead of going through `Settings.OpenToCategory`, which avoids `ADDON_ACTION_BLOCKED`.
- A category name containing `.` becomes ambiguous with the path syntax; the registry matches the joined string, so avoid dots in names.

# Troubleshooting: An Entry Does Not Show Up

Malformed entries are skipped silently by default, which looks like "the row just vanished". Turn on the debug flag to see why:

```lua
LibBlzSettings.debug = true
```

Every skipped entry is then printed to chat in red with the addon name, `key`, `controlType` and the failure reason.

Whether or not debug is on, problems are always recorded in `LibBlzSettings.invalidSettings`; inspect it in game with `/dump LibBlzSettings.invalidSettings`.

Common causes:

1. Misspelled `controlType`, or a constant that does not exist.
2. Missing string `key`, or an invalid `settingType` (e.g. a `CONTROL_TYPE` placed in `settingType`).
3. `PROXY` without `getValue` / `setValue`.
4. `options` not a non-empty array, or one option using an invalid shape.
5. Slider with `step <= 0` or `minValue > maxValue`.
6. A category / sub-category without a string `name`.
7. A `database` string that does not resolve to a table (typo, or SavedVariables not loaded).
8. A missing `template` for a custom control or editbox.

# Extending

- `LibBlzSettings.ModifiedClickOptions(mustChooseKey, altTooltip, ctrlTooltip, shiftTooltip, noneTooltip)`: builds a modifier-key dropdown option list (`ALT` / `CTRL` / `SHIFT`, plus `NONE` when `mustChooseKey` is `false`), handy for key-binding style settings.
- `LibBlzSettings.RegisterControl(name, buildFunction, requireArguments, settingMeta)`: registers a new control type. The editbox control in `ExtraControls.lua` is a working example.
- `ExtraControls.lua` is an optional extra: it only uses the API above to add `EDITBOX` and `CHECKBOX_AND_EDITBOX` to the core. Skip loading it when you do not need them; nothing else in the library is affected.

## ModifiedClickOptions example

`ModifiedClickOptions` returns the `options` array a dropdown wants (each item is `{value =, name =, tooltip =}`, with `name` taken from `ALT_KEY` / `CTRL_KEY` / `SHIFT_KEY` / `NONE_KEY`), so there is no `options = { ... }` sub-table to write by hand: assign the call result to `options` right inside the setting entry. The stored values are the strings `"ALT"` / `"CTRL"` / `"SHIFT"` / `"NONE"`, so the dropdown automatically switches to string storage.

![Modified click dropdown](image/dropdown-modified-click.png)

```lua
settings = {
    {
        controlType = LibBlzSettings.CONTROL_TYPE.DROPDOWN,
        settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
        name = "Modified Click",
        tooltip = "Modifier key used when opening or using items.",
        key = "keybinding.modifiedClick",
        default = "NONE",       -- stored value is "ALT" / "CTRL" / "SHIFT" / "NONE"
        options = LibBlzSettings.ModifiedClickOptions(
            false,              -- false = no modifier required, so a "NONE" option is added
            "Alt + Click",
            "Ctrl + Click",
            "Shift + Click",
            "None"
        ),
        onValueChanged = function (value)
            print("modified click =", value)
        end,
    },
},
```

# Recent Changes

Main changes since the previous version of this page (January 2026):

1. Categories now nest to any depth; sub-categories can use a `frame` for canvas layout; `OpenToCategory` was added.
2. The `COLOR` control moved into the library core and now uses Blizzard's `SettingsColorSwatchControlTemplate` — no XML template or mixin needed, values saved as `#rrggbb`.
3. `EDITBOX` and `CHECKBOX_AND_EDITBOX` are now documented (template and mixin provided by the caller).
4. `LibBlzSettings.debug` and `LibBlzSettings.invalidSettings` were added; config errors are no longer completely silent.
5. Dropdown `options` accept `{value, "Text", "Tooltip"}` and the named `{name =, value =, tooltip =}` form; non-numeric values switch the entry to a string setting; invalid shapes are skipped with a reason.
6. `isVisible` now uses the official `AddShownPredicate` instead of overwriting existing display predicates.
7. Defaults are auto-filled, type-mismatched defaults are converted, numeric defaults are clamped into `minValue`/`maxValue`, and sliders validate `step`/`min`/`max`.
8. Fixed the caret jumping to the end in editboxes, hardcoded editbox width, silent validation failures, `OpenToCategory` losing category references after a library upgrade, and color swatches staying clickable while disabled.
