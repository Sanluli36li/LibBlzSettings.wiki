# 开始

在开始之前，你需要将`LibStub`和`LibBlzSettings-1.0`添加到你的插件文件夹中
并在toc文件中添加:
```
Libs\LibStub\LibStub.lua
Libs\LibBlzSettings-1.0\LibBlzSettings-1.0.xml
```

在lua中调用LibBlzSettings:
```lua
local LibBlzSettings = LibStub("LibBlzSettings-1.0")
```

# 创建分类

首先，你需要创建一个表，用于序列化为设置布局

```lua
local category = {
    name = "LibBlzSettingsDemo",
    database = "LibBlzSettingsDB",
    settings = {
        {
            -- 这是一个设置条目
        },
        {
            -- 这是第二个设置条目
        },
        -- ...
    },
    subCategory = {
        -- 可选
        -- ...
    }
}
```
|键名|类型|必须|描述|
|-|-|-|-|
|`name`|`string`|√|将作为显示在`ESC`->`选项`->`插件`里的分类名称，同时也将作为表头显示|
|`settings`|`table`|√|此表应该是一个数组，用以储存设置条目|
|`subCategory`|数组型`table`||此表应该是一个数组，用于储存子布局，数组元素的数据结构与category完全一样|
|`database`|`table`或`string`||用以储存变量的数据库表，将应用到所有设置项和子分类中<br>如果是`table`类型，变量将直接储存在这个表中<br>如果是`string`类型，且此名称对应的全局变量是一个`table`类型，变量将储存在这个表中|

**关于database:**
**例如:** 你在toc中声明了插件储存的变量
```
## SavedVariables: ItemInfoOverlayDB
```
那么你可以直接使用 `database = "ItemInfoOverlayDB"`  
需要注意的一点是，插件声明的SavedVariables需要在`ADDON_LOADED`事件后才被载入，如果你需要使用此变量，请确保在这个事件或之后才注册设置项目，或在toc中定义:`## LoadSavedVariablesFirst: 1`

# 创建设置项

现在, 我们可以在settings中定义设置项了。

`settings`是一个数组型的`table`，你可以在其中定义设置条目，像这样：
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
            -- ... 更多设置条目
        },
        -- ...
    }
    -- ...
}


