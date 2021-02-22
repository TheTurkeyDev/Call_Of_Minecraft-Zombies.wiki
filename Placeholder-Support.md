# Supported Placeholder API values in this plugin

## Leaderboard
* `com/theprogrammingturkey/comz_leaderboard_(stat)_(pos)` // Gets the `pos` ranked player for that leaderboard `stat`
* `com/theprogrammingturkey/comz_leaderboard_(stat)_(playerName)` // Gets the `playerName` `stat` line for the specified leaderboard
  * available stats:
    * kills
    * revives
    * deaths
    * downs
    * gamesPlayed
    * highestRound
    * mostPoints
## Game
* `com/theprogrammingturkey/comz_arena_(arenaName)_(info)` // Get's and displays the specified `info` for the supplied `arenaName`
  * supported info
    * status
    * wave
    * players
