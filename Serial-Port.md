> Serial ( COM ) Port Console

## Example _(test.ahk)_
```autohotkey
#Include SerialPort.ahk

SP := new SerialPort( "COM3", 9600, "N", 8, 1 )
SP.Send( "TEST" )
SetTimer, SP_Poll, -1
; SP.Close()

return

SP_Poll:
    SerialData := SP.Receive( 10 ) ; Get 10 characters
    if SerialData {
        MsgBox % SerialData
    }
    SetTimer, SP_Poll, -1
return

```
