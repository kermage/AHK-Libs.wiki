> To show defined GUI control help tooltips on hover.

## Example
### _(test.ahk)_
```autohotkey
#Include HelpToolTips.ahk

Messages := []
Messages["EditControl"] := "Edit help message here"
Messages["DDLControl"]  := "Another for dropdown list"
HelpToolTips( Messages )

Gui, Add, Text,, Please enter your name:
Gui, Add, Edit, vEditControl
Gui, Add, DropDownList, vDDLControl, NONE|LOW|FAST|NORM|MAX|ULTRA||
Gui, Show

return
```
