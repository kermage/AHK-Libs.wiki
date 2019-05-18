> To show defined GUI control help tooltips on hover.

## Example
### _(test.ahk)_
```autohotkey
#Include HelpToolTips.ahk

EditControl_TT := "Edit help message here"
DDLControl_TT  := "Another for dropdown list"
HelpToolTips()

Gui, Add, Text,, Please enter your name:
Gui, Add, Edit, vEditControl
Gui, Add, DropDownList, vDDLControl, NONE|LOW|FAST|NORM|MAX|ULTRA||
Gui, Show

return
```
