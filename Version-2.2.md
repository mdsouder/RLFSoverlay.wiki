# 2.2

### Released June 13, 2023 - 06/13/2023

Fixed an issue where the stats bar for an individual player would show during replay if the user had BakkesMod Best POV enabled and the camera switched to another player during the replay. Also fixed an issue when a game would go to OT causing the placement of the scoreboard time to change, and the position would not be reset to center upon start of new game. 
* Added a check to see if the game is in a replay to also disable the player stats bar.
* Added an else condition to see if the game is not in OT to center the scoreboard time. 