```
通常情况下，你需要为每一个设置条目配置下面这些内容
|键名|类型|必须|描述|
|-|-|-|-|
|`controlType`|`number`|√|决定此设置条目将初始化什么类型的控件|
|`settingType`|`number`|?|决定如何控制设置项目的变量。<br>**如果选择的`controlType`需要储存变量，则此项为必须**|
|`key`|`string`|√|储存设置变量的键名|
|`name`|`string`||设置条目的名称|
|`tooltip`|`string`||设置条目的鼠标提示信息|
|`onValueChanged`|`function`||当设置项被改变时，调用此函数|
|`canSearch`|`boolean`||当此项为`true`或留空(`nil`)时，可以使用设置界面的搜索功能搜索到该条目|
  
## controlType
你需要为设置项选择`controlType`来决定你的设置项该如何展现  

### 1. CHECKBOX
将初始化一个选择框，此类型你无需添加额外的参数  

### 2. SLIDER
将初始化一个滑动条，你需要添加一些额外的参数来使其工作：
|键名|类型|必须|描述|
|-|-|-|-|
|`maxValue`|`number`|√|滑动条数值的最大值|
|`minValue`|`number`|√|滑动条数值的最小值|
|`step`|`number`|√|步进，滑动条两个选项之间的最小值|
|`format`|`function`||滑动条右侧显示的格式化内容函数，若不指定，将显示原始数值|

### 3. DROPDOWN
将初始化一个下拉菜单，你需要添加一些额外的参数来使其工作：
|键名|类型|必须|描述|
|-|-|-|-|
|`options`|`table`|√|下拉菜单列表|

`options`需要指定一个数组表，数组的内容可以是`string`或`table`  
如果数组的内容为`string`，下拉菜单的内容将显示字符串的值，将保存选中条目在数组中的序号  
如果数组的内容为`table`：需要满足以下格式之一:  
`{"name"}`: 同`string`类型  
`{"name", "tooltip"}`: 下拉菜单的内容为第一个参数`name`，并包含第二个参数`tooltip`的鼠标提示信息，将保存选中条目在数组中的序号  
`{"context", "name", "tooltip"}`: 下拉菜单的内容为第二个参数`name`，并包含第三个参数`tooltip`的鼠标提示信息，将保存第一个参数`context`的内容  

## 9. BUTTON
将初始化一个按钮，此类型无需`settingType`，但你需要添加一些额外参数使其工作：
|键名|类型|必须|描述|
|-|-|-|-|
|`execute`|`function`|√|按下按钮时执行的函数|
|`buttonText`|`string`||按钮上显示的文本|

### 10. SECTION_HEADER
将初始化小节标题，此类型无需`settingType`，只需要有`name`即可显示

### 复合控件
如果你想初始化一个同时拥有多个控件的控件，请参考：  

这是一个选择框+下拉菜单的复合控件，选择框为主控件，下拉菜单为附加控件
```lua
{
    -- 自动修理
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
你需要像定义`CHECKBOX`一样定义设置条目，并定义子设置项`dropdown`  
子设置项的除了不需要指定`controlType`之外，其他部分与常规的设置项完全一样

**支持的复合控件列表:**
|序号|名称|主控件|子控件|子控件键名|描述|
|-|-|-|-|-|-|
|22|`CHECKBOX_AND_SLIDER`|[CHECKBOX](#1-checkbox)|[SLIDER](#2-slider)|`slider`|选择框和滑动条|
|23|`CHECKBOX_AND_DROPDOWN`|[CHECKBOX](#1-checkbox)|[DROPDOWN](#3-dropdown)|`dropdown`|选择框和下拉菜单|
|29|`CHECKBOX_AND_BUTTON`|[CHECKBOX](#1-checkbox)|[BUTTON](#9-button)|`button`|选择框和按钮|

### 52. CUSTOM_FRAME

你可以在设置页中根据你的需要添加自定义框体  
你需要在xml中定义框体模板，并添加参数使其工作：  
|键名|类型|必须|描述|
|-|-|-|-|
|`template`|`string`|√|创建框体的模板|

### 101. LIB_SHARED_MEDIA_DROPDOWN
LibBlzSettings提供了一种特殊的下拉菜单，以选择LibSharedMedia-3.0库中注册的媒体素材  
要使用此控件, 你必须载入LibSharedMedia-3.0库  
|键名|类型|必须|描述|
|-|-|-|-|
|`mediaType`|`string`|√|LibSharedMedia-3.0库中可选择的媒体分类|

## settingType
在定义了控件类型之，你还需要定义储存变量的方式：  
`settingType`负责决定你的变量该如何储存
LibBlzSettings提供了两种方式: `ADDON_VARIABLE`和`PROXY`

### 1. ADDON_VARIABLE
对于`ADDON_VARIABLE`，你做出的配置将储存在你在`category`中指定的`database`中，当然你也可以为每个设置项定义单独的`database`
|键名|类型|必须|描述|
|-|-|-|-|
|`default`|取决于`controlType`||默认情况下的设置值|
|`database`|`table`或`string`||与你在category中定义的`database`键规则相同，这个值将决定此变量储存在哪个表中|

### 2. PROXY
`PROXY`类型将调用函数来确定值，你需要添加两个函数来使其工作：
|键名|类型|必须|描述|
|-|-|-|-|
|`getValue`|`function`|√|返回此设置值的函数|
|`setValue`|`function`|√|当此设置项被改变时需调用的函数|


# 注册布局

在完成了你的category表后，该注册你的设置界面了

```
LibBlzSettings:RegisterVerticalSettingsTable("YourAddOnName", category)
```

注意: 注册设置界面前，请确保储存数据用的数据库表已经初始化，否则设置项目可能不会被保存！