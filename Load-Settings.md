> To load configuration settings file

## Example
### _(test.ahk)_
```autohotkey
#Include LoadSettings.ahk

AL := LoadSettings()

For key, value in AL
    MsgBox %key% = %value%

ExitApp
```

### _(Settings.ini)_
```
[Excel]
Title = CAFE
Extension = xlsx
Index = 11

[Word]
Template = CAFE.docx

[Log]
Index = 2
```

## Output _(MsgBox)_
```
Excel_Extension = xlsx
Excel_Index = 11
Excel_Title = CAFE
Log_Index = 2
Word_Template = CAFE.docx
```