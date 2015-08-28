# Necessary Files:
## Resource Files _(Resources)_:
To cover the list is foolish since the individual files tell what they are for (e.g. “fonts” is for fonts, animations are text files that tell an image to display over a certain time frame, etc.). We assume that all files are necessary unless listed in the unnecessary page or if listed in the functional issues where there may be a missing file.

## Script files _(src)_:
* **GameLogic.vb** – This is main file used that starts up the graphics window and handles the main game loop.
* **GameController.vb** – This is the next main file that handles all the different states of the game and when to call the different controllers for input and drawing, as well as handling the AI.
* **GameResources.vb** – This is the file used to call in all the multimedia files in the ‘Resources’ folder that are required for the game, as well as to play the intro splash screen.
* **GameState.vb** – This file stores the enumeration for all the different game states.
* **DeploymentController.vb** – This file is used to handle the input and drawing of the deployment scene.
* **DiscoveryController.vb** – This file is used to handle the input and drawing of the attack phase (AI is done in a different script).
* **EndingGameController.vb** – Handles drawing the end game scene based on whether you win or lose. Also handles basic input which brings it to the high score scene.
* **HighScoreController.vb** – Handles the drawing of the high score screen as well as saving and loading it from a text file. (Unsure if it handles input from the player after winning).
* **MenuController.vb** – Handles the input and drawing of the menu scene as well as it’s sub menus which is the setup menu and the pause menu during the attack phase.
* **UtilityFunctions.vb** – This file is for using certain utility functions that help improve the drawing and input between the player and the game.
* **Model\AIPlayer.vb** – The easy AI opponent version that can simply play the game.
* **Model\AIMediumPlayer.vb** – The medium AI opponent that will try to destroy a ship when it finds it.
* **Model\AIHardPlayer.vb** – The hard AI opponent that can learn which way a ship may be facing, and will manage which ship it has destroyed whether it has destroyed multiple ships during difficult searching phases.
* **Model\AIOption.vb** – An enumeration for the easy, medium or hard opponents.
* **Model\AttackResult.vb** – This file is used to display the result of an attack, whether hit or miss or destroyed ship, row, column, etc.
* **Model\BattleShipsGame.vb** – This file seems to handle the number of players and what they do between each other in game (not sure if other player is referred to as AI or human).
* **Model\Direction.vb** – An enumeration which tells which orientation of the ship’s placement.
* **Model\ISeaGrid.vb** – An interface that seems to connect the three separate sea grids in the deployment phase and attack phase.
* **Model\Player.vb** – This file handles what the player can see or do during the attack phase.
* **Model\ResultOfAttack.vb** – An enumeration that tells the result of an attack.
* **Model\SeaGrid.vb** – This file handles the sea grid placement for where the ships are located and is used during both the deploy and attack phase, including how many ships are destroyed.
* **Model\SeaGridAdapter.vb** – This file is used to change the view for how sea grid is seen. I.e. when the ships are shown as ships in the deployment phase but as tiles in the attack phase.
* **Model\Ship.vb** – Handles all the details of the ship such as what type it is, and what state it is in between the deploy phase and attack phase.
* **Model\ShipName.vb** – An enumeration for all the ship’s different names (which is also their size).
* **Model\Tile.vb** – This file handles the details of each tile in the grid, especially during the attack phase as to whether it’s a hit, miss or not selected yet.
* **Model\TileView.vb** – An enumeration for the state the tile is in.
