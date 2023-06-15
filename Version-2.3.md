# 2.3

### Released June 14, 2023 - 06/14/2023

This is both a feature update and an issue fix. In terms of the feature, both the rosters and stats overlay have been updated to accommodate team sizes between 1 and 3. Name plates and stat columns will appear or disappear depending on how many players are in the game. The teams may be imbalanced and the proper amount of name plates/stat columns will be displayed for each team. This feature is intended to fix the issue where a team has less than 3 players, and an out of bounds exception is thrown which will cause name plates/stat columns to stop from displaying for certain players.

* Rosters
    * Added visibility checks to name plates. A name plate will be visible with boost and events for each player on a team.
* Stats
    * Added visibility checks to stat columns. A stat column will be visible with the player's game stats for each player on a team.