> <table><tr><td>
> Welcome to fuji-fabric 's offical documentation.\nThis page is the `source code` used to generate the default `config.json` file.\n\nYou can press `CTRL + F` keys in your keyboard, and search any `option key` that you want to konw.\n\nAll the text inside `@Documentation` are the documentation text, which describe the following field.\n
> </td></tr></table>
> 
>> **common**
>> 
>> <table><tr><td>
>> Common options for fuji, which influce all modules.\n
>> </td></tr></table>
>> 
>>> **quartz**
>>> 
>>> <table><tr><td>
>>> Fuji use quartz library as scheduler, all the timer are managed by quartz.\nYou can use quartz language to define when to trigger a job.\nSee: https://www.freeformatter.com/cron-expression-generator-quartz.html\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "logger_level@documentation": "The fuji logger level.\nOptions: OFF/FATAL/ERROR/WARN/INFO/DEBUG/TRACE/ALL\n\nSet to `OFF` to supress all the messages from fuji.\nSet to `ALL` to display all the messages from fuji.\n"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> The fuji logger level.
>>> Options: OFF/FATAL/ERROR/WARN/INFO/DEBUG/TRACE/ALL
>>> 
>>> Set to `OFF` to supress all the messages from fuji.
>>> Set to `ALL` to display all the messages from fuji.
>>> 
>>> 
>>> ```json
>>> "logger_level": "WARN"
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **backup**
>>> 
>>> ```json
>>> "max_slots@documentation": "How many backup should we keep?"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> How many backup should we keep?
>>> 
>>> 
>>> ```json
>>> "max_slots": 15
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> ```json
>>> "skip@documentation": "The list of `path resolver` to skip\n"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> The list of `path resolver` to skip
>>> 
>>> 
>>> ```json
>>> "skip": ["head"]
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **language**
>>> 
>>> ```json
>>> "default_language": "en_us"
>>> ```
>>> 
>>> 
>> 
> 
>> **modules**
>> 
>> <table><tr><td>
>> A module means a standalone unit to provide a purpose.\n\nAll the module can work standalone, you can enable or disable any modules if you like.\n\nSome modules can work together to achive more purpose.\ne.g. A module can provides some placeholders for other modules to use.\n\nThe following fields are used to define the structure of the configuration.\nGo ahead, scroll the page down, and see more...\n
>> </td></tr></table>
>> 
>>> **resource_world**
>>> 
>>> <table><tr><td>
>>> This module adds another 3 worlds called `resource world`: resource_overworld, resource_nether, resource_the_end .\n\nCommand: /rw\n\nUse-case: you have 3 permanent-world which is boundary-limited, and you want to provides infinite\nresource for the newbie players, then you can use `resource world` while keeping the permanent-world.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **resource_worlds**
>>>> 
>>>> <table><tr><td>
>>>> What dimension type of resource worlds do you want to add?\n
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable_overworld": true
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "enable_the_nether": true
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "enable_the_end": true
>>>> ```
>>>> 
>>>> 
>>> 
>>> ```json
>>> "auto_reset_cron@documentation": "When to auto reset resource worlds"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> When to auto reset resource worlds
>>> 
>>> 
>>> ```json
>>> "auto_reset_cron": "0 0 20 * * ?"
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> ```json
>>> "seed@documentation": "The seed for resource worlds: overworld, the_nether and the_end.\n\nYou don't need to input this field, since the `seed` field will randomly generated and write every time resource worlds gets reset.\n"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> The seed for resource worlds: overworld, the_nether and the_end.
>>> 
>>> You don't need to input this field, since the `seed` field will randomly generated and write every time resource worlds gets reset.
>>> 
>>> 
>>> ```json
>>> "seed": "0"
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **newbie_welcome**
>>> 
>>> <table><tr><td>
>>> This module provides some jobs to trigger when a player is the first time to join the server.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **random_teleport**
>>>> 
>>>> <table><tr><td>
>>>> Random teleport the newbie player, and set his bed location.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "max_try_times": 32
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "min_distance": 5000
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "max_distance": 40000
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **teleport_warmup**
>>> 
>>> <table><tr><td>
>>> This module adds a warmup cooldown before player-teleporatation.\n\nThe teleportation will be cancelled if:\n1. the player runs too far.\n2. the player gets damage.\n3. the player is in combat.\n\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "warmup_second@documentation": "The second to wait before the teleportation."
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> The second to wait before the teleportation.
>>> 
>>> 
>>> ```json
>>> "warmup_second": 3
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> ```json
>>> "interrupt_distance@documentation": "How far should we cancel the teleportation."
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> How far should we cancel the teleportation.
>>> 
>>> 
>>> ```json
>>> "interrupt_distance": 1.0
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **motd**
>>> 
>>> <table><tr><td>
>>> This module customs your MOTD in server-list.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "enable_custom_server_icon": true
>>> ```
>>> 
>>> 
>>> ```json
>>> "list@documentation": "Fuji will randomly pick a motd each time the player refresh server list.\n"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> Fuji will randomly pick a motd each time the player refresh server list.
>>> 
>>> 
>>> ```json
>>> "list": ["<gradient:#FF66B2:#FFB5CC>Pure Survival %server:version% / Up %server:uptime% ❤ Discord Group XXX</gradient><newline><gradient:#99CCFF:#BBDFFF>%fuji:server_playtime%🔥 %fuji:server_mined%⛏ %fuji:server_placed%🔳 %fuji:server_killed%🗡 %fuji:server_moved%🌍"]
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **command_cooldown**
>>> 
>>> <table><tr><td>
>>> This module provides a cooldown before each command the player issued.\n\nUse-case: use this module to avoid some heavy-command abuse\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "command_regex_2_cooldown_ms@documentation": "Use `regex language` to define issued command cooldown.\n\nFor each player, each command has its cooldown.\n"
>>> ```
>>> 
>>> 
>>>> **command_regex_2_cooldown_ms**
>>>> 
>>> ```json
>>> "command_regex_2_cooldown_ms": {"download\\s*":120000,"rw tp (overworld|the_nether|the_end)":120000,"chunks\\s*":60000}
>>> ```
>>> 
>> 
>>> **top_chunks**
>>> 
>>> <table><tr><td>
>>> This module provides the `/chunks` command, which shows the `top laggy chunks` in the server.\n\nThe output is a score list, each score means a chunk, and how laggy the chunk is. (Large score means more laggy)\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "rows": 10
>>> ```
>>> 
>>> 
>>> ```json
>>> "columns": 10
>>> ```
>>> 
>>> 
>>> ```json
>>> "nearest_distance@documentation": "For a chunk, how much the radius used to search `the nearest player` around the chunk."
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> For a chunk, how much the radius used to search `the nearest player` around the chunk.
>>> 
>>> 
>>> ```json
>>> "nearest_distance": 128
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> ```json
>>> "hide_location@documentation": "Should we hide the chunk-position for a laggy-chunk?\n\nHide chunk location to avoid grief or privacy purpose.\n"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> Should we hide the chunk-position for a laggy-chunk?
>>> 
>>> Hide chunk location to avoid grief or privacy purpose.
>>> 
>>> 
>>> ```json
>>> "hide_location": true
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> ```json
>>> "type2score@documentation": "The dict to define how laggy a type(entity/entity_block) should be.\n\nFor example,\n`this.put(\"entity.minecraft.zombie\", 4);` means there are 15 zombies inside a chunk,\nthen the chunk gets score 15 * 4 = 60\n\nAny other types not inside the dict used the score defined for type `default`\n"
>>> ```
>>> 
>>> 
>>>> **type2score**
>>>> 
>>> ```json
>>> "type2score": {"entity.minecraft.armor_stand":10,"block.minecraft.jukebox":35,"block.minecraft.beehive":15,"entity.minecraft.falling_block":10,"entity.minecraft.item":10,"block.minecraft.beacon":35,"entity.minecraft.zoglin":8,"entity.minecraft.vindicator":20,"entity.minecraft.villager":25,"entity.minecraft.bee":15,"block.minecraft.mob_spawner":100,"entity.minecraft.endermite":5,"entity.minecraft.chest_boat":5,"block.minecraft.conduit":40,"entity.minecraft.cow":3,"block.minecraft.piston":10,"block.minecraft.comparator":5,"entity.minecraft.creeper":3,"entity.minecraft.item_frame":3,"entity.minecraft.skeleton":2,"entity.minecraft.cat":8,"entity.minecraft.glow_item_frame":3,"entity.minecraft.player":15,"block.minecraft.trapped_chest":2,"entity.minecraft.zombie":4,"block.minecraft.chest":1,"block.minecraft.dispenser":10,"block.minecraft.furnace":3,"entity.minecraft.zombified_piglin":5,"entity.minecraft.ravager":80,"entity.minecraft.panda":5,"entity.minecraft.tnt":70,"entity.minecraft.chicken":3,"entity.minecraft.piglin":2,"entity.minecraft.spider":2,"default":1,"entity.minecraft.evoker":20,"entity.minecraft.enderman":4,"entity.minecraft.boat":5,"block.minecraft.smoker":3,"entity.minecraft.hopper_minecart":20,"block.minecraft.hopper":8,"entity.minecraft.pillager":20,"entity.minecraft.mooshroom":3,"entity.minecraft.zombie_villager":8,"entity.minecraft.wither":55,"block.minecraft.daylight_detector":25,"block.minecraft.blast_furnace":4,"entity.minecraft.guardian":6,"block.minecraft.dropper":10,"entity.minecraft.drowned":2,"entity.minecraft.sheep":5,"block.minecraft.barrel":1,"entity.minecraft.vex":20,"entity.minecraft.experience_orb":3,"entity.minecraft.wolf":8}
>>> ```
>>> 
>> 
>>> **chat**
>>> 
>>> <table><tr><td>
>>> This module provides chat custom. (You might also want to enable `placeholder module`)\n\nCommand: /chat\n\nFeature:\n- You can create your own `regex transformaer` to repalce the input message.\n- You can insert any `placeholder` like `%world:name%` in the chat message. (See more placeholders in: https://placeholders.pb4.eu/user/default-placeholders/)\n- You can insert player's prefix and suffix. Just insert `fuji:player_prefix` and `fuji:player_suffix`.\n > Requires `luckperms` installed. See also: https://luckperms.net/wiki/Prefixes,-Suffixes-&-Meta\n > After you installed `luckperms` mod, just issue `/lp group default meta setprefix <yellow>[awesome]` to assign prefix.\n > Don't forget to change the format of `Chat module`, and issue `/fuji reload`\n- You can insert `item`, `inv` and `ender` to display your `item in your hand`, `your inventory` and `your enderchest`\n- You can insert `Steve` to mention another player named `Steve`.\n- You can insert `pos` to show the position.\n- You can use `markdown language` to define simple format.\n- You can use `mini-message language` to define complex format.\n > See: https://docs.advntr.dev/minimessage/format.html\n > See: https://placeholders.pb4.eu/user/quicktext\nPlaceholder:\n- %fuji:item%\n- %fuji:inv%\n- %fuji:ender%\n- %fuji:pos%\n- %fuji:date%\n- %fuji:player_prefix%\n- %fuji:player_suffix%\n\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "format@documentation": "The server chat format for all players.\n"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> The server chat format for all players.
>>> 
>>> 
>>> ```json
>>> "format": "<#B1B2FF>[%fuji:player_playtime%🔥 %fuji:player_mined%⛏ %fuji:player_placed%🔳 %fuji:player_killed%🗡 %fuji:player_moved%🌍]<reset> <<dark_green><click:suggest_command:'/msg %player:name% '><hover:show_text:'Time: %fuji:date%<newline><italic>Click to Message'>%player:displayname_visual%</hover></click></dark_green>> %message%"
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>>> **mention_player**
>>>> 
>>>> <table><tr><td>
>>>> If you insert `Steve` in chat message, then the player named `Steve` will get audio mention.\n
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "sound": "entity.experience_orb.pickup"
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "volume": 100.0
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "pitch": 1.0
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "repeat_count": 3
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "interval_ms": 1000
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **history**
>>>> 
>>>> <table><tr><td>
>>>> New joined players can see the historical chat messages.\n
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "cache_size@documentation": "How many chat components should we save, so that we can send for a new-join player."
>>>> ```
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> How many chat components should we save, so that we can send for a new-join player.
>>>> 
>>>> 
>>>> ```json
>>>> "cache_size": 50
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>> 
>>>> **display**
>>>> 
>>>> <table><tr><td>
>>>> You can insert `item`, `inv` and `ender` in message to display something with other players.\n
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "expiration_duration_s@documentation": "For each display data, how long should we save in the memory.\nNote that if a player shares its inventory items, then fuji will save a copy of his inventory data in the memory.\n"
>>>> ```
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> For each display data, how long should we save in the memory.
>>>> Note that if a player shares its inventory items, then fuji will save a copy of his inventory data in the memory.
>>>> 
>>>> 
>>>> ```json
>>>> "expiration_duration_s": 3600
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>> 
>>>> **pattern**
>>>> 
>>>> ```json
>>>> "list": [{"regex":"^BV(\\w{10})","replacement":"<underline><blue><hover:show_text:'$1'><click:open_url:'https://www.bilibili.com/video/BV$1'>bilibili $1</click></hover></blue></underline>"},{"regex":"(?<=^|\\s)item(?=\\s|$)","replacement":"%fuji:item%"},{"regex":"(?<=^|\\s)inv(?=\\s|$)","replacement":"%fuji:inv%"},{"regex":"(?<=^|\\s)ender(?=\\s|$)","replacement":"%fuji:ender%"},{"regex":"(?<=^|\\s)pos(?=\\s|$)","replacement":"%fuji:pos%"},{"regex":"((https?)://[^\\s/$.?#].\\S*)","replacement":"<underline><blue><hover:show_text:'$1'><click:open_url:'$1'>$1</click></hover></blue></underline>"}]
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **skin**
>>> 
>>> <table><tr><td>
>>> This module provides player skin management.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "default_skin@documentation": "The `default skin` used for player who has no skin set."
>>> ```
>>> 
>>> 
>>>> **default_skin**
>>>> 
>>> 
>>> ```json
>>> "random_skins@documentation": "Random skin for fake-player, if you enable the local skin for fake-player. See: FakePlayerManagerModule"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> Random skin for fake-player, if you enable the local skin for fake-player. See: FakePlayerManagerModule
>>> 
>>> 
>>> ```json
>>> "random_skins": [{"name":"textures","value":"eyJ0aW1lc3RhbXAiOjE1ODYzMjc4ODA1NjYsInByb2ZpbGVJZCI6ImI3MzY3YzA2MjYxYzRlYjBiN2Y3OGY3YzUxNzBiNzQ4IiwicHJvZmlsZU5hbWUiOiJFbXB0eUlyb255Iiwic2lnbmF0dXJlUmVxdWlyZWQiOnRydWUsInRleHR1cmVzIjp7IlNLSU4iOnsidXJsIjoiaHR0cDovL3RleHR1cmVzLm1pbmVjcmFmdC5uZXQvdGV4dHVyZS84NWZmZjI1ZDY2NzIwNmYyZTQ2ZDQ0MmNmMzU4YjNmMWVjMzYxMzgzOTE3NTFiYTZlZGY5NjVmZmM4M2I4NjAzIiwibWV0YWRhdGEiOnsibW9kZWwiOiJzbGltIn19fX0=","signature":"PoUf4TsNx6SVHTWZJ6Iwk3acWyiDk84VeKBVcOeqimaSBAGYKfeuXRTFV8c9IBE9cjsRAVaTGC/mwRfHlcD/rmxeDDOkhsFVidr8UL+91afIO8d+EnyoBghmnbZonqpcjCv+nkxQ5SP93qTDelD3jd8xF1FAU97BBvrx0yK+QNn5rPg2RUGGoUZUg75KlEJds1dNftpHc8IyAHz/FQIywlkohu26ghOqFStjok4WPHD3ok0z7Kwcjk7u58PYf67TkEGnGbmxTUDlNbLmxUqjxCr4NshS+e3y3jRfJN0nP82dbYh/NP2Fx8m7pSMsQtm/Ta2MN7JC0Pm2yvZB/APNoNHVSZZ2SOITbPF/yAkIdHrk+ieCKqDbeuc8TFs2n+6FktYdwPXcqrK266CzlSTPycVZQeyrgrOI+fqU1HwCz+MgdlcsAdAoyuFlFPaVqDesI46YPsSJzA3C3CNhjvuebOn357U9Po82eSFAPYbtBPVNjiNgiqn5l+1x8ZVHImwpGv/toa5/fUyfMmlxijwG/C9gQ4mE+buutMn9nfE1y/AisU/2DWeFBESw3eRAICcmVVi875N8kT+Wja8WsbpDCw+pV2wZC3x3nEdOceAdXtDEb0oy3bQPW3TSZ+Wnp68qwSxjI/aDosqVuyyqqlm+w/irUmNHGL+t7g/kD932g0Q="},{"name":"textures","value":"ewogICJ0aW1lc3RhbXAiIDogMTYyMDIyMDc4MTQyNCwKICAicHJvZmlsZUlkIiA6ICJiYjdjY2E3MTA0MzQ0NDEyOGQzMDg5ZTEzYmRmYWI1OSIsCiAgInByb2ZpbGVOYW1lIiA6ICJsYXVyZW5jaW8zMDMiLAogICJzaWduYXR1cmVSZXF1aXJlZCIgOiB0cnVlLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZjVmMTcyMGM3ODBhNzk1OGI0MWYxNTNlNTA2OWRiNjg2MWJkMjgxYmU0MzJlN2JjNzk0MTE0YTdmNGVjNTJmZCIsCiAgICAgICJtZXRhZGF0YSIgOiB7CiAgICAgICAgIm1vZGVsIiA6ICJzbGltIgogICAgICB9CiAgICB9CiAgfQp9","signature":"olnQih89nZxKFe0UzWiXU8+wlndGBClUqXxAabwEm6j15SZH9ue7Xd2OM2kRKBiHoqbT+2TSg4xG7cBeAeapVN4vpRP5NPujERl/JI41jYNhMb+DmskreS59fh0QfZPAxOpj/rmmAJVfNN1QblxRM3wlMGaEgS5TH9HfeehgLrBaaDM8/JAgnas4Yh6L0uRoNebjXHrhqgguVBMF3xsWpvpAPCzQCYX2vjCCF3WtOEy7EEUF4u5Lo4teQhr9yfnYGBc/ktE4I0MByqTaKrLqvF45n4jOShPP0RcmLh9JpOXyrScRuaUDhQ8bd8xhkWEb94HMzwznvDLNh1/nbNybCMb5GydYf51hJVfqjU5TMWID71F8FTTBJrCZDBRESFIP+QZ3czYP+urgzmfLgDmcoPIukMaHWLU6qFpTF0QazAgF4u5Fe4J6QEZSyZz0B2kqQG3vN1dXxLgHItjQbEeceChNYNjuZFOTleXzpYkg5/4Zqy6Oek3bMscTYY7IPBV56WiO8eGw5JYMfyDeM3iyh4ZxLEC3HDRtOTBHo7WxWPR/AUOU9HP9CdmKQbGThGAUuqlqRJzbg5XNRvKIcnngI329VZV5RmAnt+G5Vfy6uqBagpMQZ3720PXPG6H5q4SBuXmHt1ccKgJvQv9lTh20EymuIALTnCodr8qDbnRfdrI="},{"name":"textures","value":"ewogICJ0aW1lc3RhbXAiIDogMTYzODY4MjMwMjQ3MSwKICAicHJvZmlsZUlkIiA6ICI0ZjU2ZTg2ODk2OGU0ZWEwYmNjM2M2NzRlNzQ3ODdjOCIsCiAgInByb2ZpbGVOYW1lIiA6ICJDVUNGTDE1IiwKICAic2lnbmF0dXJlUmVxdWlyZWQiIDogdHJ1ZSwKICAidGV4dHVyZXMiIDogewogICAgIlNLSU4iIDogewogICAgICAidXJsIiA6ICJodHRwOi8vdGV4dHVyZXMubWluZWNyYWZ0Lm5ldC90ZXh0dXJlLzE0YjRlODI2OTJiOWRjYmY2YzEyOTJkNjJiNzMxN2MxMjRjNGMzOTQ2Y2FiMjFlY2E4NDJiNDJlNzBmMGMwMjIiLAogICAgICAibWV0YWRhdGEiIDogewogICAgICAgICJtb2RlbCIgOiAic2xpbSIKICAgICAgfQogICAgfQogIH0KfQ==","signature":"renIrkVFQUor3+5AeDYOcGtUnUpdk9/i5ANWFGCBTSVZjeKQ/t5xDEe9kqwsWawR/55N2+1Db2c7lIpHpJ4cGqtG7BzTm+TZNUgSOu0rG27DwxheiuGbYSMm/lQSiNi7FvRlhLXuxsYZ0nHhXKoeG4xW5PXaE/zjXeXR1hffnfR/ROanmK/m2nIbkfPo59wjc+ZTF3nxhX+tGay+7dy/Y6xqhyZ4ZnM1a9+z8hC8ERgXzUUczfhRaDPQcv9dEdpyQhlfJyEV6r6NBSpBVVNaZ2bGs+VyxrRVtr/nXigps1KtFXH3j+gBiNYJWu7LpDS+1DTezlP9qkbDUPSKuO1O913GDRdJxdcVn7HGYD3W6yGB0r6sDBvb7RYESMzafRIFbBjhJrJFi3/aQjxTuFSc66bUkDqNBGYQcXyUXP1wEuB22mwQABv2OZiFdXMMRDniSZvPsxoriDdAS+umHcrAgTApu13xLyJJa8tFBD9rpGxDDoUbnNJdzZSpjrgfu38Kgpa3pW45HY21eSOubQNdz7qBTBmQwVViuVoAqH9mM/HqeIrGzwdRJaOH3GsZRofr4zh9HVc+5o02W72d39BskA56ae8zjGza9sF1jhkgiaW1NH/zuu7LnfujjvvMcczrddv8P1r7yqsIwUrP0ObB+ylsCsrb6mAV5uqXuklS7e4="},{"name":"textures","value":"ewogICJ0aW1lc3RhbXAiIDogMTY0Nzg5MjUwMzUyMywKICAicHJvZmlsZUlkIiA6ICIxN2Q0ODA1ZDRmMTA0YTA5OWRiYzJmNzYzMDNjYmRkZiIsCiAgInByb2ZpbGVOYW1lIiA6ICJnaWZ0bWV0b25uZXMiLAogICJzaWduYXR1cmVSZXF1aXJlZCIgOiB0cnVlLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNmQ4MDU0OWEyNTJjYzI4ODJhNDUxMDc4NTUxMTNhMTg0NzJlNmI1YTVjNjE2YjI4NTc2Yjk4MjVjNDUzZGMzZSIsCiAgICAgICJtZXRhZGF0YSIgOiB7CiAgICAgICAgIm1vZGVsIiA6ICJzbGltIgogICAgICB9CiAgICB9CiAgfQp9","signature":"LtRvG/OteephxnjkSQfrdfbDUWUhoG1p4L2pIit1e7KF0UV/5BjgzfQUt+MXRrmJTGQVoJCZzHt+VFHT9UL1ptguabvM6sbBWaVmg7RPo1KKBYkmai+dP5ceCXPA2StVogKN+JjRwNF6Paw850IVha6h90It2VRk43/IbMzdSyTnMIH92WLb93BvENYX00yRCJY/m48tYECibH6FtX6vgqK6UgOgNVqW0g6Otuwx2Z4Pi0xUHn6i9gCayPrWSg6Y7cVQ5pM49t1A9tfN+Kt4J+sB63Ez0LSws3y/5MP/8sFUBQXKaZYpATK5dmBohZao9wroX9Ni9sADzPcGF3XAcHXZjRr2Qk6Y0AsukuAlXMPlDWFGxnVK+jElwcGEsx8g8cK5iufAuDAQLQSUJ6vgBUE8DndEfL+l8LpebRlgMT4kZIn75ZbhY4BU2zvs/fUp3mPhQjjkrTMqwofDFj6YxnZksUi+qwEIcRc3ysoFl6phMN5n2mRV6616l6DTSh6y7Vd6tT4s6UsfWlFUwC0gdaPrU0CSX96Afk+BSVceh6qxs0IJVBn1bBe0uDTwK1a3yUOMXvjosG0L8jzpNY7sGE6ybwHUxPMaNIilqvnhO2NdSgsNHVLlYHzh0jUMs5ap4U+9fAEYYr0OpkqgZ7l6aQeV4ME96RrGqZmEkxJPjas="},{"name":"textures","value":"eyJ0aW1lc3RhbXAiOjE1ODc4MDcxMTkyNzEsInByb2ZpbGVJZCI6IjIzZjFhNTlmNDY5YjQzZGRiZGI1MzdiZmVjMTA0NzFmIiwicHJvZmlsZU5hbWUiOiIyODA3Iiwic2lnbmF0dXJlUmVxdWlyZWQiOnRydWUsInRleHR1cmVzIjp7IlNLSU4iOnsidXJsIjoiaHR0cDovL3RleHR1cmVzLm1pbmVjcmFmdC5uZXQvdGV4dHVyZS9iMjI4MTk0OWZlZDc2M2Q3OWYwODZiNGU4MjE0ZGVjNTdiZDM4NzgzODhkOTJmYWQ4NmRjMzQxNzE2MWNkYjJkIiwibWV0YWRhdGEiOnsibW9kZWwiOiJzbGltIn19fX0=","signature":"N/b/lSK6Y3Wqm4lTj47YHbec9yVAj7XmDjfWhVAa033UNA30U8o+2pTY0aVDAzFut624iC3xjqMzBlXt7SczsT0w8EV+MnW51V6aPlanj5SQ6zVwB20TdhhAzBNvIQbvo4x4BL99ZpyBJMBRcCVEehjaD3rgshBxH6t2z7WzzYM1cij/5egedjhm8ek8DMdYYakN6DWIOWDv05VQSiWRMhitSI2sqJMTYKaJcLph7/56Ke5zRNtA2mwEcdB+GnDPkeEINzx3A0WG/vOS3iYL8L4T5Dv1GzBlq9s10R1K4Ks5TQLhVJ4Rp2S4COLvvWsgREHQVf6NEIOG2ww4wqTi/xmHni2d6TM9K+vtLSBE7umEvLeOzp8oqbQvtD1ipa0iatR8lEXU1bcGITtwZi+i+zLeOIfx2592XevcOGwTuvhBBM53rN5suLnpcGFIT5TuOQrFinT1+vXoE2D/UkDll8nvtGzJyqFgSSFDrvf0e6ZkbFlIQRoJGkfhnDLON2aEycOe9EcD+NiLDXQc9++j+3Kl5QFyze3xd21+ConIZRGDXKqvoEhfp1ovR7ND76IVOAoGMcDT4N+n+NWdXIilipux3gQ5UZkALw1ocFzhEZY9pCYw9e7XGQRh27N/RYns+sSI1qXbtBbl0FCl7X5efvsJLWId0JuEag5f5RAYYYo="}]
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **back**
>>> 
>>> <table><tr><td>
>>> This module provides `/back` command.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "ignore_distance@documentation": "If the player's teleportation destination is close enough, we ignore this telepotation."
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> If the player's teleportation destination is close enough, we ignore this telepotation.
>>> 
>>> 
>>> ```json
>>> "ignore_distance": 32.0
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **tpa**
>>> 
>>> <table><tr><td>
>>> This module provides `/tpa`, `/tpahere`, `/tpaacept` and `/tpadeny` commands.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "timeout@documentation": "Tpa request expiration duration. unit is second"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> Tpa request expiration duration. unit is second
>>> 
>>> 
>>> ```json
>>> "timeout": 300
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **works**
>>> 
>>> <table><tr><td>
>>> This module provides `/works` command.\n\nA `work` means a project (a building, a red-stone device ...) that crafted by a player.\n\nAll `work` types:\n1. Non-production work: the project don't produce any resource (e.g. bone, string, coal).\n2. Production work: the project produce some resource.\n   For a production-work, fuji provides the `production sample` to count the `hopper` and `minecart-hopper`\n\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "sample_time_ms@documentation": "For a production-work, how long should we sample it ?"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> For a production-work, how long should we sample it ?
>>> 
>>> 
>>> ```json
>>> "sample_time_ms": 3600000
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> ```json
>>> "sample_distance_limit@documentation": "For a production-work, how large the radius should we considered as the work's production"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> For a production-work, how large the radius should we considered as the work's production
>>> 
>>> 
>>> ```json
>>> "sample_distance_limit": 512
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> ```json
>>> "sample_counter_top_n@documentation": "For a production-work, we only display the topN output items"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> For a production-work, we only display the topN output items
>>> 
>>> 
>>> ```json
>>> "sample_counter_top_n": 20
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **world_downloader**
>>> 
>>> <table><tr><td>
>>> This module provides `/download` command.\n\nThis command allows to downlaod nearby chunks around a player.\n\nUse-case: if a player wants to download his buildings, or just want to download the redstone-structure\nso that he can debug in his single-player world.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "url_format@documentation": "The url format used to broadcast"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> The url format used to broadcast
>>> 
>>> 
>>> ```json
>>> "url_format": "http://example.com:%port%%path%"
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> ```json
>>> "port": 22222
>>> ```
>>> 
>>> 
>>> ```json
>>> "bytes_per_second_limit@documentation": "Max download speed limit for each connection."
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> Max download speed limit for each connection.
>>> 
>>> 
>>> ```json
>>> "bytes_per_second_limit": 128000
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> ```json
>>> "context_cache_size@documentation": "Max download request allowed in the memory at the same time."
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> Max download request allowed in the memory at the same time.
>>> 
>>> 
>>> ```json
>>> "context_cache_size": 5
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **deathlog**
>>> 
>>> <table><tr><td>
>>> This module provides `/deathlog` command.\n\nLog player's inventory when he die, so that we can restore his inventory later.\n\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **placeholder**
>>> 
>>> <table><tr><td>
>>> This module provides some extra `placeholder`.\nExtra placeholder:\n- %fuji:player_mined%\n- %fuji:server_mined%\n- %fuji:player_placed%\n- %fuji:server_placed%\n- %fuji:player_killed%\n- %fuji:server_killed%\n- %fuji:player_moved%\n- %fuji:server_moved%\n- %fuji:player_playtime%\n- %fuji:server_playtime%\n\nYou can also use [the default available placeholders](https://placeholders.pb4.eu/user/default-placeholders/)\nin anywhere. (Yeah, you can use `placeholder` in the `en_us.json` language file, it works)\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **multi_obsidian_platform**
>>> 
>>> <table><tr><td>
>>> In vanilla minecraft, each `ender-portal` links to `the only one obsidian platform`.\nThis module makes each `ender-portal` links to its own `obsidian platform`.\n\nmakes every EnderPortal generate its own Obsidian Platform (Up to 128 in survival-mode.\nYou can even use creative-mode to build more Ender Portal and more ObsidianPlatform.\n\nPlease note that: all the obsidian-platform are vanilla-respect, which means they have the same chunk-layout and the same behaviour as vanilla obsidian-platform which locates in (100,50,0))\n\nUse-case: you want more `obsidian platform` for your redstone-struture.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "factor@documentation": "The coordination-convertion factor between overworld and the_end.\nIn vanilla minecraft, the factor between overworld and the_nether is 8."
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> The coordination-convertion factor between overworld and the_end.
>>> In vanilla minecraft, the factor between overworld and the_nether is 8.
>>> 
>>> 
>>> ```json
>>> "factor": 4.0
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **op_protect**
>>> 
>>> <table><tr><td>
>>> auto deop an op-player when he leaves the server.
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **pvp**
>>> 
>>> <table><tr><td>
>>> This module provides `/pvp` command.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **whitelist**
>>> 
>>> <table><tr><td>
>>> for offline whitelist, this makes whitelist ONLY compare the username and ignore UUID!\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **command_permission**
>>> 
>>> <table><tr><td>
>>> See [permission](https://github.com/sakurawald/fuji-fabric/wiki/Permission)\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **head**
>>> 
>>> <table><tr><td>
>>> This module provides `/head` command, so that players can buy custom-head.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **profiler**
>>> 
>>> <table><tr><td>
>>> Enable this module requires `spark` mod installed.\n\nThis module provides `/profiler` command to show server health status (including os, vm, cpu, ram, tps, mspt and gc)\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **command_spy**
>>> 
>>> <table><tr><td>
>>> log command issue into the console.
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **scheduler**
>>> 
>>> <table><tr><td>
>>> This module provides scheduler for auto-run jobs, and `/schudler_trigger` command.\n\nYou can add schedule jobs by cron expression, set the random command-list to be executed.\n\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **config**
>>> 
>>> <table><tr><td>
>>> This module provides `/fuji reload` command, so that you can reload modules in game.
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **test**
>>> 
>>> <table><tr><td>
>>> This module provides some test commands for development.\nThis module only works in development-environment.\nIf you enable this module in a production-environment, then nothing will happen.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **language**
>>> 
>>> <table><tr><td>
>>> This module provides multi-language support for your players.\n\nDisable this module: all the players use the `default_language`\n\nEnable this module: will try to respect the player's client-side language, if the server-side supports its\nlanguage\n\n\nFeature:\n- Respect the player's client-side language-setting.\n- If the player's client-side language-setting is not supported, then use the default language.\n- Lazy-load support, which means if a language is not required, then it will not be loaded.\n- Dynamic-reload support, you need to enable `ConfigModule` to use reload command.\n\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **afk**
>>> 
>>> <table><tr><td>
>>> This module provides afk detection.\n\nIf a player is idle long enough, he will be marked as afk state.\nA afk player will display in `tab list`.\n\nA player can issue `/afk` command to afk manually.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "format@documentation": "The tab-name format when a player is afk"
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> The tab-name format when a player is afk
>>> 
>>> 
>>> ```json
>>> "format": "<gray>[AFK] <reset>%player:name_visual%"
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> ```json
>>> "afk_checker@documentation": "The afk checker is a timer to check and mark the player's recently active time."
>>> ```
>>> 
>>> 
>>>> **afk_checker**
>>>> 
>>>> ```json
>>>> "cron@documentation": "The cron to define how the afk_checker is triggered."
>>>> ```
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> The cron to define how the afk_checker is triggered.
>>>> 
>>>> 
>>>> ```json
>>>> "cron": "0 0/5 * ? * *"
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "kick_player@documentation": "Should we kick a player if he is afk ?"
>>>> ```
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> Should we kick a player if he is afk ?
>>>> 
>>>> 
>>>> ```json
>>>> "kick_player": false
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>> 
>> 
>>> **command_interactive**
>>> 
>>> <table><tr><td>
>>> This module allows you to write commands in `sign block`.\n\nExample 1\n\n```\n/say hi %player:name%\nline 2 empty\nline 3 empty\nline 4 epmty\n```\n\nExample 2\n\n```\nprefix /say first\n/say the second\n/say hi %player:name%\n/say the last command\n```\n\nExample 3\n```\nprefix /say this is\nthe first /say and the\nsecond\nline 4 empty\n```\n\nNote:\n\n- You need to press `shift + right click` to edit an `interactive sign`\n- The command is executed as `the player in the console`. (Not executed as the console)\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **home**
>>> 
>>> <table><tr><td>
>>> This module provides `/home` command.\n\nMeta:\n- Integer `fuji.home.home_limit` # The home number per player limit.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **system_message**
>>> 
>>> <table><tr><td>
>>> This module allows you to custom every system-message defined by mojang in `./assets/minecraft/lang/en_us.json`\n\nThe mojang offical en_us.json file may looks like: [en_us.json for minecraft 1.21](https://github.com/sakurawald/fuji-fabric/blob/dev/.github/files/en_us.json)\n\nThe system messages including:\n- Player join and leave server message\n- Player advancement message\n- Player death message\n- Player command feedback\n- Player white-list message\n- ... (and 7000+ other system messages)\n\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "key2value@documentation": "The language keys to hijack."
>>> ```
>>> 
>>> 
>>>> **key2value**
>>>> 
>>> ```json
>>> "key2value": {"multiplayer.player.joined":"<rainbow>+ %s","multiplayer.disconnect.not_whitelisted":"<rainbow>Please apply a whitelist first!","death.attack.explosion.player":"<rainbow>%1$s booooooom because of %2$s","commands.seed.success":"<rainbow> Seeeeeeeeeeed: %s"}
>>> ```
>>> 
>> 
>>> **sit**
>>> 
>>> <table><tr><td>
>>> This module provides `/sit` command, and the ability to sit by right-click any chair.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "allow_right_click_sit": true
>>> ```
>>> 
>>> 
>>> ```json
>>> "max_distance_to_sit": -1
>>> ```
>>> 
>>> 
>>> ```json
>>> "must_be_stairs": true
>>> ```
>>> 
>>> 
>>> ```json
>>> "required_empty_hand": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "allow_sneaking": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "no_opaque_block_above": false
>>> ```
>>> 
>>> 
>> 
>>> **command_alias**
>>> 
>>> <table><tr><td>
>>> This module provides command alias.\n\nAn alias means we redirect a command-node into another command-node.\nThe requirement of comamnd-node is extended.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "alias": [{"from":["r"],"to":["reply"]},{"from":["i","want","to","modify","chat"],"to":["chat","format"]}]
>>> ```
>>> 
>>> 
>> 
>>> **command_rewrite**
>>> 
>>> <table><tr><td>
>>> This module provides command rewrite, so that you can use `regex language` to rewrite the `command line` a player issued.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "rules": [{"from":"home","to":"home tp default"}]
>>> ```
>>> 
>>> 
>> 
>>> **world**
>>> 
>>> <table><tr><td>
>>> This module provides `/world` command, which teleport the player to target dimension.
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **multiplier**
>>> 
>>> <table><tr><td>
>>> This module provides some `numeric multiplier`.\n\nSupported `numeric types`:\n- `damage`: damage to plaer\n- `experience`: experience a player gained\n\nExample 1\n\nIf you want to `doubled` the damage from zombie to a player.\nYou can set a meta by: `/lp group default meta set fuji.multiplier.damage.minecraft:zombie 2`\n\nExample 2\n\nIf you want to cancel fall damage for all players. You can use `damage multiplier`.\nYou can set a meta by: `/lp group default meta set fuji.multiplier.damage.minecraft:fall 0`\n\nExample 3\n\nIf you want to `doubled` all the damages to a player.\nYou can set a meta by: `/lp group default meta set fuji.multiplier.damage.all 2`\n\nExample 4\n\nIf you want to `doubled` all the experience a player gained.\nYou can set a meta by: `/lp group default meta set fuji.multiplier.experience.all 2`\n\nExample 5\n\nIf you want to `half` all the damages to a player.\nYou can set a meta by: `/lp group default meta set fuji.multiplier.damage.all 0.5`\n\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **command_warmup**
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **regex2ms**
>>>> 
>>> ```json
>>> "regex2ms": {"back":3000}
>>> ```
>>> 
>> 
>>> **disabler**
>>> 
>>> <table><tr><td>
>>> This module provides `disabler` to disable checkers in `vaniila minecraft`.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **chat_speed_disabler**
>>>> 
>>>> <table><tr><td>
>>>> This module bypass \Kicked for spamming\\n
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **move_speed_disabler**
>>>> 
>>>> <table><tr><td>
>>>> Disable `moved too quickly` and `vehicle too quickly` check
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **max_player_disabler**
>>>> 
>>>> <table><tr><td>
>>>> Bypass the max players limit of the server.\n
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **anti_build**
>>> 
>>> <table><tr><td>
>>> This module provides anti-build purpose.\n\nUse-case: ban some item/block/entity\n\nAnti types:\n- break_block\n- place_block\n- interact_item\n- interact_block\n- interact_entity\n\nFor example, let's say you want to ban TNT:\n1. add `minecraft:tnt` into `place_block` list\n\nAnd it's done.\n\nUse `/lp user <player> permission set fuji.anti_build.place_block.bypass.minecraft:tnt` to\nallow a player place the tnt.\n\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **anti**
>>>> 
>>>>> **break_block**
>>>>> 
>>>>> ```json
>>>>> "id": ["minecraft:gold_block"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **place_block**
>>>>> 
>>>>> ```json
>>>>> "id": ["minecraft:tnt"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **interact_item**
>>>>> 
>>>>> ```json
>>>>> "id": ["minecraft:lava_bucket"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **interact_block**
>>>>> 
>>>>> ```json
>>>>> "id": ["minecraft:lever"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **interact_entity**
>>>>> 
>>>>> ```json
>>>>> "id": ["minecraft:villager"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>> 
>> 
>>> **nickname**
>>> 
>>> <table><tr><td>
>>> This module provides `/nickname` command.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **color**
>>> 
>>> <table><tr><td>
>>> This module provides colorize for: sign, anvil\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **sign**
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **anvil**
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **functional**
>>> 
>>> <table><tr><td>
>>> This module provides commands to open `remote functional blocks` (e.g. workbench, enderchest...)\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **workbench**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/workbench` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **enchantment**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/enchantment` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "override_power@documentation": "Should we override the power of proviers for the opened enchant table?"
>>>> ```
>>>> 
>>>> 
>>>>> **override_power**
>>>>> 
>>>>> ```json
>>>>> "enable": true
>>>>> ```
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "power_provider_amount@documentation": "How many power providers for the opened enchant table.\nFor a max level of enchant table, it requires 15 power providers."
>>>>> ```
>>>>> 
>>>>> 
>>>>> <table><tr><td>
>>>>> How many power providers for the opened enchant table.
>>>>> For a max level of enchant table, it requires 15 power providers.
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "power_provider_amount": 15
>>>>> ```
>>>>> 
>>>>> </td></tr></table>
>>>>> 
>>>> 
>>> 
>>>> **grindstone**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/grindstone` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **stonecutter**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/stonecutter` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **anvil**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/anvil` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **cartography**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/cartography` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **enderchest**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/enderchest` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **smithing**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/smithing` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **loom**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/loom` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **carpet**
>>> 
>>> <table><tr><td>
>>> This module provides some purpose about `carpet-fabric` mod.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **fake_player_manager**
>>>> 
>>>> <table><tr><td>
>>>> Enable this module requires `carpet-fabric` mod installed.\n\nThis module provides some management for `fake-player` and `/player` command.\n
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "caps_limit_rule@documentation": "How many fake-player can each player spawn (in different time)?\n\nThe tuple means (day_of_week, minutes_of_the_day, max_fake_player_per_player).\nThe range of day_of_week is [1,7].\nThe range of minutes_of_the_day is [0, 1440].\n\nFor example: (1, 0, 2) means if the days_of_week >= 1, and minutes_of_the_day >= 0, then the max_fake_player_per_player now is 2.\n\nBesides, you can add multi rules, the rules are checked from up to down.\nThe first rule that matches current time will be used to decide the max_fake_player_per_player.\n\nYou can issue `/player who` to see the owner of the fake-player.\nOnly the owner can operates the fake-player. (Op can bypass this limit)\n\n"
>>>> ```
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> How many fake-player can each player spawn (in different time)?
>>>> 
>>>> The tuple means (day_of_week, minutes_of_the_day, max_fake_player_per_player).
>>>> The range of day_of_week is [1,7].
>>>> The range of minutes_of_the_day is [0, 1440].
>>>> 
>>>> For example: (1, 0, 2) means if the days_of_week >= 1, and minutes_of_the_day >= 0, then the max_fake_player_per_player now is 2.
>>>> 
>>>> Besides, you can add multi rules, the rules are checked from up to down.
>>>> The first rule that matches current time will be used to decide the max_fake_player_per_player.
>>>> 
>>>> You can issue `/player who` to see the owner of the fake-player.
>>>> Only the owner can operates the fake-player. (Op can bypass this limit)
>>>> 
>>>> 
>>>> ```json
>>>> "caps_limit_rule": [[1,0,2]]
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "renew_duration_ms@documentation": "How long should we renew when a player issue command `/player renew`\n\nThe command `/player renew` allows the player to manually renew all of his `fake-player`.\n\nIf a fake-player don't gets renew, then it will expired and get killed.\n\nUse-case: to avoid some long-term alive fake-player.\n"
>>>> ```
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> How long should we renew when a player issue command `/player renew`
>>>> 
>>>> The command `/player renew` allows the player to manually renew all of his `fake-player`.
>>>> 
>>>> If a fake-player don't gets renew, then it will expired and get killed.
>>>> 
>>>> Use-case: to avoid some long-term alive fake-player.
>>>> 
>>>> 
>>>> ```json
>>>> "renew_duration_ms": 43200000
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "transform_name@documentation": "The rule to transform the name of fake-player.\n\nUse-case: add prefix or suffix for fake-player.\n"
>>>> ```
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> The rule to transform the name of fake-player.
>>>> 
>>>> Use-case: add prefix or suffix for fake-player.
>>>> 
>>>> 
>>>> ```json
>>>> "transform_name": "_fake_%name%"
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "use_local_random_skins_for_fake_player@documentation": "Should we use local skin for fake-player?\n\nEnable this can prevent fetching skins from mojang official server each time the fake-player is spawned.\nThis is mainly used in some network siatuation if your network to mojang official server is bad.\n"
>>>> ```
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> Should we use local skin for fake-player?
>>>> 
>>>> Enable this can prevent fetching skins from mojang official server each time the fake-player is spawned.
>>>> This is mainly used in some network siatuation if your network to mojang official server is bad.
>>>> 
>>>> 
>>>> ```json
>>>> "use_local_random_skins_for_fake_player": true
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>> 
>>>> **better_info**
>>>> 
>>>> <table><tr><td>
>>>> Adds nbt query and entity query for carpet command `/info`.\n
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **command_toolbox**
>>> 
>>> <table><tr><td>
>>> This module provies some `simple` commands.\nWe said a `command` is `simple` since its puporse is not big enough to be a standalone `facility`.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **bed**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/bed` command, which teleports the player to his bed.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **extinguish**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/extinguish` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **feed**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/feed` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **fly**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/fly` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **god**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/god` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **hat**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/hat` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **heal**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/heal` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **more**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/more` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **ping**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/ping` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **realname**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/realname` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **repair**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/repair` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **reply**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/reply` command, which replys the recent player who `/msg` you
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **seen**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/seen` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **suicide**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/suicide` command.
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **top**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/top` command.\n
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **send_message**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/sendmessage` command.\n
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **send_broadcast**
>>>> 
>>>> <table><tr><td>
>>>> This module provides `/sendbroadcast` command.\n
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **send_actionbar**
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **for_each**
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **shell**
>>>> 
>>>> ```json
>>>> "enable_warning": "ENABLE THIS MODULE IS POTENTIAL TO HARM YOUR COMPUTER! YOU NEED TO CHANGE THIS FIELD INTO `CONFIRM` TO ENABLE THIS MODULE"
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **tab_list**
>>> 
>>> <table><tr><td>
>>> This module provides tab-list custom.\n
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "update_tick": 20
>>> ```
>>> 
>>> 
>>>> **style**
>>>> 
>>>> ```json
>>>> "header": "<gold>TabList<newline><gold>------%server:online%/%server:max_players%------"
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "footer": "<gold>-----------------<newline>TPS: %server:tps_colored% PING: %player:ping_colored%<newline>Memory: %server:used_ram%/%server:max_ram% MB"
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **kit**
>>> 
>>> ```json
>>> "enable": true
>>> ```
>>> 
>>> 
>> 
> 
