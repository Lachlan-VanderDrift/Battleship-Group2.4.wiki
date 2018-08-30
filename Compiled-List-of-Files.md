# Battleships Compiled File List
## /BattleShips
* build.sh – Code compiler
* run.sh – Executes the compiled code
* clean.sh – Clears the code after use
* .GITIGNORE – A file that defines what files are ignored by git
* Contributions.txt – Lists the contributors to the program
* Out.txt – The log of compiler, displays general information and issues with compiling
* README – Battleships README file offers info about the game
## /lib
* SwinGame.dll – A Dynamic Link Library that holds many different code algorithms when you use the tag “SwinGame”
* cygpath – A file used to convert windows filenames to Cygwin
* *All folders have different .lib files and .dll files*
## /Resources
* highscores.txt – contains the player and their highscore
* SwinGame.icns – the desktop icon for the app
### Resources/animation
* splash – contains the animation for the splash and explosion
* startup – contains the programs splash screen
### /Resources/bundles
* FileDialog – Font for text in dialog
* splash – loads all resources for the splash screen
### /Resources/fonts
* ariel – font file for the font “ariel”
* cour– font file for the font “cour”
* ffaccess – font file for the font “ffaccess”
* maven_pro_regular - font file for the font “maven_pro_regular”
### /Resources/images
* deploy - Ship Placement Screen background
* deploy_button_hl - Image for the ship click button
* deploy_dir_button_horiz - directional buttons (horizontal highlighted)
* deploy_dir_button_vert - directional buttons (vertical highlighted)
* deploy_playbutton - Image for the play button on the deployment screen
* deploy_randomize_button - Image for the random ship placement button on the deployment screen
* discover - Main Screen Background
* explosion - Contains the frames for the explosion animation
* fdFile - File Icon
* fdFolder - Folder Icon
* FileDialog_Active - File Dialog Window in focus
* FileDialog_Background - File Dialog Background
* FileDialog_Inactive - File Dialog Window not in focus
* FileDialog_Scroll - Scroll bar dot
* FileDialog_ScrollSmall - Smaller Scroll Bar dot
* loader_empty - Empty Load Bar
* loader_full - Full Load Bar
*  main_page - main game logo
* ship_deploy_horiz_1 - 1 size ship facing horizontal
* ship_deploy_horiz_2 - 2 size ship facing horizontal
* ship_deploy_horiz_3 - 3 size ship facing horizontal
* ship_deploy_horiz_4 - 4 size ship facing horizontal
* ship_deploy_horiz_5 - 5 size ship facing horizontal
* ship_deploy_ver_1 - 1 size ship facing Vertically
* ship_deploy_ver_2 - 2 size ship facing Vertically
* ship_deploy_ver_3 - 3 size ship facing Vertically
* ship_deploy_ver_4 - 4 size ship facing Vertically
* ship_deploy_ver_5 - 5 size ship facing Vertically
* splash - Contains frames for the Splash animation
* SplashBack -splash screen background 
* Swinburne - Swinburne Logo
* SwinGameAni - Contains frames for the Swingame logo animation
* SwinGameAni - Contains Frames for the SwinGame Name animation
### /Resources/panels
* FileDialog.txt – Loads Bitmaps for the Main screen
### /Resources/sounds
* error – Plays an error sound
* hit – Plays an explosion sound
* horrordrone - Plays a Horror theme
* lose – Plays a sound after the player loses
* sink – Plays a sound after a ship has sunk
* swinGameStart.ogg - An ogg audio file for the Swinburne logo## 
* swinGame.Start – plays a sound when the Swinburne logo appears
* watershot – plays a splashing sound
* winner – plays a sound when the player wins
## /src
* DeploymentController - Class that handles the deploying of the ships
* DiscoveryController - Class that handles all input during the discovery phase
* EndingGameController - Class that handles the game after a game has finished
* GameController - Class that handles all game related code
* GameLogic - Class that performs all the Gameplay Logic and code
* GameResources - Class that adds and alters all resources for a game
* GameState - Class that determins what state a game is in and performs actions accordingly
* HighScoreController - Class that handles code related to the Highscore
* MenuController - Class that handles all menu related code
* UtilityController - Class that handles all utility related code
## /src/Modles
* AiHardPlayer - Class that performs the actions of a Hard AI when Hard difficulty is activated
* AiMediumPlayer - Class that performs the actions of a Medium AI when Medium difficulty is activated
* AiOption - Class that selects the difficulty of the AI
* AiPlayer - Class that creates the AI
* AttackResult - Class that Calculates the result of a turn
* BattleShipsGame - Class that creates players and deploys their ships before the game starts
* Direction - Class that sets orientation for a ship
* ISeaGrid - Class that defines the read-only grid interface that players can attack
* Player - Class that creates the player
* ResultOfAttack - Class that displays the result of an Attack
* SeaGrid - Class displays the grid interface that the ships are displayed
* SeaGridAdaptor - Class that swaps between the different grid interfaces
* Ship - Class that creates the ship
* ShipNme - Class that contains all of the ship names in the game
* Tile - Class that contains a tiles location, ship availability, and shot status
* TileView - Class that displays the tiles status
## /bin/Debug
* *Contains Files and Resources already stated above*	
## /temp
* *This Folder is Empty
