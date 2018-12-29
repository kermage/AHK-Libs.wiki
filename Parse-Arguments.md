> To parse command-line arguments

## Example _(test.ahk)_
```autohotkey
#Include ParseArguments.ahk

For key, value in argv
    MsgBox %key% = %value%

ExitApp
```

`Autohotkey.exe test.ahk -a Includes\* -out files.o`

## Output _(MsgBox)_
```
a = Includes\*
out = files.o
```