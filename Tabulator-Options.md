## Tabulator Options
### General Table Configuration
|Option | Data Type | Default Value | Description|
|---| ---| ---| ---|
|height| string/int| false| Sets the height of the containing element, can be set to any valid |height css value. If set to false (the default), the height of the table will resize to fit the table data.|
|height|string/int|false|Sets the height of the containing element, can be set to any valid height css value. If set to false (the default), the height of the table will resize to fit the table data.|
|minHeight|string/int|false|Sets the minimum height for the table, can be set to any valid height css value.|
|maxHeight|string/int|false|Sets the maximum height for the table, can be set to any valid height css value.|
|renderVertical|string|"virtual"|Set the tables vertical renderer|
|renderVerticalBuffer|integer|false|Manually set the size of the vertical renderer buffer|
|renderHorizontal|string|"basic"|Set the tables horizontal renderer|
|placeholder|string/DOM Node|""|placeholder element to display on empty table|
|footerElement|string/DOM Node|(see documentation)|Footer element for the table|
|history|boolean/function|false|Enable user interaction history functionality|
|keybindings|boolean/function|false|Keybinding configuration object|
|locale|string/boolean|false|set the current localization language|
|langs|object|(see documentation)|hold localization templates|
|downloadConfig|object|object|choose which parts of the table are included in downloaded files|
|downloadRowRange|string|"active"|set the range of rows to be included in the downloaded table output|
|htmlOutputConfig|object|object|choose which parts of the table are included in getHtml function output|
|reactiveData|boolean|false|enable data reactivity|
|tabEndNewRow|boolean/object/function|false|add new row when user tabs of the end of the table|
|validationMode|string|"blocking"|set validation mode of the table|
|textDirection|string|"auto"|set text direction for the table|
|debugInvalidOptions|boolean|true|show console warnings if invalid options are used|
|popupContainer|boolean, string, element|false|containing element for popups|
