# Supported Placeholder API values in this plugin

This plugin's Identifier: `com/theprogrammingturkey/comz`

## Leaderboard
* `leaderboard_(stat)_(pos)` // Gets the `pos` ranked player for that leaderboard `stat`
* `leaderboard_(stat)_(playerName)` // Gets the `playerName` `stat` line for the specified leaderboard
  * available stats:
    * kills
    * revives
    * deaths
    * downs
    * gamesPlayed
    * highestRound
    * mostPoints
## Game
* `arena_(arenaName)_(info)` // Get's and displays the specified `info` for the supplied `arenaName`
  * supported info
    * status
    * wave
    * players
