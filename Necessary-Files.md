# Necessary Files:
## Resource Files _(Resources)_:
To cover the list is foolish since the individual files tell what they are for (e.g. “fonts” is for fonts, animations are text files that tell an image to display over a certain time frame, etc.). We assume that all files are necessary unless listed in the unnecessary page or if listed in the functional issues where there may be a missing file.

## Script files _(src)_:
* _**GameLogic.vb**_ – This is main file used that starts up the graphics window and handles the main game loop.
* _**GameController.vb**_ – This is the next main file that handles all the different states of the game and when to call the different controllers for input and drawing, as well as handling the AI.
* _**GameResources.vb**_ – This is the file used to call in all the multimedia files in the ‘Resources’ folder that are required for the game, as well as to play the intro splash screen.
* _**GameState.vb**_ – This file stores the enumeration for all the different game states.
* _**DeploymentController.vb**_ – This file is used to handle the input and drawing of the deployment scene.
* _**DiscoveryController.vb**_ – This file is used to handle the input and drawing of the attack phase (AI is done in a different script).
* _**EndingGameController.vb**_ – Handles drawing the end game scene based on whether you win or lose. Also handles basic input which brings it to the high score scene.
* _**HighScoreController.vb**_ – Handles the drawing of the high score screen as well as saving and loading it from a text file. (Unsure if it handles input from the player after winning).
* _**MenuController.vb**_ – Handles the input and drawing of the menu scene as well as it’s sub menus which is the setup menu and the pause menu during the attack phase.
* _**UtilityFunctions.vb**_ – This file is for using certain utility functions that help improve the drawing and input between the player and the game.

* _**Model\AIPlayer.vb**_ – The easy AI opponent version that can simply play the game.
* _**Model\AIMediumPlayer.vb**_ – The medium AI opponent that will try to destroy a ship when it finds it.
* _**Model\AIHardPlayer.vb**_ – The hard AI opponent that can learn which way a ship may be facing, and will manage which ship it has destroyed whether it has destroyed multiple ships during difficult searching phases.
* _**Model\AIOption.vb**_ – An enumeration for the easy, medium or hard opponents.
* _**Model\AttackResult.vb**_ – This file is used to display the result of an attack, whether hit or miss or destroyed ship, row, column, etc.
* _**Model\BattleShipsGame.vb**_ – This file seems to handle the number of players and what they do between each other in game (not sure if other player is referred to as AI or human).
* _**Model\Direction.vb**_ – An enumeration which tells which orientation of the ship’s placement.
* _**Model\ISeaGrid.vb**_ – An interface that seems to connect the three separate sea grids in the deployment phase and attack phase.
* _**Model\Player.vb**_ – This file handles what the player can see or do during the attack phase.
* _**Model\ResultOfAttack.vb**_ – An enumeration that tells the result of an attack.
* _**Model\SeaGrid.vb**_ – This file handles the sea grid placement for where the ships are located and is used during both the deploy and attack phase, including how many ships are destroyed.
* _**Model\SeaGridAdapter.vb**_ – This file is used to change the view for how sea grid is seen. I.e. when the ships are shown as ships in the deployment phase but as tiles in the attack phase.
* _**Model\Ship.vb**_ – Handles all the details of the ship such as what type it is, and what state it is in between the deploy phase and attack phase.
* _**Model\ShipName.vb**_ – An enumeration for all the ship’s different names (which is also their size).
* _**Model\Tile.vb**_ – This file handles the details of each tile in the grid, especially during the attack phase as to whether it’s a hit, miss or not selected yet.
* _**Model\TileView.vb**_ – An enumeration for the state the tile is in.
