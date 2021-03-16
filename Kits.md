Kits allow you to provide users with varying game play experiences ranging from different starting load outs to different rewards at each round completion

Kits.json example (The below is not valid json, but you need to make sure yours is)
```json5
{
    "kit_name_1":
    {
        "points": 10 // Or what ever you want the player to start with
        "weapons":
        [
            {
                "weapon_name": // Weapon name from guns.json or "Grenade" or "Monkey Bomb"
            }
            ...
        ],
        "perks":
        [
            {
                "perk_name": // Perk id ex: 'quick_revive'
            }
            ...
        ],
        "round_rewards":
        [
            {
                "after_round": 1 // The round, once complete, to give this round rewards on
                "points": 10
                "weapons":
                [
                    {
                        "weapon_name": // Weapon name from guns.json or "Grenade" or "Monkey Bomb"
                    }
                    ...
                ],
                "perks":
                [
                    {
                        "perk_name": // Perk id ex: 'quick_revive'
                    }   
                    ...
                ],
            },
            ...
        ]
    },
    "kit_name_2":
    {
        ...
    }
    ...
}
```