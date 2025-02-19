# Supported Placeholder API values in this plugin

## Leaderboard
* `comz_leaderboard_(stat)_(pos)` Gets the `pos` ranked player for that leaderboard `stat`
  * `comz_leaderboard_(stat)_(pos)_value` Same as above but only returns the value and not the player name
* `comz_leaderboard_(stat)_(playerName)` Gets the `playerName` `stat` line for the specified leaderboard
  * `comz_leaderboard_(stat)_(playerName)_value` Same as above but only returns the value and not the player name
  * available stats:
    * kills
    * revives
    * deaths
    * downs
    * gamesPlayed
    * highestRound
    * mostPoints
## Game
* `comz_arena_(arenaName)_(info)` Get's and displays the specified `info` for the supplied `arenaName`
  * supported info
    * status
    * wave
    * players
