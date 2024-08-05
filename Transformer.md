# Transformer
The following features are not in the planed update list.

## Command Transformer

The following commands can be transformed:

- `/blockcycling` -> `/give <playerplayer> minecraft:debug_stick`
- `/blockinfo`, `/blocknbt` -> `/data get block`
- `/entityinfo`, `/entitynbt` -> `/data get entity`
- `/customrecipe` -> [recipe editor](https://crafting.thedestruc7i0n.ca/)
- `/exp` -> `/experience`
- `/gm`, `/gmc`, `/gms` -> `/gamemode`
- `/findbiome` -> `/locate biome`
- `/tempfly` -> use `luckperms permission context` to set temporal permission
- `/flyspeed` -> `/attribute <player> minecraft:generic.flying_speed`
- `/walkspeed` -> `/attribute <player> minecraft:generic.movement-speed`
- `/maxhealth` -> `/attribute <player> minecraft:generic.max_heath`
- `/playercollision` -> `/attribute <player> minecraft:generic.max_heath`
- `/groundclean` -> `kill @e[type=...]`
- `/spawner` -> interact `spawner` block with `spawn egg`
- `/spawnmob` -> `/summon`
- `/shoot` -> `/summon` with `motion`
- `/smite`, `/thunder` -> `/summon minecraft:lightning_bolt`
- `/stats`, `/statsedit` -> all stats files are located in `world/stats`
- `/tree` -> use `tree brush` from `world-edit mod`
- `/unbreakable` -> `/enchant <player> minecraft:unbreaking`
- `/item_maker` -> `/give`
- `/replaceblock` -> `/setblock`
- chunks loading/unloading commands -> These commands will not bring performance improve.
- `/note` -> `/attachment get note`
- `/...all` -> `/foreach ...`
- `/cuff` -> use `anti-build module` with `permission`
- `/cheque` -> use `command-attachment` to make magic-item.

## Command Generator
You can read more information about `vanilla minecraft` commands:
- https://www.digminecraft.com/generators/
- https://minecraft.tools/en/public-gallery.php