# Getting Started

Before you begin, you need to add `LibStub` and `LibBlzSettings-1.0` to your addon folder
and add the following to your toc file:
```
Libs\LibStub\LibStub.lua
Libs\LibBlzSettings-1.0\LibBlzSettings-1.0.xml
```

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
        {
            -- This is the second setting entry
        },
        -- ...
    },
    subCategory = {
        -- Optional
        -- ...
    }
}
```
| Key | Type | Required | Description |
|-|-|-|-|
|`name`|`string`|√|Will be displayed as the category name under `ESC`->`Options`->`AddOns`, and will also be shown as the header|
|`settings`|`table`|√|This table should be an array, used to store setting entries|
|`subCategory`|array `table`||This table should be an array, used to store sub-layouts. The data structure of the array elements is exactly the same as `category`|
|`database`|`table` or `string`||The database table used to store variables, applied to all setting entries and sub-categories.<br>If it is a `table` type, variables will be stored directly in this table.<br>If it is a `string` type and the global variable corresponding to this name is a `table` type, variables will be stored in that table.|

**About database:**
**For example:** You declare the addon's saved variables in the toc:
```
## SavedVariables: ItemInfoOverlayDB
```
Then you can directly use `database = "ItemInfoOverlayDB"`.
One important note is that the SavedVariables declared by the addon are loaded only after the `ADDON_LOADED` event. If you need to use this variable, ensure you register the settings after this event (or later), or define in the toc: `## LoadSavedVariablesFirst: 1`

# Creating Setting Entries

Now, we can define setting entries within `settings`.

`settings` is an array-type `table` where you can define setting entries like this:
```lua
local category = {
    -- ...
    settings = {
        {
            controlType = LibBlzSettings.CONTROL_TYPE.CHECKBOX_AND_DROPDOWN,
            settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
            name = "Name",
            tooltip = "Tooltip",
            key = "automatic.autoRepair.enable",
            default = true,
        },
        {
            -- ... more setting entries
        },
        -- ...
    }
    -- ...
}


```
Typically, you need to configure the following for each setting entry:
| Key | Type | Required | Description |
|-|-|-|-|
|`controlType`|`number`|√|Determines what type of control will be initialized for this setting entry|
|`settingType`|`number`|?|Determines how to manage the variable for this setting.<br>**If the chosen `controlType` requires storing a variable, this field is mandatory**|
|`key`|`string`|√|The key name for storing the setting variable|
|`name`|`string`||The name of the setting entry|
|`tooltip`|`string`||The tooltip information for the setting entry|
|`canSearch`|`boolean`||If `false`, this item cannot be found via the search function|
|`isVisible`|`function`||If this function is defined, this item will only appear in the settings when the function returns `true`|
|`isModifiable`|`function`||If this function is defined, this setting entry can only be modified when the function returns `true`|
|`newFeature`|`boolean`||If `true`, a "New" marker will be displayed next to the option to indicate it's a newly added feature|
|`onValueChanged`|`function`||This function is called when the setting value changes|
|`subSettings`|array `table`||This table should be an array, used to store additional setting items.<br>If the main setting is a checkbox, the sub-settings will only be editable when this setting is selected|

## controlType
You need to choose a `controlType` for the setting entry to determine how your setting should be presented.

### 1. CHECKBOX
Will initialize a checkbox. For this type, you do not need to add extra parameters.

### 2. SLIDER
Will initialize a slider. You need to add some extra parameters to make it work:
| Key | Type | Required | Description |
|-|-|-|-|
|`maxValue`|`number`|√|The maximum value of the slider|
|`minValue`|`number`|√|The minimum value of the slider|
|`step`|`number`|√|Step size, the minimum value between two options on the slider|
|`format`|`function`||The formatting function for the text displayed on the right side of the slider. If not specified, the raw value will be displayed|

### 3. DROPDOWN
Will initialize a dropdown menu. You need to add some extra parameters to make it work:
| Key | Type | Required | Description |
|-|-|-|-|
|`options`|`table`|√|The dropdown menu list|

`options` needs to specify an array table. The array content can be `string` or `table`.
If the array content is `string`, the dropdown menu will display the string value, and it will save the index of the selected item in the array.
If the array content is `table`: it must satisfy one of the following formats:
`{"name"}`: Same as `string` type.
`{"name", "tooltip"}`: The dropdown menu content is the first parameter `name`, and includes a tooltip from the second parameter `tooltip`. It will save the index of the selected item in the array.
`{"context", "name", "tooltip"}`: The dropdown menu content is the second parameter `name`, and includes a tooltip from the third parameter `tooltip`. It will save the content of the first parameter `context`.

