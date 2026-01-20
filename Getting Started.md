# Getting Started
Before you begin, you need to add `LibStub` and `LibBlzSettings-1.0` to your addon folder
and add the following to your toc file:
```
Libs\LibStub\LibStub.lua
Libs\LibBlzSettings-1.0\LibBlzSettings-1.0.xml
```
To call LibBlzSettings in Lua:
```lua
local LibBlzSettings = LibStub("LibBlzSettings-1.0")
```
# Create a Category
First, you need to create a table for serializing the settings layout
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
| Key Name | Type | Required | Description |
|-|-|-|-|
| `name` | `string` | √ | Will be displayed as the category name in `ESC`->`Options`->`AddOns` and also as the header |
| `settings` | `table` | √ | This table should be an array used to store setting entries |
| `subCategory` | Array-type `table` | | This table should be an array used to store sub-layouts, and the data structure of array elements is exactly the same as that of category |
| `database` | `table` or `string` | | The database table used to store variables, which will be applied to all setting items and sub-categories<br>If it is of `table` type, variables will be directly stored in this table<br>If it is of `string` type and the global variable corresponding to this name is a `table` type, variables will be stored in that table |

**About database:**
**Example:** You declared the variables stored by the addon in the toc file
```
## SavedVariables: ItemInfoOverlayDB
```
Then you can directly use `database = "ItemInfoOverlayDB"`
Note that the SavedVariables declared by the addon are only loaded after the `ADDON_LOADED` event. If you need to use this variable, please ensure that you register the setting items only after this event, or define in the toc file: `## LoadSavedVariablesFirst: 1`
# Create Setting Items
Now, you can define setting items in settings.
`settings` is an array-type `table`, and you can define setting entries in it like this:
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
            -- ... More setting entries
        },
        -- ...
    }
    -- ...
}
```
Typically, you need to configure the following for each setting entry
| Key Name | Type | Required | Description |
|-|-|-|-|
| `controlType` | `number` | √ | Determines which type of control this setting entry will initialize |
| `settingType` | `number` | ? | Determines how to control the variables of the setting item.<br>**Required if the selected `controlType` needs to store variables** |
| `key` | `string` | √ | The key name for storing setting variables |
| `name` | `string` | | The name of the setting entry |
| `tooltip` | `string` | | The mouse tooltip information for the setting entry |
| `onValueChanged` | `function` | | This function will be called when the setting item is changed |
| `canSearch` | `boolean` | | When this item is `true` or left empty (`nil`), the entry can be searched using the search function in the settings interface |
  
## controlType
You need to select `controlType` for the setting item to determine how your setting item will be displayed  
### 1. CHECKBOX
Will initialize a checkbox. No additional parameters are needed for this type  
### 2. SLIDER
Will initialize a slider. You need to add some additional parameters to make it work:
| Key Name | Type | Required | Description |
|-|-|-|-|
| `maxValue` | `number` | √ | The maximum value of the slider's numeric value |
| `minValue` | `number` | √ | The minimum value of the slider's numeric value |
| `step` | `number` | √ | Step, the minimum value between two options of the slider |
| `format` | `function` | | The formatting function for the content displayed on the right side of the slider. If not specified, the original value will be displayed |
### 3. DROPDOWN
Will initialize a dropdown menu. You need to add some additional parameters to make it work:
| Key Name | Type | Required | Description |
|-|-|-|-|
| `options` | `table` | √ | The dropdown menu list |

`options` needs to specify an array table, and the content of the array can be `string` or `table`  
If the content of the array is `string`, the content of the dropdown menu will display the value of the string, and the sequence number of the selected entry in the array will be saved  
If the content of the array is `table`: it needs to meet one of the following formats:  
`{"name"}`: Same as `string` type  
`{"name", "tooltip"}`: The content of the dropdown menu is the first parameter `name`, and includes the mouse tooltip information of the second parameter `tooltip`. The sequence number of the selected entry in the array will be saved  
`{"context", "name", "tooltip"}`: The content of the dropdown menu is the second parameter `name`, and includes the mouse tooltip information of the third parameter `tooltip`. The content of the first parameter `context` will be saved  
## 9. BUTTON
Will initialize a button. This type does not require `settingType`, but you need to add some additional parameters to make it work:
| Key Name | Type | Required | Description |
|-|-|-|-|
| `execute` | `function` | √ | The function to be executed when the button is pressed |
| `buttonText` | `string` | | The text displayed on the button |
### 10. SECTION_HEADER
Will initialize a section header. This type does not require `settingType` and only needs `name` to be displayed
### Composite Controls
If you want to initialize a control with multiple controls at the same time, please refer to the following:  
This is a composite control of a checkbox + dropdown menu, where the checkbox is the main control and the dropdown menu is the attached control
```lua
{
    -- Automatic Repair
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
You need to define the setting entry like defining `CHECKBOX` and define the sub-setting item `dropdown`  
Except for not needing to specify `controlType`, the sub-setting item is exactly the same as a regular setting item
**Supported Composite Controls List:**
| Serial Number | Name | Main Control | Sub Control | Sub Control Key Name | Description |
|-|-|-|-|-|-|
| 22 | `CHECKBOX_AND_SLIDER` | [CHECKBOX](#1-checkbox) | [SLIDER](#2-slider) | `slider` | Checkbox and Slider |
| 23 | `CHECKBOX_AND_DROPDOWN` | [CHECKBOX](#1-checkbox) | [DROPDOWN](#3-dropdown) | `dropdown` | Checkbox and Dropdown Menu |
| 29 | `CHECKBOX_AND_BUTTON` | [CHECKBOX](#1-checkbox) | [BUTTON](#9-button) | `button` | Checkbox and Button |
### 52. CUSTOM_FRAME
You can add a custom frame to the settings page as needed  
You need to define the frame template in xml and add parameters to make it work:  
| Key Name | Type | Required | Description |
|-|-|-|-|
| `template` | `string` | √ | The template for creating the frame |
### 101. LIB_SHARED_MEDIA_DROPDOWN
LibBlzSettings provides a special dropdown menu to select media materials registered in the LibSharedMedia-3.0 library  
To use this control, you must load the LibSharedMedia-3.0 library  
| Key Name | Type | Required | Description |
|-|-|-|-|
| `mediaType` | `string` | √ | The selectable media category in the LibSharedMedia-3.0 library |
## settingType
After defining the control type, you also need to define the way to store variables:  
`settingType` is responsible for determining how your variables are stored
LibBlzSettings provides two methods: `ADDON_VARIABLE` and `PROXY`
### 1. ADDON_VARIABLE
For `ADDON_VARIABLE`, the configuration you make will be stored in the `database` specified in your `category`. Of course, you can also define a separate `database` for each setting item
| Key Name | Type | Required | Description |
|-|-|-|-|
| `default` | Depends on `controlType` | | The default setting value |
| `database` | `table` or `string` | | Follows the same rules as the `database` key defined in the category. This value will determine which table this variable is stored in |
### 2. PROXY
The `PROXY` type will call functions to determine the value. You need to add two functions to make it work:
| Key Name | Type | Required | Description |
|-|-|-|-|
| `getValue` | `function` | √ | The function that returns the value of this setting |
| `setValue` | `function` | √ | The function to be called when this setting item is changed |
# Register the Layout
After completing your category table, it's time to register your settings interface
```
LibBlzSettings:RegisterVerticalSettingsTable("YourAddOnName", category)
```
Note: Before registering the settings interface, please ensure that the database table used for storing data has been initialized; otherwise, the setting items may not be saved!