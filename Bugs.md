General TODO, BUG and FIXME:
#

TODO: <br />
•	(1.0) Add a click to continue after winning or losing. <br />
•	(2.0) Add an easy AI. <br /> <br />
BUG: <br />
•	(1.0) Manual ship placement places ship 3 rows too low. <br />
•	(1.1) In ship deployment, after selecting pressing the side-ways option, you cannot select the upward option. <br />
•	(1.2) Placing ship is taking priority over moving over. <br />
•	(2.0) AI is always set to hard <br /> <br />
FIXME: <br />
•	(1.0) Pressing the random to fast the program will complain about the space [2, 5] being already taken. <br />
•	(2.0) When entering name at high score screen, entering three characters will push the first character out of vision. <br />
•	(3.0) Have stats remain in the win/loss screen 
#
Specific TODO, BUG and FIXME:
#
TODO: <br />
•	EndingGameController.vb: (Function) DrawEndOfGame should be modified to have “Click to continue” text below “YOU LOSE!” and “—WINNER –“. <br />
•	Add an easy AI with file name: “AIEasyPlayer” and the change GameController.vb: Line 79 to _ai = New AIEasyPlayer(_theGame). <br /> <br />
BUG: <br />
•	DeploymentController.vb: Lines 92-93 suspicious for BUG (1.0) and possibly FIXME (1.0). <br />
•	DeploymentController.vb: Lines 59-73 needs rearrangement to put priorities buttons over ship placement. Possible fix for BUG (1.1), (1.2) and maybe FIXME (1.0). <br />
•	HandleController.vb: Line 68 needs to be changed from Direction.LeftRight to Direction.UpDown for bug (1.1). <br />
•	MenuController.vb: Lines 251 and 253 need to be changed from SetDifficulty(AIOption.Hard) to SetDifficulty(AIOPtion.Easy) and SetDifficulty(AIOption.Medium) respectfully. <br /> <br />
FIXME: <br />
•	HighScoreController.vb: Lines ~176-~180 to solve FIXME (2.0). <br />