### 9. BUTTON
Will initialize a button. This type does not require `settingType`, but you need to add some extra parameters to make it work:
| Key | Type | Required | Description |
|-|-|-|-|
|`execute`|`function`|√|The function to execute when the button is pressed|
|`buttonText`|`string`||The text displayed on the button|

### 10. SECTION_HEADER
Will initialize a section header. This type does not require `settingType`; only a `name` is needed to display it.

### Composite Controls
If you want to initialize a control that contains multiple controls, please refer to:

This is a composite control of a checkbox + dropdown menu. The checkbox is the main control, and the dropdown is the additional control.
```lua
{
    -- Auto Repair
    controlType = LibBlzSettings.CONTROL_TYPE.CHECKBOX_AND_DROPDOWN,
    settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
    name = L["automatic.autoRepair.title"],
    tooltip = L["automatic.autoRepair.tooltip"],
    key = "automatic.autoRepair.enable",
    default = true,
    dropdown = {
        settingType = LibBlzSettings.SETTING_TYPE.ADDON_VARIABLE,
        key = "automatic.autoRepair.funds",
        default = 2,
        options = {
            { L["automatic.autoRepair.funds.personal.title"], L["automatic.autoRepair.funds.personal.tooltip"] },
            { L["automatic.autoRepair.funds.guild.title"], L["automatic.autoRepair.funds.guild.tooltip"] },
        }
    }
},
```
You need to define the setting entry as you would for a `CHECKBOX`, and define a child setting `dropdown`.
The child setting is exactly the same as a regular setting entry, except it does not need to specify `controlType`.

**List of Supported Composite Controls:**
| No. | Name | Main Control | Child Control | Child Control Key | Description |
|-|-|-|-|-|-|
|22|`CHECKBOX_AND_SLIDER`|[CHECKBOX](#1-checkbox)|[SLIDER](#2-slider)|`slider`|Checkbox and Slider|
|23|`CHECKBOX_AND_DROPDOWN`|[CHECKBOX](#1-checkbox)|[DROPDOWN](#3-dropdown)|`dropdown`|Checkbox and Dropdown Menu|
|29|`CHECKBOX_AND_BUTTON`|[CHECKBOX](#1-checkbox)|[BUTTON](#9-button)|`button`|Checkbox and Button|

### 52. CUSTOM_FRAME

You can add a custom frame in the settings page according to your needs.
You need to define the frame template in xml and add parameters to make it work:
| Key | Type | Required | Description |
|-|-|-|-|
|`template`|`string`|√|The template for creating the frame|

### 101. LIB_SHARED_MEDIA_DROPDOWN
LibBlzSettings provides a special dropdown menu to select media assets registered in the LibSharedMedia-3.0 library.
To use this control, you must load the LibSharedMedia-3.0 library.
| Key | Type | Required | Description |
|-|-|-|-|
|`mediaType`|`string`|√|The media category available for selection in the LibSharedMedia-3.0 library|

## settingType
After defining the control type, you also need to define how the variable is stored:
`settingType` determines how your variable should be stored.
LibBlzSettings provides two methods: `ADDON_VARIABLE` and `PROXY`

### 1. ADDON_VARIABLE
For `ADDON_VARIABLE`, the configuration you make will be stored in the `database` you specified in the `category`. Of course, you can also define a separate `database` for each setting entry.
| Key | Type | Required | Description |
|-|-|-|-|
|`default`|Depends on `controlType`||The default value for the setting|
|`database`|`table` or `string`||Same rules as the `database` key defined in the category. This value determines which table the variable is stored in|

### 2. PROXY
The `PROXY` type will call functions to determine the value. You need to add two functions to make it work:
| Key | Type | Required | Description |
|-|-|-|-|
|`getValue`|`function`|√|Function that returns the current value of this setting|
|`setValue`|`function`|√|Function to be called when this setting is changed|

# Registering the Layout

After completing your category table, it's time to register your settings interface.

```lua
LibBlzSettings:RegisterVerticalSettingsTable("YourAddOnName", category)
```

Note: Before registering the settings interface, ensure that the database table used for storing data has been initialized. Otherwise, setting entries may not be saved!