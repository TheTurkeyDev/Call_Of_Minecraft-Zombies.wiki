# Supported Placeholder API values in this plugin

## Leaderboard
* `comz_leaderboard_(stat)_(pos)` Gets the `pos` ranked player for that leaderboard `stat`
  * `comz_leaderboard_(stat)_(pos)_value` Same as above but only returns the value and not the player name
* `comz_leaderboard_(stat)_(playerUUID)` Gets the `playerUUID` `stat` line for the specified leaderboard
  * `comz_leaderboard_(stat)_(playerUUID)_value` Same as above but only returns the value and not the player name

available (stat) options:
  * kills
  * revives
  * deaths
  * downs
  * gamesPlayed
  * highestRound
  * mostPoints

## Game
* `comz_arena_(arenaName)_(info)` Get's and displays the specified `info` for the supplied `arenaName`

available (info) options:
  * status
  * wave
  * players
