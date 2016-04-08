**Code**

_**Deployment Controller**_
A large section of code in Draw Deployment sub procedure is commented out. 

**_Game Resources_**
The sub-procedure [NewTransparentColorImage] is not used and also being called twice or duplicate hence not sure witch one to use.

**_MenuController_**
 'SwinGame.FillRectangle(Color.White, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT) is commented out in DrawButtons sub procedure. 

'SwinGame.DrawText("Main Menu", Color.White, GameFont("ArialLarge"), 50, 50) not only it has been duplicate in similar codeblock but also been repeated in Drawsetting sub procedure.

**_Utility Functions_**
'If small Then fillColor = _SMALL_SHIP Else fillColor = _LARGE_SHIP & 'SwinGame.FillRectangle(Color.Blue, left, top, width, height) is commented out in DrawCustomField sub procedure.


