![](https://images-2.discordapp.net/.eJwFwdENwiAQANBdGADuAO-wO5iYOAAhlEBNWxo4v4y7-95XfcauFtVErrkYs24z97HqKX2kWnTtve4lXdvUuR8miaTcjnLKNGiZ2DF7RAiAdwsGiQkdh3AjB548WPPKo5Rzti4RPDBSRHCEGJ8P_b6q-v0B6lcn9Q.NhQ2KSg38mUmd7UyRQtb_r5O9i4.jpg?width=400&height=175)

run – Shell Script – Runs Battleship so that it can be played.

build – Shell Script – Compiles the code in the created so that the executable file functions.

clean – Shell Script – Deletes the compiled code from the heap, it’ll need to be builded again in order to run the script.
 
contributors – Text Document – Lists all of the helping hands with the software to act as an inline credits.

out – Text Document – Shows the output from the compiler, this will list compiler errors and credit the legal bodies of the software involved in compiling.

bin – Folder - contains debug folder

lib – Folder – The lib folder is filled with several dll files that are required for the game to run on different operating systems.

Resources – Folder – A folder containing several folders that act as a reference point to draw assets from so the game can have objects that function.

##In both the C# and VB Resource folders are the following folders:
	
* animations – Folder – Contains the animation for the start-up animation and the animation for splashing/exploding     in game.
* bundles – Folder – resources required to load the splash screen correctly.

* fonts – Folder – contains all of the fonts that are used throughout the game.
 
* images – Folder – contains all of the images used throughout the game.

* panels – Folder – resources for loading the panels used throughout the menus.

* sounds – Folder – contains all of the sound clips and back-ground music used.

##C# src – Folder – contains all of the code used in Battleships.

* DeploymentController.cs – The DeploymentController controls the players actions during the deployment phase.

* DiscoveryController.cs – The battle phase is handled by the DiscorveryController. 

* EndingGameController.cs – The EndingGameController is responsible for managing the interactions at the end of a game.

* GameController.cs – The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

* GameLogic.cs – Opens the window, load resources, and opens the game loop.

* GameResources.cs – Defines all of the resources used by the game.

* HighScoreController.cs – Controls displaying and collecting high score data.

* MenuController.cs – The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

* UtilityFunctions.cs – This includes a number of utility methods for drawing and interacting with the Mouse. 

## C# Model – Folder – Contains all of the code used for establishing a game of Battleship

* AIHardPlayer.cs - AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.

* AIMediumPlayer.cs – The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship.

* AIOption.cs – The different AI levels.

* AIPlayer.cs – The AIPlayer is a type of player. It can randomly deploy ships, it also has functionality to generate coordinates and shoot at tiles.

* AttackResult.cs – AttackResult gives the result after a shot has been made.

* BattleShipsGame.cs – the BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players’ ships are all deployed before starting the game.
It also allows players to shoot and swap turns between players. It will also check if players are destroyed.

* Direction.cs – The direction the ship can be oriented.

* ISeaGrid.cs – The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponent’s grid.

* Player.cs – Play has its own _PlayerGrid, and can see a _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A play can also attack.

* ResultOfAttack.cs – The result of an attack.

* SeaGrid.cs– The SeaGrid is the grid upon which the ships are deployed.

* SeaGridAdapter.cs– The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile. 

* Ship.cs - A Ship has all the details about itself. For example, the shipname, size, number of hits taken and the location. It’s able to add tiles, remove, hits taken and if it’s deployed or destroyed.

* ShipName.cs – Visual Basic Code File – The names of all of the ships in the game.
 
* Tile.cs – Visual Basic Code File – Tile knows its location on the grid, if it is a ship and if it has been shot before.

* TileView.cs – Visual Basic Code File – The values that are visible for a given tile. 

##Below is a list of files in the previous visual basic version

###VB src – Folder – contains all of the code used the previous version of Battleships.

* DeploymentController.vb – Visual Basic Code File – The DeploymentController controls the players actions during the deployment phase.

* DiscoveryController.vb – Visual Basic Code File – The battle phase is handled by the DiscorveryController. 

* EndingGameController.vb – Visual Basic Code File – The EndingGameController is responsible for managing the interactions at the end of a game.

* GameController.vb – Visual Basic Code File – The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

* GameLogic.vb – Visual Basic Code File – Opens the window, load resources, and opens the game loop.

* GameResources.vb – Visual Basic Code File – Defines all of the resources used by the game.

* HighScoreController.vb – Visual Basic Code File – Controls displaying and collecting high score data.

* MenuController.vb – Visual Basic Code File – The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

* UtilityFunctions.vb – Visual Basic Code File – This includes a number of utility methods for drawing and interacting with the Mouse. 

###VB Model – Folder – Contains all of the code used for establishing a game of Battleship in the previous version

* AIHardPlayer.vb – Visual Basic Code File - AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.

* AIMediumPlayer.vb – Visual Basic Code File – The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship.

* AIOption.vb – Visual Basic Code File – The different AI levels.

* AIPlayer.vb – Visual Basic Code File – The AIPlayer is a type of player. It can randomly deploy ships, it also has functionality to generate coordinates and shoot at tiles.

* AttackResult.vb – Visual Basic Code File – AttackResult gives the result after a shot has been made.

* BattleShipsGame.vb – Visual Basic Code File – the BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players’ ships are all deployed before starting the game.
It also allows players to shoot and swap turns between players. It will also check if players are destroyed.

* Direction.vb – Visual Basic Code File – The direction the ship can be oriented.

* ISeaGrid.vb – Visual Basic Code File – The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponent’s grid.

* Player.vb – Visual Basic Code File – Play has its own _PlayerGrid, and can see a _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A play can also attack.

* ResultOfAttack.vb – Visual Basic Code File – The result of an attack.

* SeaGrid.vb – Visual Basic Code File – The SeaGrid is the grid upon which the ships are deployed.

* SeaGridAdapter.vb – Visual Basic Code File – The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile. 

* Ship.vb – Visual Basic Code File – A Ship has all the details about itself. For example, the shipname, size, number of hits taken and the location. It’s able to add tiles, remove, hits taken and if it’s deployed or destroyed.

* ShipName.vb – Visual Basic Code File – The names of all of the ships in the game.
 
* Tile.vb – Visual Basic Code File – Tile knows its location on the grid, if it is a ship and if it has been shot before.

* TileView.vb – Visual Basic Code File – The values that are visible for a given tile. 
