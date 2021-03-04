Below are all the current permissions in the plugin.
The hierarchy shows permissions which override other permissions. i.e if a player has the `zombies.user` permission, they are defacto given permission to all sub permissions and thus don't explicitly need to be given the `zombies.listarenas` permission.

```
.
└── zombies.admin                                // Admin permission gives all permissions
    ├── zombies.user                             // User permission gives all user level permissions
    │   ├── zombies.join                         // Allows the player to join any game
    │   │   └── zombies.join.(arenaName)         // Allows the player to join a specific game
    │   ├── zombies.kit                          // Allows the player to use any kit
    │   │   └── zombies.kit.(kitName)            // Allows the player to use a specific kit
    │   ├── zombies.spectate                     // Allows the player to spectacte any arena
    │   │   └── zombies.spectate.(arenaName)     // Allows the player to spectate a specific arena
    │   ├── zombies.listarenas                   // Allows the player to run the list arenas command
    │   └── zombies.leaderboards                 // Allows the player to use the leader board command
    ├── zombies.reload                           // Allows the player to use the reload command
    ├── zombies.info                             // Allows the player to use the info command
    ├── zombies.listguns                         // Allows the player to use the listguns command
    ├── zombies.perks                            // Allows the player to use the perks command
    ├── zombies.kick                             // Allows the player to kick players out of a game
    ├── zombies.createarena                      // Allows the player to create an arena
    ├── zombies.removearena                      // Allows the player to remove an arena
    ├── zombies.enable                           // Allows the player to enable an arena
    ├── zombies.disable                          // Allows the player to disable an arena
    ├── zombies.forcestart                       // Allows the player to start a game
    ├── zombies.forceend                         // Allows the player to force end a game
    ├── zombies.editzspawns                      // Allows the player to edit zombie spawns in an arena
    ├── zombies.addbarrier                       // Allows the player to add barriers to an arena
    ├── zombies.removebarrier                    // Allows the player to remove barriers from an arena
    ├── zombies.adddoor                          // Allows the player to add doors to an arena
    ├── zombies.removedoor                       // Allows the player to remove doors from an arena
    ├── zombies.addteleporter                    // Allows the player to add a teleporter to an arena
    ├── zombies.removeteleporter                 // Allows the player to remove the teleporter from an arena
    ├── zombies.disablepower                     // Allows the player to disable the power for an arena
    ├── zombies.cancel                           // Allows the player to cancel admin arena edit actions in progress
    └── zombies.debug                            // Allows the player to see debug information while in game
```