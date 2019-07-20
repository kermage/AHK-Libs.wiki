> To load configuration settings file

## Example
### _(test.ahk)_
```autohotkey
#Include LoadSettings.ahk

AL := LoadSettings()

For keys, values in AL
{
    MsgBox key: %keys%
    For key, value in values
        MsgBox %key% = %value%
}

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
key: Excel
Extension = xlsx
Index = 11
Title = CAFE

key: Log
Index = 2

key: Word
Template = CAFE.docx
```