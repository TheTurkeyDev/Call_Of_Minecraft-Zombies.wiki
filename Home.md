Welcome to the Call Of Minecraft - Zombies wiki!

# Basic Game Mechanics

Right click to fire a weapon, left click to reload!
Collect points to buy new weapons, unlock doors, etc!

# Weapons

* [View the weapons and their stats](Weapons)

***


# Power-ups (Pickup to activate)

* Double Tap - lets you fire your weapon faster
* Max Ammo - enough said
* Insta-kill - lasts 30 seconds, enough said
* Fire sale - mystery boxes only cost 10 points
* Double points - lasts 30 seconds
* Nuke - clears all live zombies from the arena

***

# Perks (via Perk Machines)
* JuggerNog - shields some of the damage done to you
* Speed Cola - reloads your weapon faster
* Quick revive - revive people faster
* Double-tap (Not available)
* Stamin-up - allows you to run faster
* PHD Flopper - shields from fall damage and creates an explosion
* Deadshot_Daquir (Not available)
* Mule Kick - lets you have 3 weapons
* Electric Cherry - hurts nearby zombies on reload

***

# Arena Creation and Editing

## Arena Initial setup
* To create an arena, start with `/zombies createarena (name)`
* Fly to a point you want to be the upper bound of the arena cuboid and type p1
* Fly to a point you want to be the lower bound of the arena cuboid and type p2
* Fly to wherever you want the various spawn to be, and set them.
* Then fly to wherever you want there to be zombie spawn points and type add
* To remove a point, simply break the end portal that appears

***
## Zombie Spawns

* To edit the spawns of players, use `/zombies edit (arena)`
* To edit the spawns of zombies, use `/zombies editspawns (arena)`

***
## Barriers
* To add a barrier (that zombies can break to get to players), use `/zombies addbarrier (arena)`
* Then, using the wooden sword provided, select the block to let them break
* Then, select the associated spawn point that zombies will be travelling from
* Then, type in chat a price to repair the barrier (0 if it's free)

***
## Doors
* To add a door, use `/zombies adddoor (arena)`
* Using the wooden sword provided, select a block on the top left of the door
* Then, select a block on the bottom right of the door
* All blocks in this rectangle will convert to air when the door is opened
* Select the spawn points in the room the door leads to, so they know to not be used until the door is opened
* Select the sign that will open this door and type a price in chat!

***
## Mystery Boxes
* To add a mystery box, add a sign on a chest or with a chest under it following sign formatting below
* To add a weapon purchase location, add a sign as formatted below

***
## Teleporters
* To create a teleporter, go to the location where you want the player to be sent to
* Run the command `/z addteleporter (name)`. This will create a teleporter that sends the player to the location where the command was run from.
* Create Teleporter signs that when players use will teleport them to the location above. See [Signs](Signs) for more info on the sign

# [Signs](Signs)

To create a sign for use in game, use the format:
```
[zombies]
Type
Effect/Item
Price (if applicable) (/reload, for guns)
```
* Type is one of: box, gun, perk, pack, or teleporter
* These correspond to the type of item being sold at the sign
* Pack is the "pack-a-punch" effect