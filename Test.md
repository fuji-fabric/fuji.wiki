> 
>> **common**
>> 
>> 
>> 
>>> **quartz**
>>> 
>>> 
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
>> 
>> 
>>> **resource_world**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **resource_worlds**
>>>> 
>>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **random_teleport**
>>>> 
>>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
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
>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> 
>>>> **command_regex_2_cooldown_ms**
>>>> 
>>>> 
>>> ```json
>>> "command_regex_2_cooldown_ms": {"download\\s*":120000,"rw tp (overworld|the_nether|the_end)":120000,"chunks\\s*":60000}
>>> ```
>>> 
>> 
>>> **top_chunks**
>>> 
>>> 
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
>>> 
>>>> **type2score**
>>>> 
>>>> 
>>> ```json
>>> "type2score": {"entity.minecraft.armor_stand":10,"block.minecraft.jukebox":35,"block.minecraft.beehive":15,"entity.minecraft.falling_block":10,"entity.minecraft.item":10,"block.minecraft.beacon":35,"entity.minecraft.zoglin":8,"entity.minecraft.vindicator":20,"entity.minecraft.villager":25,"entity.minecraft.bee":15,"block.minecraft.mob_spawner":100,"entity.minecraft.endermite":5,"entity.minecraft.chest_boat":5,"block.minecraft.conduit":40,"entity.minecraft.cow":3,"block.minecraft.piston":10,"block.minecraft.comparator":5,"entity.minecraft.creeper":3,"entity.minecraft.item_frame":3,"entity.minecraft.skeleton":2,"entity.minecraft.cat":8,"entity.minecraft.glow_item_frame":3,"entity.minecraft.player":15,"block.minecraft.trapped_chest":2,"entity.minecraft.zombie":4,"block.minecraft.chest":1,"block.minecraft.dispenser":10,"block.minecraft.furnace":3,"entity.minecraft.zombified_piglin":5,"entity.minecraft.ravager":80,"entity.minecraft.panda":5,"entity.minecraft.tnt":70,"entity.minecraft.chicken":3,"entity.minecraft.piglin":2,"entity.minecraft.spider":2,"default":1,"entity.minecraft.evoker":20,"entity.minecraft.enderman":4,"entity.minecraft.boat":5,"block.minecraft.smoker":3,"entity.minecraft.hopper_minecart":20,"block.minecraft.hopper":8,"entity.minecraft.pillager":20,"entity.minecraft.mooshroom":3,"entity.minecraft.zombie_villager":8,"entity.minecraft.wither":55,"block.minecraft.daylight_detector":25,"block.minecraft.blast_furnace":4,"entity.minecraft.guardian":6,"block.minecraft.dropper":10,"entity.minecraft.drowned":2,"entity.minecraft.sheep":5,"block.minecraft.barrel":1,"entity.minecraft.vex":20,"entity.minecraft.experience_orb":3,"entity.minecraft.wolf":8}
>>> ```
>>> 
>> 
>>> **chat**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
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
>>>> 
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
>>>> 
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
>>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> 
>>>> **default_skin**
>>>> 
>>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **placeholder**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **multi_obsidian_platform**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **pvp**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **whitelist**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **command_permission**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **head**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **profiler**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **command_spy**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **scheduler**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **config**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **test**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **language**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **afk**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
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
>>> 
>>>> **afk_checker**
>>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **home**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **system_message**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> 
>>>> **key2value**
>>>> 
>>>> 
>>> ```json
>>> "key2value": {"multiplayer.player.joined":"<rainbow>+ %s","multiplayer.disconnect.not_whitelisted":"<rainbow>Please apply a whitelist first!","death.attack.explosion.player":"<rainbow>%1$s booooooom because of %2$s","commands.seed.success":"<rainbow> Seeeeeeeeeeed: %s"}
>>> ```
>>> 
>> 
>>> **sit**
>>> 
>>> 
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
>>> 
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
>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **multiplier**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **command_warmup**
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **regex2ms**
>>>> 
>>>> 
>>> ```json
>>> "regex2ms": {"back":3000}
>>> ```
>>> 
>> 
>>> **disabler**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **chat_speed_disabler**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **move_speed_disabler**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **max_player_disabler**
>>>> 
>>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **anti**
>>>> 
>>>> 
>>>>> **break_block**
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "id": ["minecraft:gold_block"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **place_block**
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "id": ["minecraft:tnt"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **interact_item**
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "id": ["minecraft:lava_bucket"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **interact_block**
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "id": ["minecraft:lever"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **interact_entity**
>>>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **color**
>>> 
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **sign**
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **anvil**
>>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **workbench**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **enchantment**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>>> 
>>>>> **override_power**
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "enable": true
>>>>> ```
>>>>> 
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
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **stonecutter**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **anvil**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **cartography**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **enderchest**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **smithing**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **loom**
>>>> 
>>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **fake_player_manager**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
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
>>>> 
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
>>> 
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **bed**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **extinguish**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **feed**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **fly**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **god**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **hat**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **heal**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **more**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **ping**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **realname**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **repair**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **reply**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **seen**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **suicide**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **top**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **send_message**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **send_broadcast**
>>>> 
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **send_actionbar**
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **for_each**
>>>> 
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **shell**
>>>> 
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
>>> 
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
>>> 
>>> ```json
>>> "enable": true
>>> ```
>>> 
>>> 
>> 
> 
