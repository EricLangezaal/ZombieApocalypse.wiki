## Overview
Unlike other settings, explaining everything about the zombie settings would become hard to manage in a comment.
Here I will explain how you can customize the zombies. Keep in mind that **most of this functionality was added in version 1.3+**.


All zombie settings can be found under the `zombies` key. Do not change the uppercase name of the zombies, these are required internally to link them. For the example/default configuration, see the configuration hosted [here](https://github.com/EricLangezaal/ZombieApocalypse/blob/master/src/main/resources/config.yml).

## Stopping a zombie from spawning
Each zombie type has an `enabled` key, which is set to `true` by default. Simply set this to `false` to stop it from spawning. Keep in mind that you can still get a spawn egg from it, but it won't load any of the settings if it is disabled.

## Changing their name
Each zombie type has a `name` key, which is the empty string by default. By setting this to anything else, you can make the zombies of that type have a visible custom name above their head, which could be useful for texture packs. You can also use color codes by utilizing the [`§`-symbol](https://www.digminecraft.com/lists/color_list_pc.php). 

## Changing their custom head
Each zombie can be fit with a custom head, which is managed through the `head` key under the name of the zombie. If you don't want them to have a custom head, just use the empty string `""` as value. The head key has to be a minecraft texture URL, denoting the skin whose head will be used. To find these URls, take a look at [Minecraft-Heads](https://minecraft-heads.com/custom-heads). Once you find a head you like, scroll all the way down to `Other`. Grab the blue link that starts with "http://textures.minecraft.net/..." and use this. Example giving the `JUMPER` zombie a slime head:
```YAML
JUMPER:
   enabled: true
   head: "http://textures.minecraft.net/texture/a20e84d32d1e9c919d3fdbb53f2b37ba274c121c57b2810e5a472f40dacf004f"
```
_For technical reasons, the zombies spawned on top of a `PILLAR` or after a `MULTIPLIER` dies are seen as `DEFAULT` type._

## Changing their attributes/stats
Under the name of a specific zombie, you can use the `attributes` key to define the attributes of a zombie, allowing you to modify stuff like its health, speed, damage and more. Some zombies don't have this section by default, in which case you can *add* it yourself (just copy it from one that has and start from there). If this is not set, the default value will be used. It is advised to set it yourself however. Down below is a list of attributes you can use, along with a short description and the default value for a regular zombie.
<br>
| Attribute Name  | Description | Default value |
| --------------- | ------------| ------------- |
| generic_movement_speed | run speed | 0.23 |
| generic_max_health | health points  | 20.0 |
| generic_knockback_resistance | percentage of knockback reduction | 0.0 |
| generic_attack_damage| attack damage | 3.0 |
| generic_follow_range| amount of blocks they follow you | 35.0 |
| generic_armor | armor defense points | 0.0 |
| generic_attack_knockback | block they knock you back | 0.0 |
| zombie_spawn_reinforcements | chance it spawns friends when hit | 0.0 |

An example would be the default setting for the tank zombie:
```YAML
TANK:
   enabled: true
   head: "http://textures.minecraft.net/texture/65e97ef120d94e916d196fc65c141a31c20540b083daf86a00b201885b4ef49c"
   attributes:
      generic_movement_speed: 0.2
      generic_max_health: 40.0
      generic_knockback_resistance: 1
      generic_attack_damage: 10.0
```
