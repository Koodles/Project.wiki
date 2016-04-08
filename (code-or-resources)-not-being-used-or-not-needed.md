**Code**
***


**_Game Resources_**
The sub-procedure [NewTransparentColorImage] is not used and also being called twice or duplicate hence not sure witch one to use.

_**Deployment Controller**_
A large portion of code in Draw Deployment sub procedure is commented out. 

**_MenuController_**
 'SwinGame.FillRectangle(Color.White, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT) is commented out in DrawButtons sub procedure. 

'SwinGame.DrawText("Main Menu", Color.White, GameFont("ArialLarge"), 50, 50) not only it has been duplicate in similar codeblock but also been repeated in Drawsetting sub procedure.

**_AIOption_**
The enumeration of EASY and MEDIUM is never reference in the sub procedure [PerformSetUpMenuAction] to set the AI difficulties hence players is expected have a fixed difficulties of HARD  hence this block of code need to be analyzed. 

**_ShipName_**
Only TUG and AIRCRAFTERCARRIER are reference in the code base, TUG being reference in the DeploymentController and AIRCRAFTCARRIER is reference in SHIP. at this stage not sure where the other enum in this class should be used hence further analysed is need to determine it purpose.

**_Utility Functions_**
'If small Then fillColor = _SMALL_SHIP Else fillColor = _LARGE_SHIP & 'SwinGame.FillRectangle(Color.Blue, left, top, width, height) is commented out in DrawCustomField sub procedure.

**Resources**

***

SwinGameStart.ogg is not used in gameResources hence it can be removed.
fdFile.png is not used in gameResource
fdFolder.png is not used in gameResources
