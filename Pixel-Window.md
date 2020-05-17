> Basic Pixel Window Class

## Example _(test.ahk)_
```autohotkey
#Include PixelWindow.ahk

WinGet, eID, ID, % "[Example Process]"

PixWin := new PixelWindow( eID )

MsgBox % PixWin.GetColor( 512, 384 )
MsgBox % PixWin.Search( 400, 300, 442, 342, 0xB5CFE7 )
MsgBox % PixWin.ToRGB( 0x81C5EF )

return
```
