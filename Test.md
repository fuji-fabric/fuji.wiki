> Welcome to fuji-fabric 's offical documentation.
> 
> This page is the `source code` used to generate the default `config.json` file.
> 
> 
> 
> You can press `CTRL + F` keys in your keyboard, and search any `option key` that you want to konw.
> 
> 
> 
> All the text inside `@Documentation` are the documentation text, which describe the following field.
> 
> 
> 
> **common**
> 
>> Common options for fuji, which influce all modules.
>> 
>> 
>> 
>> **quartz**
>> 
>>> Fuji use quartz library as scheduler, all the timer are managed by quartz.
>>> 
>>> You can use quartz language to define when to trigger a job.
>>> 
>>> See: https://www.freeformatter.com/cron-expression-generator-quartz.html
>>> 
>>> 
>>> 
>>> The fuji logger level.
>>> 
>>> Options: OFF/FATAL/ERROR/WARN/INFO/DEBUG/TRACE/ALL
>>> 
>>> 
>>> 
>>> Set to `OFF` to supress all the messages from fuji.
>>> 
>>> Set to `ALL` to display all the messages from fuji.
>>> 
>>> 
>>> 
>>> ```
>>> logger_level = "WARN"
>>> ```
>>> 
>> **backup**
>> 
>>> How many backup should we keep?
>>> 
>>> ```
>>> max_slots = "15"
>>> ```
>>> 
>>> The list of `path resolver` to skip
>>> 
>>> 
>>> 
>>> ```
>>> skip = ["head"]
>>> ```
>>> 
>> **language**
>> 
>>> ```
>>> default_language = "en_us"
>>> ```
>>> 
> **modules**
> 
>> A module means a standalone unit to provide a purpose.
>> 
>> 
>> 
>> All the module can work standalone, you can enable or disable any modules if you like.
>> 
>> 
>> 
>> Some modules can work together to achive more purpose.
>> 
>> e.g. A module can provides some placeholders for other modules to use.
>> 
>> 
>> 
>> The following fields are used to define the structure of the configuration.
>> 
>> Go ahead, scroll the page down, and see more...
>> 
>> 
>> 
>> **resource_world**
>> 
>>> This module adds another 3 worlds called `resource world`: resource_overworld, resource_nether, resource_the_end .
>>> 
>>> 
>>> 
>>> Command: /rw
>>> 
>>> 
>>> 
>>> Use-case: you have 3 permanent-world which is boundary-limited, and you want to provides infinite
>>> 
>>> resource for the newbie players, then you can use `resource world` while keeping the permanent-world.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> **resource_worlds**
>>> 
>>>> What dimension type of resource worlds do you want to add?
>>>> 
>>>> 
>>>> 
>>>> ```
>>>> enable_overworld = "true"
>>>> ```
>>>> 
>>>> ```
>>>> enable_the_nether = "true"
>>>> ```
>>>> 
>>>> ```
>>>> enable_the_end = "true"
>>>> ```
>>>> 
>>> When to auto reset resource worlds
>>> 
>>> ```
>>> auto_reset_cron = "0 0 20 * * ?"
>>> ```
>>> 
>>> The seed for resource worlds: overworld, the_nether and the_end.
>>> 
>>> 
>>> 
>>> You don't need to input this field, since the `seed` field will randomly generated and write every time resource worlds gets reset.
>>> 
>>> 
>>> 
>>> ```
>>> seed = "0"
>>> ```
>>> 
>> **newbie_welcome**
>> 
>>> This module provides some jobs to trigger when a player is the first time to join the server.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> **random_teleport**
>>> 
>>>> Random teleport the newbie player, and set his bed location.
>>>> 
>>>> ```
>>>> max_try_times = "32"
>>>> ```
>>>> 
>>>> ```
>>>> min_distance = "5000"
>>>> ```
>>>> 
>>>> ```
>>>> max_distance = "40000"
>>>> ```
>>>> 
>> **teleport_warmup**
>> 
>>> This module adds a warmup cooldown before player-teleporatation.
>>> 
>>> 
>>> 
>>> The teleportation will be cancelled if:
>>> 
>>> 1. the player runs too far.
>>> 
>>> 2. the player gets damage.
>>> 
>>> 3. the player is in combat.
>>> 
>>> 
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> The second to wait before the teleportation.
>>> 
>>> ```
>>> warmup_second = "3"
>>> ```
>>> 
>>> How far should we cancel the teleportation.
>>> 
>>> ```
>>> interrupt_distance = "1.0"
>>> ```
>>> 
>> **motd**
>> 
>>> This module customs your MOTD in server-list.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> ```
>>> enable_custom_server_icon = "true"
>>> ```
>>> 
>>> Fuji will randomly pick a motd each time the player refresh server list.
>>> 
>>> 
>>> 
>>> ```
>>> list = ["<gradient:#FF66B2:#FFB5CC>Pure Survival %server:version% / Up %server:uptime% ❤ Discord Group XXX</gradient><newline><gradient:#99CCFF:#BBDFFF>%fuji:server_playtime%🔥 %fuji:server_mined%⛏ %fuji:server_placed%🔳 %fuji:server_killed%🗡 %fuji:server_moved%🌍"]
>>> ```
>>> 
>> **command_cooldown**
>> 
>>> This module provides a cooldown before each command the player issued.
>>> 
>>> 
>>> 
>>> Use-case: use this module to avoid some heavy-command abuse
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> Use `regex language` to define issued command cooldown.
>>> 
>>> 
>>> 
>>> For each player, each command has its cooldown.
>>> 
>>> 
>>> 
>>> **command_regex_2_cooldown_ms**
>>> 
>>> ```
>>> command_regex_2_cooldown_ms = {"download\\s*":120000,"rw tp (overworld|the_nether|the_end)":120000,"chunks\\s*":60000}
>>> ```
>>> 
>> **top_chunks**
>> 
>>> This module provides the `/chunks` command, which shows the `top laggy chunks` in the server.
>>> 
>>> 
>>> 
>>> The output is a score list, each score means a chunk, and how laggy the chunk is. (Large score means more laggy)
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> ```
>>> rows = "10"
>>> ```
>>> 
>>> ```
>>> columns = "10"
>>> ```
>>> 
>>> For a chunk, how much the radius used to search `the nearest player` around the chunk.
>>> 
>>> ```
>>> nearest_distance = "128"
>>> ```
>>> 
>>> Should we hide the chunk-position for a laggy-chunk?
>>> 
>>> 
>>> 
>>> Hide chunk location to avoid grief or privacy purpose.
>>> 
>>> 
>>> 
>>> ```
>>> hide_location = "true"
>>> ```
>>> 
>>> The dict to define how laggy a type(entity/entity_block) should be.
>>> 
>>> 
>>> 
>>> For example,
>>> 
>>> `this.put(\entity.minecraft.zombie\, 4);` means there are 15 zombies inside a chunk,
>>> 
>>> then the chunk gets score 15 * 4 = 60
>>> 
>>> 
>>> 
>>> Any other types not inside the dict used the score defined for type `default`
>>> 
>>> 
>>> 
>>> **type2score**
>>> 
>>> ```
>>> type2score = {"entity.minecraft.armor_stand":10,"block.minecraft.jukebox":35,"block.minecraft.beehive":15,"entity.minecraft.falling_block":10,"entity.minecraft.item":10,"block.minecraft.beacon":35,"entity.minecraft.zoglin":8,"entity.minecraft.vindicator":20,"entity.minecraft.villager":25,"entity.minecraft.bee":15,"block.minecraft.mob_spawner":100,"entity.minecraft.endermite":5,"entity.minecraft.chest_boat":5,"block.minecraft.conduit":40,"entity.minecraft.cow":3,"block.minecraft.piston":10,"block.minecraft.comparator":5,"entity.minecraft.creeper":3,"entity.minecraft.item_frame":3,"entity.minecraft.skeleton":2,"entity.minecraft.cat":8,"entity.minecraft.glow_item_frame":3,"entity.minecraft.player":15,"block.minecraft.trapped_chest":2,"entity.minecraft.zombie":4,"block.minecraft.chest":1,"block.minecraft.dispenser":10,"block.minecraft.furnace":3,"entity.minecraft.zombified_piglin":5,"entity.minecraft.ravager":80,"entity.minecraft.panda":5,"entity.minecraft.tnt":70,"entity.minecraft.chicken":3,"entity.minecraft.piglin":2,"entity.minecraft.spider":2,"default":1,"entity.minecraft.evoker":20,"entity.minecraft.enderman":4,"entity.minecraft.boat":5,"block.minecraft.smoker":3,"entity.minecraft.hopper_minecart":20,"block.minecraft.hopper":8,"entity.minecraft.pillager":20,"entity.minecraft.mooshroom":3,"entity.minecraft.zombie_villager":8,"entity.minecraft.wither":55,"block.minecraft.daylight_detector":25,"block.minecraft.blast_furnace":4,"entity.minecraft.guardian":6,"block.minecraft.dropper":10,"entity.minecraft.drowned":2,"entity.minecraft.sheep":5,"block.minecraft.barrel":1,"entity.minecraft.vex":20,"entity.minecraft.experience_orb":3,"entity.minecraft.wolf":8}
>>> ```
>>> 
>> **chat**
>> 
>>> This module provides chat custom. (You might also want to enable `placeholder module`)
>>> 
>>> 
>>> 
>>> Command: /chat
>>> 
>>> 
>>> 
>>> Feature:
>>> 
>>> - You can create your own `regex transformaer` to repalce the input message.
>>> 
>>> - You can insert any `placeholder` like `%world:name%` in the chat message. (See more placeholders in: https://placeholders.pb4.eu/user/default-placeholders/)
>>> 
>>> - You can insert player's prefix and suffix. Just insert `fuji:player_prefix` and `fuji:player_suffix`.
>>> 
>>>  > Requires `luckperms` installed. See also: https://luckperms.net/wiki/Prefixes,-Suffixes-&-Meta
>>> 
>>>  > After you installed `luckperms` mod, just issue `/lp group default meta setprefix <yellow>[awesome]` to assign prefix.
>>> 
>>>  > Don't forget to change the format of `Chat module`, and issue `/fuji reload`
>>> 
>>> - You can insert `item`, `inv` and `ender` to display your `item in your hand`, `your inventory` and `your enderchest`
>>> 
>>> - You can insert `Steve` to mention another player named `Steve`.
>>> 
>>> - You can insert `pos` to show the position.
>>> 
>>> - You can use `markdown language` to define simple format.
>>> 
>>> - You can use `mini-message language` to define complex format.
>>> 
>>>  > See: https://docs.advntr.dev/minimessage/format.html
>>> 
>>>  > See: https://placeholders.pb4.eu/user/quicktext
>>> 
>>> Placeholder:
>>> 
>>> - %fuji:item%
>>> 
>>> - %fuji:inv%
>>> 
>>> - %fuji:ender%
>>> 
>>> - %fuji:pos%
>>> 
>>> - %fuji:date%
>>> 
>>> - %fuji:player_prefix%
>>> 
>>> - %fuji:player_suffix%
>>> 
>>> 
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> The server chat format for all players.
>>> 
>>> 
>>> 
>>> ```
>>> format = "<#B1B2FF>[%fuji:player_playtime%🔥 %fuji:player_mined%⛏ %fuji:player_placed%🔳 %fuji:player_killed%🗡 %fuji:player_moved%🌍]<reset> <<dark_green><click:suggest_command:'/msg %player:name% '><hover:show_text:'Time: %fuji:date%<newline><italic>Click to Message'>%player:displayname_visual%</hover></click></dark_green>> %message%"
>>> ```
>>> 
>>> **mention_player**
>>> 
>>>> If you insert `Steve` in chat message, then the player named `Steve` will get audio mention.
>>>> 
>>>> 
>>>> 
>>>> ```
>>>> sound = "entity.experience_orb.pickup"
>>>> ```
>>>> 
>>>> ```
>>>> volume = "100.0"
>>>> ```
>>>> 
>>>> ```
>>>> pitch = "1.0"
>>>> ```
>>>> 
>>>> ```
>>>> repeat_count = "3"
>>>> ```
>>>> 
>>>> ```
>>>> interval_ms = "1000"
>>>> ```
>>>> 
>>> **history**
>>> 
>>>> New joined players can see the historical chat messages.
>>>> 
>>>> 
>>>> 
>>>> How many chat components should we save, so that we can send for a new-join player.
>>>> 
>>>> ```
>>>> cache_size = "50"
>>>> ```
>>>> 
>>> **display**
>>> 
>>>> You can insert `item`, `inv` and `ender` in message to display something with other players.
>>>> 
>>>> 
>>>> 
>>>> For each display data, how long should we save in the memory.
>>>> 
>>>> Note that if a player shares its inventory items, then fuji will save a copy of his inventory data in the memory.
>>>> 
>>>> 
>>>> 
>>>> ```
>>>> expiration_duration_s = "3600"
>>>> ```
>>>> 
>>> **pattern**
>>> 
>>>> ```
>>>> list = [{"regex":"^BV(\\w{10})","replacement":"<underline><blue><hover:show_text:'$1'><click:open_url:'https://www.bilibili.com/video/BV$1'>bilibili $1</click></hover></blue></underline>"},{"regex":"(?<=^|\\s)item(?=\\s|$)","replacement":"%fuji:item%"},{"regex":"(?<=^|\\s)inv(?=\\s|$)","replacement":"%fuji:inv%"},{"regex":"(?<=^|\\s)ender(?=\\s|$)","replacement":"%fuji:ender%"},{"regex":"(?<=^|\\s)pos(?=\\s|$)","replacement":"%fuji:pos%"},{"regex":"((https?)://[^\\s/$.?#].\\S*)","replacement":"<underline><blue><hover:show_text:'$1'><click:open_url:'$1'>$1</click></hover></blue></underline>"}]
>>>> ```
>>>> 
>> **skin**
>> 
>>> This module provides player skin management.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> The `default skin` used for player who has no skin set.
>>> 
>>> **default_skin**
>>> 
>>> Random skin for fake-player, if you enable the local skin for fake-player. See: FakePlayerManagerModule
>>> 
>>> ```
>>> random_skins = [{"name":"textures","value":"eyJ0aW1lc3RhbXAiOjE1ODYzMjc4ODA1NjYsInByb2ZpbGVJZCI6ImI3MzY3YzA2MjYxYzRlYjBiN2Y3OGY3YzUxNzBiNzQ4IiwicHJvZmlsZU5hbWUiOiJFbXB0eUlyb255Iiwic2lnbmF0dXJlUmVxdWlyZWQiOnRydWUsInRleHR1cmVzIjp7IlNLSU4iOnsidXJsIjoiaHR0cDovL3RleHR1cmVzLm1pbmVjcmFmdC5uZXQvdGV4dHVyZS84NWZmZjI1ZDY2NzIwNmYyZTQ2ZDQ0MmNmMzU4YjNmMWVjMzYxMzgzOTE3NTFiYTZlZGY5NjVmZmM4M2I4NjAzIiwibWV0YWRhdGEiOnsibW9kZWwiOiJzbGltIn19fX0=","signature":"PoUf4TsNx6SVHTWZJ6Iwk3acWyiDk84VeKBVcOeqimaSBAGYKfeuXRTFV8c9IBE9cjsRAVaTGC/mwRfHlcD/rmxeDDOkhsFVidr8UL+91afIO8d+EnyoBghmnbZonqpcjCv+nkxQ5SP93qTDelD3jd8xF1FAU97BBvrx0yK+QNn5rPg2RUGGoUZUg75KlEJds1dNftpHc8IyAHz/FQIywlkohu26ghOqFStjok4WPHD3ok0z7Kwcjk7u58PYf67TkEGnGbmxTUDlNbLmxUqjxCr4NshS+e3y3jRfJN0nP82dbYh/NP2Fx8m7pSMsQtm/Ta2MN7JC0Pm2yvZB/APNoNHVSZZ2SOITbPF/yAkIdHrk+ieCKqDbeuc8TFs2n+6FktYdwPXcqrK266CzlSTPycVZQeyrgrOI+fqU1HwCz+MgdlcsAdAoyuFlFPaVqDesI46YPsSJzA3C3CNhjvuebOn357U9Po82eSFAPYbtBPVNjiNgiqn5l+1x8ZVHImwpGv/toa5/fUyfMmlxijwG/C9gQ4mE+buutMn9nfE1y/AisU/2DWeFBESw3eRAICcmVVi875N8kT+Wja8WsbpDCw+pV2wZC3x3nEdOceAdXtDEb0oy3bQPW3TSZ+Wnp68qwSxjI/aDosqVuyyqqlm+w/irUmNHGL+t7g/kD932g0Q="},{"name":"textures","value":"ewogICJ0aW1lc3RhbXAiIDogMTYyMDIyMDc4MTQyNCwKICAicHJvZmlsZUlkIiA6ICJiYjdjY2E3MTA0MzQ0NDEyOGQzMDg5ZTEzYmRmYWI1OSIsCiAgInByb2ZpbGVOYW1lIiA6ICJsYXVyZW5jaW8zMDMiLAogICJzaWduYXR1cmVSZXF1aXJlZCIgOiB0cnVlLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZjVmMTcyMGM3ODBhNzk1OGI0MWYxNTNlNTA2OWRiNjg2MWJkMjgxYmU0MzJlN2JjNzk0MTE0YTdmNGVjNTJmZCIsCiAgICAgICJtZXRhZGF0YSIgOiB7CiAgICAgICAgIm1vZGVsIiA6ICJzbGltIgogICAgICB9CiAgICB9CiAgfQp9","signature":"olnQih89nZxKFe0UzWiXU8+wlndGBClUqXxAabwEm6j15SZH9ue7Xd2OM2kRKBiHoqbT+2TSg4xG7cBeAeapVN4vpRP5NPujERl/JI41jYNhMb+DmskreS59fh0QfZPAxOpj/rmmAJVfNN1QblxRM3wlMGaEgS5TH9HfeehgLrBaaDM8/JAgnas4Yh6L0uRoNebjXHrhqgguVBMF3xsWpvpAPCzQCYX2vjCCF3WtOEy7EEUF4u5Lo4teQhr9yfnYGBc/ktE4I0MByqTaKrLqvF45n4jOShPP0RcmLh9JpOXyrScRuaUDhQ8bd8xhkWEb94HMzwznvDLNh1/nbNybCMb5GydYf51hJVfqjU5TMWID71F8FTTBJrCZDBRESFIP+QZ3czYP+urgzmfLgDmcoPIukMaHWLU6qFpTF0QazAgF4u5Fe4J6QEZSyZz0B2kqQG3vN1dXxLgHItjQbEeceChNYNjuZFOTleXzpYkg5/4Zqy6Oek3bMscTYY7IPBV56WiO8eGw5JYMfyDeM3iyh4ZxLEC3HDRtOTBHo7WxWPR/AUOU9HP9CdmKQbGThGAUuqlqRJzbg5XNRvKIcnngI329VZV5RmAnt+G5Vfy6uqBagpMQZ3720PXPG6H5q4SBuXmHt1ccKgJvQv9lTh20EymuIALTnCodr8qDbnRfdrI="},{"name":"textures","value":"ewogICJ0aW1lc3RhbXAiIDogMTYzODY4MjMwMjQ3MSwKICAicHJvZmlsZUlkIiA6ICI0ZjU2ZTg2ODk2OGU0ZWEwYmNjM2M2NzRlNzQ3ODdjOCIsCiAgInByb2ZpbGVOYW1lIiA6ICJDVUNGTDE1IiwKICAic2lnbmF0dXJlUmVxdWlyZWQiIDogdHJ1ZSwKICAidGV4dHVyZXMiIDogewogICAgIlNLSU4iIDogewogICAgICAidXJsIiA6ICJodHRwOi8vdGV4dHVyZXMubWluZWNyYWZ0Lm5ldC90ZXh0dXJlLzE0YjRlODI2OTJiOWRjYmY2YzEyOTJkNjJiNzMxN2MxMjRjNGMzOTQ2Y2FiMjFlY2E4NDJiNDJlNzBmMGMwMjIiLAogICAgICAibWV0YWRhdGEiIDogewogICAgICAgICJtb2RlbCIgOiAic2xpbSIKICAgICAgfQogICAgfQogIH0KfQ==","signature":"renIrkVFQUor3+5AeDYOcGtUnUpdk9/i5ANWFGCBTSVZjeKQ/t5xDEe9kqwsWawR/55N2+1Db2c7lIpHpJ4cGqtG7BzTm+TZNUgSOu0rG27DwxheiuGbYSMm/lQSiNi7FvRlhLXuxsYZ0nHhXKoeG4xW5PXaE/zjXeXR1hffnfR/ROanmK/m2nIbkfPo59wjc+ZTF3nxhX+tGay+7dy/Y6xqhyZ4ZnM1a9+z8hC8ERgXzUUczfhRaDPQcv9dEdpyQhlfJyEV6r6NBSpBVVNaZ2bGs+VyxrRVtr/nXigps1KtFXH3j+gBiNYJWu7LpDS+1DTezlP9qkbDUPSKuO1O913GDRdJxdcVn7HGYD3W6yGB0r6sDBvb7RYESMzafRIFbBjhJrJFi3/aQjxTuFSc66bUkDqNBGYQcXyUXP1wEuB22mwQABv2OZiFdXMMRDniSZvPsxoriDdAS+umHcrAgTApu13xLyJJa8tFBD9rpGxDDoUbnNJdzZSpjrgfu38Kgpa3pW45HY21eSOubQNdz7qBTBmQwVViuVoAqH9mM/HqeIrGzwdRJaOH3GsZRofr4zh9HVc+5o02W72d39BskA56ae8zjGza9sF1jhkgiaW1NH/zuu7LnfujjvvMcczrddv8P1r7yqsIwUrP0ObB+ylsCsrb6mAV5uqXuklS7e4="},{"name":"textures","value":"ewogICJ0aW1lc3RhbXAiIDogMTY0Nzg5MjUwMzUyMywKICAicHJvZmlsZUlkIiA6ICIxN2Q0ODA1ZDRmMTA0YTA5OWRiYzJmNzYzMDNjYmRkZiIsCiAgInByb2ZpbGVOYW1lIiA6ICJnaWZ0bWV0b25uZXMiLAogICJzaWduYXR1cmVSZXF1aXJlZCIgOiB0cnVlLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNmQ4MDU0OWEyNTJjYzI4ODJhNDUxMDc4NTUxMTNhMTg0NzJlNmI1YTVjNjE2YjI4NTc2Yjk4MjVjNDUzZGMzZSIsCiAgICAgICJtZXRhZGF0YSIgOiB7CiAgICAgICAgIm1vZGVsIiA6ICJzbGltIgogICAgICB9CiAgICB9CiAgfQp9","signature":"LtRvG/OteephxnjkSQfrdfbDUWUhoG1p4L2pIit1e7KF0UV/5BjgzfQUt+MXRrmJTGQVoJCZzHt+VFHT9UL1ptguabvM6sbBWaVmg7RPo1KKBYkmai+dP5ceCXPA2StVogKN+JjRwNF6Paw850IVha6h90It2VRk43/IbMzdSyTnMIH92WLb93BvENYX00yRCJY/m48tYECibH6FtX6vgqK6UgOgNVqW0g6Otuwx2Z4Pi0xUHn6i9gCayPrWSg6Y7cVQ5pM49t1A9tfN+Kt4J+sB63Ez0LSws3y/5MP/8sFUBQXKaZYpATK5dmBohZao9wroX9Ni9sADzPcGF3XAcHXZjRr2Qk6Y0AsukuAlXMPlDWFGxnVK+jElwcGEsx8g8cK5iufAuDAQLQSUJ6vgBUE8DndEfL+l8LpebRlgMT4kZIn75ZbhY4BU2zvs/fUp3mPhQjjkrTMqwofDFj6YxnZksUi+qwEIcRc3ysoFl6phMN5n2mRV6616l6DTSh6y7Vd6tT4s6UsfWlFUwC0gdaPrU0CSX96Afk+BSVceh6qxs0IJVBn1bBe0uDTwK1a3yUOMXvjosG0L8jzpNY7sGE6ybwHUxPMaNIilqvnhO2NdSgsNHVLlYHzh0jUMs5ap4U+9fAEYYr0OpkqgZ7l6aQeV4ME96RrGqZmEkxJPjas="},{"name":"textures","value":"eyJ0aW1lc3RhbXAiOjE1ODc4MDcxMTkyNzEsInByb2ZpbGVJZCI6IjIzZjFhNTlmNDY5YjQzZGRiZGI1MzdiZmVjMTA0NzFmIiwicHJvZmlsZU5hbWUiOiIyODA3Iiwic2lnbmF0dXJlUmVxdWlyZWQiOnRydWUsInRleHR1cmVzIjp7IlNLSU4iOnsidXJsIjoiaHR0cDovL3RleHR1cmVzLm1pbmVjcmFmdC5uZXQvdGV4dHVyZS9iMjI4MTk0OWZlZDc2M2Q3OWYwODZiNGU4MjE0ZGVjNTdiZDM4NzgzODhkOTJmYWQ4NmRjMzQxNzE2MWNkYjJkIiwibWV0YWRhdGEiOnsibW9kZWwiOiJzbGltIn19fX0=","signature":"N/b/lSK6Y3Wqm4lTj47YHbec9yVAj7XmDjfWhVAa033UNA30U8o+2pTY0aVDAzFut624iC3xjqMzBlXt7SczsT0w8EV+MnW51V6aPlanj5SQ6zVwB20TdhhAzBNvIQbvo4x4BL99ZpyBJMBRcCVEehjaD3rgshBxH6t2z7WzzYM1cij/5egedjhm8ek8DMdYYakN6DWIOWDv05VQSiWRMhitSI2sqJMTYKaJcLph7/56Ke5zRNtA2mwEcdB+GnDPkeEINzx3A0WG/vOS3iYL8L4T5Dv1GzBlq9s10R1K4Ks5TQLhVJ4Rp2S4COLvvWsgREHQVf6NEIOG2ww4wqTi/xmHni2d6TM9K+vtLSBE7umEvLeOzp8oqbQvtD1ipa0iatR8lEXU1bcGITtwZi+i+zLeOIfx2592XevcOGwTuvhBBM53rN5suLnpcGFIT5TuOQrFinT1+vXoE2D/UkDll8nvtGzJyqFgSSFDrvf0e6ZkbFlIQRoJGkfhnDLON2aEycOe9EcD+NiLDXQc9++j+3Kl5QFyze3xd21+ConIZRGDXKqvoEhfp1ovR7ND76IVOAoGMcDT4N+n+NWdXIilipux3gQ5UZkALw1ocFzhEZY9pCYw9e7XGQRh27N/RYns+sSI1qXbtBbl0FCl7X5efvsJLWId0JuEag5f5RAYYYo="}]
>>> ```
>>> 
>> **back**
>> 
>>> This module provides `/back` command.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> If the player's teleportation destination is close enough, we ignore this telepotation.
>>> 
>>> ```
>>> ignore_distance = "32.0"
>>> ```
>>> 
>> **tpa**
>> 
>>> This module provides `/tpa`, `/tpahere`, `/tpaacept` and `/tpadeny` commands.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> Tpa request expiration duration. unit is second
>>> 
>>> ```
>>> timeout = "300"
>>> ```
>>> 
>> **works**
>> 
>>> This module provides `/works` command.
>>> 
>>> 
>>> 
>>> A `work` means a project (a building, a red-stone device ...) that crafted by a player.
>>> 
>>> 
>>> 
>>> All `work` types:
>>> 
>>> 1. Non-production work: the project don't produce any resource (e.g. bone, string, coal).
>>> 
>>> 2. Production work: the project produce some resource.
>>> 
>>>    For a production-work, fuji provides the `production sample` to count the `hopper` and `minecart-hopper`
>>> 
>>> 
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> For a production-work, how long should we sample it ?
>>> 
>>> ```
>>> sample_time_ms = "3600000"
>>> ```
>>> 
>>> For a production-work, how large the radius should we considered as the work's production
>>> 
>>> ```
>>> sample_distance_limit = "512"
>>> ```
>>> 
>>> For a production-work, we only display the topN output items
>>> 
>>> ```
>>> sample_counter_top_n = "20"
>>> ```
>>> 
>> **world_downloader**
>> 
>>> This module provides `/download` command.
>>> 
>>> 
>>> 
>>> This command allows to downlaod nearby chunks around a player.
>>> 
>>> 
>>> 
>>> Use-case: if a player wants to download his buildings, or just want to download the redstone-structure
>>> 
>>> so that he can debug in his single-player world.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> The url format used to broadcast
>>> 
>>> ```
>>> url_format = "http://example.com:%port%%path%"
>>> ```
>>> 
>>> ```
>>> port = "22222"
>>> ```
>>> 
>>> Max download speed limit for each connection.
>>> 
>>> ```
>>> bytes_per_second_limit = "128000"
>>> ```
>>> 
>>> Max download request allowed in the memory at the same time.
>>> 
>>> ```
>>> context_cache_size = "5"
>>> ```
>>> 
>> **deathlog**
>> 
>>> This module provides `/deathlog` command.
>>> 
>>> 
>>> 
>>> Log player's inventory when he die, so that we can restore his inventory later.
>>> 
>>> 
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **placeholder**
>> 
>>> This module provides some extra `placeholder`.
>>> 
>>> Extra placeholder:
>>> 
>>> - %fuji:player_mined%
>>> 
>>> - %fuji:server_mined%
>>> 
>>> - %fuji:player_placed%
>>> 
>>> - %fuji:server_placed%
>>> 
>>> - %fuji:player_killed%
>>> 
>>> - %fuji:server_killed%
>>> 
>>> - %fuji:player_moved%
>>> 
>>> - %fuji:server_moved%
>>> 
>>> - %fuji:player_playtime%
>>> 
>>> - %fuji:server_playtime%
>>> 
>>> 
>>> 
>>> You can also use [the default available placeholders](https://placeholders.pb4.eu/user/default-placeholders/)
>>> 
>>> in anywhere. (Yeah, you can use `placeholder` in the `en_us.json` language file, it works)
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **multi_obsidian_platform**
>> 
>>> In vanilla minecraft, each `ender-portal` links to `the only one obsidian platform`.
>>> 
>>> This module makes each `ender-portal` links to its own `obsidian platform`.
>>> 
>>> 
>>> 
>>> makes every EnderPortal generate its own Obsidian Platform (Up to 128 in survival-mode.
>>> 
>>> You can even use creative-mode to build more Ender Portal and more ObsidianPlatform.
>>> 
>>> 
>>> 
>>> Please note that: all the obsidian-platform are vanilla-respect, which means they have the same chunk-layout and the same behaviour as vanilla obsidian-platform which locates in (100,50,0))
>>> 
>>> 
>>> 
>>> Use-case: you want more `obsidian platform` for your redstone-struture.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> The coordination-convertion factor between overworld and the_end.
>>> 
>>> In vanilla minecraft, the factor between overworld and the_nether is 8.
>>> 
>>> ```
>>> factor = "4.0"
>>> ```
>>> 
>> **op_protect**
>> 
>>> auto deop an op-player when he leaves the server.
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **pvp**
>> 
>>> This module provides `/pvp` command.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **whitelist**
>> 
>>> for offline whitelist, this makes whitelist ONLY compare the username and ignore UUID!
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **command_permission**
>> 
>>> See [permission](https://github.com/sakurawald/fuji-fabric/wiki/Permission)
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **head**
>> 
>>> This module provides `/head` command, so that players can buy custom-head.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **profiler**
>> 
>>> Enable this module requires `spark` mod installed.
>>> 
>>> 
>>> 
>>> This module provides `/profiler` command to show server health status (including os, vm, cpu, ram, tps, mspt and gc)
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **command_spy**
>> 
>>> log command issue into the console.
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **scheduler**
>> 
>>> This module provides scheduler for auto-run jobs, and `/schudler_trigger` command.
>>> 
>>> 
>>> 
>>> You can add schedule jobs by cron expression, set the random command-list to be executed.
>>> 
>>> 
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **config**
>> 
>>> This module provides `/fuji reload` command, so that you can reload modules in game.
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **test**
>> 
>>> This module provides some test commands for development.
>>> 
>>> This module only works in development-environment.
>>> 
>>> If you enable this module in a production-environment, then nothing will happen.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **language**
>> 
>>> This module provides multi-language support for your players.
>>> 
>>> 
>>> 
>>> Disable this module: all the players use the `default_language`
>>> 
>>> 
>>> 
>>> Enable this module: will try to respect the player's client-side language, if the server-side supports its
>>> 
>>> language
>>> 
>>> 
>>> 
>>> 
>>> 
>>> Feature:
>>> 
>>> - Respect the player's client-side language-setting.
>>> 
>>> - If the player's client-side language-setting is not supported, then use the default language.
>>> 
>>> - Lazy-load support, which means if a language is not required, then it will not be loaded.
>>> 
>>> - Dynamic-reload support, you need to enable `ConfigModule` to use reload command.
>>> 
>>> 
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **afk**
>> 
>>> This module provides afk detection.
>>> 
>>> 
>>> 
>>> If a player is idle long enough, he will be marked as afk state.
>>> 
>>> A afk player will display in `tab list`.
>>> 
>>> 
>>> 
>>> A player can issue `/afk` command to afk manually.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> The tab-name format when a player is afk
>>> 
>>> ```
>>> format = "<gray>[AFK] <reset>%player:name_visual%"
>>> ```
>>> 
>>> The afk checker is a timer to check and mark the player's recently active time.
>>> 
>>> **afk_checker**
>>> 
>>>> The cron to define how the afk_checker is triggered.
>>>> 
>>>> ```
>>>> cron = "0 0/5 * ? * *"
>>>> ```
>>>> 
>>>> Should we kick a player if he is afk ?
>>>> 
>>>> ```
>>>> kick_player = "false"
>>>> ```
>>>> 
>> **command_interactive**
>> 
>>> This module allows you to write commands in `sign block`.
>>> 
>>> 
>>> 
>>> Example 1
>>> 
>>> 
>>> 
>>> ```
>>> 
>>> /say hi %player:name%
>>> 
>>> line 2 empty
>>> 
>>> line 3 empty
>>> 
>>> line 4 epmty
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> Example 2
>>> 
>>> 
>>> 
>>> ```
>>> 
>>> prefix /say first
>>> 
>>> /say the second
>>> 
>>> /say hi %player:name%
>>> 
>>> /say the last command
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> Example 3
>>> 
>>> ```
>>> 
>>> prefix /say this is
>>> 
>>> the first /say and the
>>> 
>>> second
>>> 
>>> line 4 empty
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> 
>>> 
>>> - You need to press `shift + right click` to edit an `interactive sign`
>>> 
>>> - The command is executed as `the player in the console`. (Not executed as the console)
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **home**
>> 
>>> This module provides `/home` command.
>>> 
>>> 
>>> 
>>> Meta:
>>> 
>>> - Integer `fuji.home.home_limit` # The home number per player limit.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **system_message**
>> 
>>> This module allows you to custom every system-message defined by mojang in `./assets/minecraft/lang/en_us.json`
>>> 
>>> 
>>> 
>>> The mojang offical en_us.json file may looks like: [en_us.json for minecraft 1.21](https://github.com/sakurawald/fuji-fabric/blob/dev/.github/files/en_us.json)
>>> 
>>> 
>>> 
>>> The system messages including:
>>> 
>>> - Player join and leave server message
>>> 
>>> - Player advancement message
>>> 
>>> - Player death message
>>> 
>>> - Player command feedback
>>> 
>>> - Player white-list message
>>> 
>>> - ... (and 7000+ other system messages)
>>> 
>>> 
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> The language keys to hijack.
>>> 
>>> **key2value**
>>> 
>>> ```
>>> key2value = {"multiplayer.player.joined":"<rainbow>+ %s","multiplayer.disconnect.not_whitelisted":"<rainbow>Please apply a whitelist first!","death.attack.explosion.player":"<rainbow>%1$s booooooom because of %2$s","commands.seed.success":"<rainbow> Seeeeeeeeeeed: %s"}
>>> ```
>>> 
>> **sit**
>> 
>>> This module provides `/sit` command, and the ability to sit by right-click any chair.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> ```
>>> allow_right_click_sit = "true"
>>> ```
>>> 
>>> ```
>>> max_distance_to_sit = "-1"
>>> ```
>>> 
>>> ```
>>> must_be_stairs = "true"
>>> ```
>>> 
>>> ```
>>> required_empty_hand = "false"
>>> ```
>>> 
>>> ```
>>> allow_sneaking = "false"
>>> ```
>>> 
>>> ```
>>> no_opaque_block_above = "false"
>>> ```
>>> 
>> **command_alias**
>> 
>>> This module provides command alias.
>>> 
>>> 
>>> 
>>> An alias means we redirect a command-node into another command-node.
>>> 
>>> The requirement of comamnd-node is extended.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> ```
>>> alias = [{"from":["r"],"to":["reply"]},{"from":["i","want","to","modify","chat"],"to":["chat","format"]}]
>>> ```
>>> 
>> **command_rewrite**
>> 
>>> This module provides command rewrite, so that you can use `regex language` to rewrite the `command line` a player issued.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> ```
>>> rules = [{"from":"home","to":"home tp default"}]
>>> ```
>>> 
>> **world**
>> 
>>> This module provides `/world` command, which teleport the player to target dimension.
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **multiplier**
>> 
>>> This module provides some `numeric multiplier`.
>>> 
>>> 
>>> 
>>> Supported `numeric types`:
>>> 
>>> - `damage`: damage to plaer
>>> 
>>> - `experience`: experience a player gained
>>> 
>>> 
>>> 
>>> Example 1
>>> 
>>> 
>>> 
>>> If you want to `doubled` the damage from zombie to a player.
>>> 
>>> You can set a meta by: `/lp group default meta set fuji.multiplier.damage.minecraft:zombie 2`
>>> 
>>> 
>>> 
>>> Example 2
>>> 
>>> 
>>> 
>>> If you want to cancel fall damage for all players. You can use `damage multiplier`.
>>> 
>>> You can set a meta by: `/lp group default meta set fuji.multiplier.damage.minecraft:fall 0`
>>> 
>>> 
>>> 
>>> Example 3
>>> 
>>> 
>>> 
>>> If you want to `doubled` all the damages to a player.
>>> 
>>> You can set a meta by: `/lp group default meta set fuji.multiplier.damage.all 2`
>>> 
>>> 
>>> 
>>> Example 4
>>> 
>>> 
>>> 
>>> If you want to `doubled` all the experience a player gained.
>>> 
>>> You can set a meta by: `/lp group default meta set fuji.multiplier.experience.all 2`
>>> 
>>> 
>>> 
>>> Example 5
>>> 
>>> 
>>> 
>>> If you want to `half` all the damages to a player.
>>> 
>>> You can set a meta by: `/lp group default meta set fuji.multiplier.damage.all 0.5`
>>> 
>>> 
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **command_warmup**
>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> **regex2ms**
>>> 
>>> ```
>>> regex2ms = {"back":3000}
>>> ```
>>> 
>> **disabler**
>> 
>>> This module provides `disabler` to disable checkers in `vaniila minecraft`.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> **chat_speed_disabler**
>>> 
>>>> This module bypass \Kicked for spamming\
>>>> 
>>>> 
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **move_speed_disabler**
>>> 
>>>> Disable `moved too quickly` and `vehicle too quickly` check
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **max_player_disabler**
>>> 
>>>> Bypass the max players limit of the server.
>>>> 
>>>> 
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>> **anti_build**
>> 
>>> This module provides anti-build purpose.
>>> 
>>> 
>>> 
>>> Use-case: ban some item/block/entity
>>> 
>>> 
>>> 
>>> Anti types:
>>> 
>>> - break_block
>>> 
>>> - place_block
>>> 
>>> - interact_item
>>> 
>>> - interact_block
>>> 
>>> - interact_entity
>>> 
>>> 
>>> 
>>> For example, let's say you want to ban TNT:
>>> 
>>> 1. add `minecraft:tnt` into `place_block` list
>>> 
>>> 
>>> 
>>> And it's done.
>>> 
>>> 
>>> 
>>> Use `/lp user <player> permission set fuji.anti_build.place_block.bypass.minecraft:tnt` to
>>> 
>>> allow a player place the tnt.
>>> 
>>> 
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> **anti**
>>> 
>>>> **break_block**
>>>> 
>>>>> **id**
>>>>> 
>>>> **place_block**
>>>> 
>>>>> **id**
>>>>> 
>>>> **interact_item**
>>>> 
>>>>> **id**
>>>>> 
>>>> **interact_block**
>>>> 
>>>>> **id**
>>>>> 
>>>> **interact_entity**
>>>> 
>>>>> **id**
>>>>> 
>> **nickname**
>> 
>>> This module provides `/nickname` command.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>> **color**
>> 
>>> This module provides colorize for: sign, anvil
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> **sign**
>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **anvil**
>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>> **functional**
>> 
>>> This module provides commands to open `remote functional blocks` (e.g. workbench, enderchest...)
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> **workbench**
>>> 
>>>> This module provides `/workbench` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **enchantment**
>>> 
>>>> This module provides `/enchantment` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>>> Should we override the power of proviers for the opened enchant table?
>>>> 
>>>> **override_power**
>>>> 
>>>>> ```
>>>>> enable = "true"
>>>>> ```
>>>>> 
>>>>> How many power providers for the opened enchant table.
>>>>> 
>>>>> For a max level of enchant table, it requires 15 power providers.
>>>>> 
>>>>> ```
>>>>> power_provider_amount = "15"
>>>>> ```
>>>>> 
>>> **grindstone**
>>> 
>>>> This module provides `/grindstone` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **stonecutter**
>>> 
>>>> This module provides `/stonecutter` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **anvil**
>>> 
>>>> This module provides `/anvil` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **cartography**
>>> 
>>>> This module provides `/cartography` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **enderchest**
>>> 
>>>> This module provides `/enderchest` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **smithing**
>>> 
>>>> This module provides `/smithing` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **loom**
>>> 
>>>> This module provides `/loom` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>> **carpet**
>> 
>>> This module provides some purpose about `carpet-fabric` mod.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> **fake_player_manager**
>>> 
>>>> Enable this module requires `carpet-fabric` mod installed.
>>>> 
>>>> 
>>>> 
>>>> This module provides some management for `fake-player` and `/player` command.
>>>> 
>>>> 
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>>> How many fake-player can each player spawn (in different time)?
>>>> 
>>>> 
>>>> 
>>>> The tuple means (day_of_week, minutes_of_the_day, max_fake_player_per_player).
>>>> 
>>>> The range of day_of_week is [1,7].
>>>> 
>>>> The range of minutes_of_the_day is [0, 1440].
>>>> 
>>>> 
>>>> 
>>>> For example: (1, 0, 2) means if the days_of_week >= 1, and minutes_of_the_day >= 0, then the max_fake_player_per_player now is 2.
>>>> 
>>>> 
>>>> 
>>>> Besides, you can add multi rules, the rules are checked from up to down.
>>>> 
>>>> The first rule that matches current time will be used to decide the max_fake_player_per_player.
>>>> 
>>>> 
>>>> 
>>>> You can issue `/player who` to see the owner of the fake-player.
>>>> 
>>>> Only the owner can operates the fake-player. (Op can bypass this limit)
>>>> 
>>>> 
>>>> 
>>>> 
>>>> 
>>>> ```
>>>> caps_limit_rule = [[1,0,2]]
>>>> ```
>>>> 
>>>> How long should we renew when a player issue command `/player renew`
>>>> 
>>>> 
>>>> 
>>>> The command `/player renew` allows the player to manually renew all of his `fake-player`.
>>>> 
>>>> 
>>>> 
>>>> If a fake-player don't gets renew, then it will expired and get killed.
>>>> 
>>>> 
>>>> 
>>>> Use-case: to avoid some long-term alive fake-player.
>>>> 
>>>> 
>>>> 
>>>> ```
>>>> renew_duration_ms = "43200000"
>>>> ```
>>>> 
>>>> The rule to transform the name of fake-player.
>>>> 
>>>> 
>>>> 
>>>> Use-case: add prefix or suffix for fake-player.
>>>> 
>>>> 
>>>> 
>>>> ```
>>>> transform_name = "_fake_%name%"
>>>> ```
>>>> 
>>>> Should we use local skin for fake-player?
>>>> 
>>>> 
>>>> 
>>>> Enable this can prevent fetching skins from mojang official server each time the fake-player is spawned.
>>>> 
>>>> This is mainly used in some network siatuation if your network to mojang official server is bad.
>>>> 
>>>> 
>>>> 
>>>> ```
>>>> use_local_random_skins_for_fake_player = "true"
>>>> ```
>>>> 
>>> **better_info**
>>> 
>>>> Adds nbt query and entity query for carpet command `/info`.
>>>> 
>>>> 
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>> **command_toolbox**
>> 
>>> This module provies some `simple` commands.
>>> 
>>> We said a `command` is `simple` since its puporse is not big enough to be a standalone `facility`.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> **bed**
>>> 
>>>> This module provides `/bed` command, which teleports the player to his bed.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **extinguish**
>>> 
>>>> This module provides `/extinguish` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **feed**
>>> 
>>>> This module provides `/feed` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **fly**
>>> 
>>>> This module provides `/fly` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **god**
>>> 
>>>> This module provides `/god` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **hat**
>>> 
>>>> This module provides `/hat` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **heal**
>>> 
>>>> This module provides `/heal` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **more**
>>> 
>>>> This module provides `/more` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **ping**
>>> 
>>>> This module provides `/ping` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **realname**
>>> 
>>>> This module provides `/realname` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **repair**
>>> 
>>>> This module provides `/repair` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **reply**
>>> 
>>>> This module provides `/reply` command, which replys the recent player who `/msg` you
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **seen**
>>> 
>>>> This module provides `/seen` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **suicide**
>>> 
>>>> This module provides `/suicide` command.
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **top**
>>> 
>>>> This module provides `/top` command.
>>>> 
>>>> 
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **send_message**
>>> 
>>>> This module provides `/sendmessage` command.
>>>> 
>>>> 
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **send_broadcast**
>>> 
>>>> This module provides `/sendbroadcast` command.
>>>> 
>>>> 
>>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **send_actionbar**
>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **for_each**
>>> 
>>>> ```
>>>> enable = "true"
>>>> ```
>>>> 
>>> **shell**
>>> 
>>>> ```
>>>> enable_warning = "ENABLE THIS MODULE IS POTENTIAL TO HARM YOUR COMPUTER! YOU NEED TO CHANGE THIS FIELD INTO `CONFIRM` TO ENABLE THIS MODULE"
>>>> ```
>>>> 
>>>> ```
>>>> enable = "false"
>>>> ```
>>>> 
>> **tab_list**
>> 
>>> This module provides tab-list custom.
>>> 
>>> 
>>> 
>>> ```
>>> enable = "false"
>>> ```
>>> 
>>> ```
>>> update_tick = "20"
>>> ```
>>> 
>>> **style**
>>> 
>>>> ```
>>>> header = "<gold>TabList<newline><gold>------%server:online%/%server:max_players%------"
>>>> ```
>>>> 
>>>> ```
>>>> footer = "<gold>-----------------<newline>TPS: %server:tps_colored% PING: %player:ping_colored%<newline>Memory: %server:used_ram%/%server:max_ram% MB"
>>>> ```
>>>> 
>> **kit**
>> 
>>> ```
>>> enable = "true"
>>> ```
>>> 
