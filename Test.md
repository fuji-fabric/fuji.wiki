{
  "ConfigModel@documentation": "Welcome to fuji-fabric \u0027s offical documentation.\nThis page is the `source code` used to generate the default `config.json` file.\n\nYou can press `CTRL + F` keys in your keyboard, and search any `option key` that you want to konw.\n\nAll the text inside `@Documentation` are the documentation text, which describe the following field.\n",
  "common": {
    "Common@documentation": "Common options for fuji, which influce all modules.\n",
    "quartz": {
      "Quartz@documentation": "Fuji use quartz library as scheduler, all the timer are managed by quartz.\nYou can use quartz language to define when to trigger a job.\nSee: https://www.freeformatter.com/cron-expression-generator-quartz.html\n",
      "logger_level@documentation": "The fuji logger level.\nOptions: OFF/FATAL/ERROR/WARN/INFO/DEBUG/TRACE/ALL\n\nSet to `OFF` to supress all the messages from fuji.\nSet to `ALL` to display all the messages from fuji.\n",
      "logger_level": "WARN"
    },
    "backup": {
      "max_slots@documentation": "How many backup should we keep?",
      "max_slots": 15,
      "skip@documentation": "The list of `path resolver` to skip\n",
      "skip@skip": "list type",
      "skip": [
        "head"
      ]
    },
    "language": {
      "default_language": "en_us"
    }
  },
  "modules": {
    "Modules@documentation": "A module means a standalone unit to provide a purpose.\n\nAll the module can work standalone, you can enable or disable any modules if you like.\n\nSome modules can work together to achive more purpose.\ne.g. A module can provides some placeholders for other modules to use.\n\nThe following fields are used to define the structure of the configuration.\nGo ahead, scroll the page down, and see more...\n",
    "resource_world": {
      "ResourceWorld@documentation": "This module adds another 3 worlds called `resource world`: resource_overworld, resource_nether, resource_the_end .\n\nCommand: /rw\n\nUse-case: you have 3 permanent-world which is boundary-limited, and you want to provides infinite\nresource for the newbie players, then you can use `resource world` while keeping the permanent-world.\n",
      "enable": false,
      "resource_worlds": {
        "ResourceWorlds@documentation": "What dimension type of resource worlds do you want to add?\n",
        "enable_overworld": true,
        "enable_the_nether": true,
        "enable_the_end": true
      },
      "auto_reset_cron@documentation": "When to auto reset resource worlds",
      "auto_reset_cron": "0 0 20 * * ?",
      "seed@documentation": "The seed for resource worlds: overworld, the_nether and the_end.\n\nYou don\u0027t need to input this field, since the `seed` field will randomly generated and write every time resource worlds gets reset.\n",
      "seed": "0"
    },
    "newbie_welcome": {
      "NewbieWelcome@documentation": "This module provides some jobs to trigger when a player is the first time to join the server.\n",
      "enable": false,
      "random_teleport": {
        "RandomTeleport@documentation": "Random teleport the newbie player, and set his bed location.",
        "max_try_times": 32,
        "min_distance": 5000,
        "max_distance": 40000
      }
    },
    "teleport_warmup": {
      "TeleportWarmup@documentation": "This module adds a warmup cooldown before player-teleporatation.\n\nThe teleportation will be cancelled if:\n1. the player runs too far.\n2. the player gets damage.\n3. the player is in combat.\n\n",
      "enable": false,
      "warmup_second@documentation": "The second to wait before the teleportation.",
      "warmup_second": 3,
      "interrupt_distance@documentation": "How far should we cancel the teleportation.",
      "interrupt_distance": 1.0
    },
    "motd": {
      "MOTD@documentation": "This module customs your MOTD in server-list.\n",
      "enable": false,
      "enable_custom_server_icon": true,
      "list@documentation": "Fuji will randomly pick a motd each time the player refresh server list.\n",
      "list@skip": "list type",
      "list": [
        "\u003cgradient:#FF66B2:#FFB5CC\u003ePure Survival %server:version% / Up %server:uptime% ❤ Discord Group XXX\u003c/gradient\u003e\u003cnewline\u003e\u003cgradient:#99CCFF:#BBDFFF\u003e%fuji:server_playtime%🔥 %fuji:server_mined%⛏ %fuji:server_placed%🔳 %fuji:server_killed%🗡 %fuji:server_moved%🌍"
      ]
    },
    "command_cooldown": {
      "CommandCooldown@documentation": "This module provides a cooldown before each command the player issued.\n\nUse-case: use this module to avoid some heavy-command abuse\n",
      "enable": false,
      "command_regex_2_cooldown_ms@documentation": "Use `regex language` to define issued command cooldown.\n\nFor each player, each command has its cooldown.\n",
      "command_regex_2_cooldown_ms@skip": "map type",
      "command_regex_2_cooldown_ms": {
        "download\\s*": 120000,
        "rw tp (overworld|the_nether|the_end)": 120000,
        "chunks\\s*": 60000
      }
    },
    "top_chunks": {
      "TopChunks@documentation": "This module provides the `/chunks` command, which shows the `top laggy chunks` in the server.\n\nThe output is a score list, each score means a chunk, and how laggy the chunk is. (Large score means more laggy)\n",
      "enable": false,
      "rows": 10,
      "columns": 10,
      "nearest_distance@documentation": "For a chunk, how much the radius used to search `the nearest player` around the chunk.",
      "nearest_distance": 128,
      "hide_location@documentation": "Should we hide the chunk-position for a laggy-chunk?\n\nHide chunk location to avoid grief or privacy purpose.\n",
      "hide_location": true,
      "type2score@documentation": "The dict to define how laggy a type(entity/entity_block) should be.\n\nFor example,\n`this.put(\"entity.minecraft.zombie\", 4);` means there are 15 zombies inside a chunk,\nthen the chunk gets score 15 * 4 \u003d 60\n\nAny other types not inside the dict used the score defined for type `default`\n",
      "type2score@skip": "map type",
      "type2score": {
        "entity.minecraft.armor_stand": 10,
        "block.minecraft.jukebox": 35,
        "block.minecraft.beehive": 15,
        "entity.minecraft.falling_block": 10,
        "entity.minecraft.item": 10,
        "block.minecraft.beacon": 35,
        "entity.minecraft.zoglin": 8,
        "entity.minecraft.vindicator": 20,
        "entity.minecraft.villager": 25,
        "entity.minecraft.bee": 15,
        "block.minecraft.mob_spawner": 100,
        "entity.minecraft.endermite": 5,
        "entity.minecraft.chest_boat": 5,
        "block.minecraft.conduit": 40,
        "entity.minecraft.cow": 3,
        "block.minecraft.piston": 10,
        "block.minecraft.comparator": 5,
        "entity.minecraft.creeper": 3,
        "entity.minecraft.item_frame": 3,
        "entity.minecraft.skeleton": 2,
        "entity.minecraft.cat": 8,
        "entity.minecraft.glow_item_frame": 3,
        "entity.minecraft.player": 15,
        "block.minecraft.trapped_chest": 2,
        "entity.minecraft.zombie": 4,
        "block.minecraft.chest": 1,
        "block.minecraft.dispenser": 10,
        "block.minecraft.furnace": 3,
        "entity.minecraft.zombified_piglin": 5,
        "entity.minecraft.ravager": 80,
        "entity.minecraft.panda": 5,
        "entity.minecraft.tnt": 70,
        "entity.minecraft.chicken": 3,
        "entity.minecraft.piglin": 2,
        "entity.minecraft.spider": 2,
        "default": 1,
        "entity.minecraft.evoker": 20,
        "entity.minecraft.enderman": 4,
        "entity.minecraft.boat": 5,
        "block.minecraft.smoker": 3,
        "entity.minecraft.hopper_minecart": 20,
        "block.minecraft.hopper": 8,
        "entity.minecraft.pillager": 20,
        "entity.minecraft.mooshroom": 3,
        "entity.minecraft.zombie_villager": 8,
        "entity.minecraft.wither": 55,
        "block.minecraft.daylight_detector": 25,
        "block.minecraft.blast_furnace": 4,
        "entity.minecraft.guardian": 6,
        "block.minecraft.dropper": 10,
        "entity.minecraft.drowned": 2,
        "entity.minecraft.sheep": 5,
        "block.minecraft.barrel": 1,
        "entity.minecraft.vex": 20,
        "entity.minecraft.experience_orb": 3,
        "entity.minecraft.wolf": 8
      }
    },
    "chat": {
      "Chat@documentation": "This module provides chat custom. (You might also want to enable `placeholder module`)\n\nCommand: /chat\n\nFeature:\n- You can create your own `regex transformaer` to repalce the input message.\n- You can insert any `placeholder` like `%world:name%` in the chat message. (See more placeholders in: https://placeholders.pb4.eu/user/default-placeholders/)\n- You can insert player\u0027s prefix and suffix. Just insert `fuji:player_prefix` and `fuji:player_suffix`.\n \u003e Requires `luckperms` installed. See also: https://luckperms.net/wiki/Prefixes,-Suffixes-\u0026-Meta\n \u003e After you installed `luckperms` mod, just issue `/lp group default meta setprefix \u003cyellow\u003e[awesome]` to assign prefix.\n \u003e Don\u0027t forget to change the format of `Chat module`, and issue `/fuji reload`\n- You can insert `item`, `inv` and `ender` to display your `item in your hand`, `your inventory` and `your enderchest`\n- You can insert `Steve` to mention another player named `Steve`.\n- You can insert `pos` to show the position.\n- You can use `markdown language` to define simple format.\n- You can use `mini-message language` to define complex format.\n \u003e See: https://docs.advntr.dev/minimessage/format.html\n \u003e See: https://placeholders.pb4.eu/user/quicktext\nPlaceholder:\n- %fuji:item%\n- %fuji:inv%\n- %fuji:ender%\n- %fuji:pos%\n- %fuji:date%\n- %fuji:player_prefix%\n- %fuji:player_suffix%\n\n",
      "enable": false,
      "format@documentation": "The server chat format for all players.\n",
      "format": "\u003c#B1B2FF\u003e[%fuji:player_playtime%🔥 %fuji:player_mined%⛏ %fuji:player_placed%🔳 %fuji:player_killed%🗡 %fuji:player_moved%🌍]\u003creset\u003e \u003c\u003cdark_green\u003e\u003cclick:suggest_command:\u0027/msg %player:name% \u0027\u003e\u003chover:show_text:\u0027Time: %fuji:date%\u003cnewline\u003e\u003citalic\u003eClick to Message\u0027\u003e%player:displayname_visual%\u003c/hover\u003e\u003c/click\u003e\u003c/dark_green\u003e\u003e %message%",
      "mention_player": {
        "MentionPlayer@documentation": "If you insert `Steve` in chat message, then the player named `Steve` will get audio mention.\n",
        "sound": "entity.experience_orb.pickup",
        "volume": 100.0,
        "pitch": 1.0,
        "repeat_count": 3,
        "interval_ms": 1000
      },
      "history": {
        "History@documentation": "New joined players can see the historical chat messages.\n",
        "cache_size@documentation": "How many chat components should we save, so that we can send for a new-join player.",
        "cache_size": 50
      },
      "display": {
        "Display@documentation": "You can insert `item`, `inv` and `ender` in message to display something with other players.\n",
        "expiration_duration_s@documentation": "For each display data, how long should we save in the memory.\nNote that if a player shares its inventory items, then fuji will save a copy of his inventory data in the memory.\n",
        "expiration_duration_s": 3600
      },
      "pattern": {
        "list@skip": "list type",
        "list": [
          {
            "regex": "^BV(\\w{10})",
            "replacement": "\u003cunderline\u003e\u003cblue\u003e\u003chover:show_text:\u0027$1\u0027\u003e\u003cclick:open_url:\u0027https://www.bilibili.com/video/BV$1\u0027\u003ebilibili $1\u003c/click\u003e\u003c/hover\u003e\u003c/blue\u003e\u003c/underline\u003e"
          },
          {
            "regex": "(?\u003c\u003d^|\\s)item(?\u003d\\s|$)",
            "replacement": "%fuji:item%"
          },
          {
            "regex": "(?\u003c\u003d^|\\s)inv(?\u003d\\s|$)",
            "replacement": "%fuji:inv%"
          },
          {
            "regex": "(?\u003c\u003d^|\\s)ender(?\u003d\\s|$)",
            "replacement": "%fuji:ender%"
          },
          {
            "regex": "(?\u003c\u003d^|\\s)pos(?\u003d\\s|$)",
            "replacement": "%fuji:pos%"
          },
          {
            "regex": "((https?)://[^\\s/$.?#].\\S*)",
            "replacement": "\u003cunderline\u003e\u003cblue\u003e\u003chover:show_text:\u0027$1\u0027\u003e\u003cclick:open_url:\u0027$1\u0027\u003e$1\u003c/click\u003e\u003c/hover\u003e\u003c/blue\u003e\u003c/underline\u003e"
          }
        ]
      }
    },
    "skin": {
      "Skin@documentation": "This module provides player skin management.\n",
      "enable": false,
      "default_skin@documentation": "The `default skin` used for player who has no skin set.",
      "default_skin": {},
      "random_skins@documentation": "Random skin for fake-player, if you enable the local skin for fake-player. See: FakePlayerManagerModule",
      "random_skins@skip": "list type",
      "random_skins": [
        {
          "name": "textures",
          "value": "eyJ0aW1lc3RhbXAiOjE1ODYzMjc4ODA1NjYsInByb2ZpbGVJZCI6ImI3MzY3YzA2MjYxYzRlYjBiN2Y3OGY3YzUxNzBiNzQ4IiwicHJvZmlsZU5hbWUiOiJFbXB0eUlyb255Iiwic2lnbmF0dXJlUmVxdWlyZWQiOnRydWUsInRleHR1cmVzIjp7IlNLSU4iOnsidXJsIjoiaHR0cDovL3RleHR1cmVzLm1pbmVjcmFmdC5uZXQvdGV4dHVyZS84NWZmZjI1ZDY2NzIwNmYyZTQ2ZDQ0MmNmMzU4YjNmMWVjMzYxMzgzOTE3NTFiYTZlZGY5NjVmZmM4M2I4NjAzIiwibWV0YWRhdGEiOnsibW9kZWwiOiJzbGltIn19fX0\u003d",
          "signature": "PoUf4TsNx6SVHTWZJ6Iwk3acWyiDk84VeKBVcOeqimaSBAGYKfeuXRTFV8c9IBE9cjsRAVaTGC/mwRfHlcD/rmxeDDOkhsFVidr8UL+91afIO8d+EnyoBghmnbZonqpcjCv+nkxQ5SP93qTDelD3jd8xF1FAU97BBvrx0yK+QNn5rPg2RUGGoUZUg75KlEJds1dNftpHc8IyAHz/FQIywlkohu26ghOqFStjok4WPHD3ok0z7Kwcjk7u58PYf67TkEGnGbmxTUDlNbLmxUqjxCr4NshS+e3y3jRfJN0nP82dbYh/NP2Fx8m7pSMsQtm/Ta2MN7JC0Pm2yvZB/APNoNHVSZZ2SOITbPF/yAkIdHrk+ieCKqDbeuc8TFs2n+6FktYdwPXcqrK266CzlSTPycVZQeyrgrOI+fqU1HwCz+MgdlcsAdAoyuFlFPaVqDesI46YPsSJzA3C3CNhjvuebOn357U9Po82eSFAPYbtBPVNjiNgiqn5l+1x8ZVHImwpGv/toa5/fUyfMmlxijwG/C9gQ4mE+buutMn9nfE1y/AisU/2DWeFBESw3eRAICcmVVi875N8kT+Wja8WsbpDCw+pV2wZC3x3nEdOceAdXtDEb0oy3bQPW3TSZ+Wnp68qwSxjI/aDosqVuyyqqlm+w/irUmNHGL+t7g/kD932g0Q\u003d"
        },
        {
          "name": "textures",
          "value": "ewogICJ0aW1lc3RhbXAiIDogMTYyMDIyMDc4MTQyNCwKICAicHJvZmlsZUlkIiA6ICJiYjdjY2E3MTA0MzQ0NDEyOGQzMDg5ZTEzYmRmYWI1OSIsCiAgInByb2ZpbGVOYW1lIiA6ICJsYXVyZW5jaW8zMDMiLAogICJzaWduYXR1cmVSZXF1aXJlZCIgOiB0cnVlLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZjVmMTcyMGM3ODBhNzk1OGI0MWYxNTNlNTA2OWRiNjg2MWJkMjgxYmU0MzJlN2JjNzk0MTE0YTdmNGVjNTJmZCIsCiAgICAgICJtZXRhZGF0YSIgOiB7CiAgICAgICAgIm1vZGVsIiA6ICJzbGltIgogICAgICB9CiAgICB9CiAgfQp9",
          "signature": "olnQih89nZxKFe0UzWiXU8+wlndGBClUqXxAabwEm6j15SZH9ue7Xd2OM2kRKBiHoqbT+2TSg4xG7cBeAeapVN4vpRP5NPujERl/JI41jYNhMb+DmskreS59fh0QfZPAxOpj/rmmAJVfNN1QblxRM3wlMGaEgS5TH9HfeehgLrBaaDM8/JAgnas4Yh6L0uRoNebjXHrhqgguVBMF3xsWpvpAPCzQCYX2vjCCF3WtOEy7EEUF4u5Lo4teQhr9yfnYGBc/ktE4I0MByqTaKrLqvF45n4jOShPP0RcmLh9JpOXyrScRuaUDhQ8bd8xhkWEb94HMzwznvDLNh1/nbNybCMb5GydYf51hJVfqjU5TMWID71F8FTTBJrCZDBRESFIP+QZ3czYP+urgzmfLgDmcoPIukMaHWLU6qFpTF0QazAgF4u5Fe4J6QEZSyZz0B2kqQG3vN1dXxLgHItjQbEeceChNYNjuZFOTleXzpYkg5/4Zqy6Oek3bMscTYY7IPBV56WiO8eGw5JYMfyDeM3iyh4ZxLEC3HDRtOTBHo7WxWPR/AUOU9HP9CdmKQbGThGAUuqlqRJzbg5XNRvKIcnngI329VZV5RmAnt+G5Vfy6uqBagpMQZ3720PXPG6H5q4SBuXmHt1ccKgJvQv9lTh20EymuIALTnCodr8qDbnRfdrI\u003d"
        },
        {
          "name": "textures",
          "value": "ewogICJ0aW1lc3RhbXAiIDogMTYzODY4MjMwMjQ3MSwKICAicHJvZmlsZUlkIiA6ICI0ZjU2ZTg2ODk2OGU0ZWEwYmNjM2M2NzRlNzQ3ODdjOCIsCiAgInByb2ZpbGVOYW1lIiA6ICJDVUNGTDE1IiwKICAic2lnbmF0dXJlUmVxdWlyZWQiIDogdHJ1ZSwKICAidGV4dHVyZXMiIDogewogICAgIlNLSU4iIDogewogICAgICAidXJsIiA6ICJodHRwOi8vdGV4dHVyZXMubWluZWNyYWZ0Lm5ldC90ZXh0dXJlLzE0YjRlODI2OTJiOWRjYmY2YzEyOTJkNjJiNzMxN2MxMjRjNGMzOTQ2Y2FiMjFlY2E4NDJiNDJlNzBmMGMwMjIiLAogICAgICAibWV0YWRhdGEiIDogewogICAgICAgICJtb2RlbCIgOiAic2xpbSIKICAgICAgfQogICAgfQogIH0KfQ\u003d\u003d",
          "signature": "renIrkVFQUor3+5AeDYOcGtUnUpdk9/i5ANWFGCBTSVZjeKQ/t5xDEe9kqwsWawR/55N2+1Db2c7lIpHpJ4cGqtG7BzTm+TZNUgSOu0rG27DwxheiuGbYSMm/lQSiNi7FvRlhLXuxsYZ0nHhXKoeG4xW5PXaE/zjXeXR1hffnfR/ROanmK/m2nIbkfPo59wjc+ZTF3nxhX+tGay+7dy/Y6xqhyZ4ZnM1a9+z8hC8ERgXzUUczfhRaDPQcv9dEdpyQhlfJyEV6r6NBSpBVVNaZ2bGs+VyxrRVtr/nXigps1KtFXH3j+gBiNYJWu7LpDS+1DTezlP9qkbDUPSKuO1O913GDRdJxdcVn7HGYD3W6yGB0r6sDBvb7RYESMzafRIFbBjhJrJFi3/aQjxTuFSc66bUkDqNBGYQcXyUXP1wEuB22mwQABv2OZiFdXMMRDniSZvPsxoriDdAS+umHcrAgTApu13xLyJJa8tFBD9rpGxDDoUbnNJdzZSpjrgfu38Kgpa3pW45HY21eSOubQNdz7qBTBmQwVViuVoAqH9mM/HqeIrGzwdRJaOH3GsZRofr4zh9HVc+5o02W72d39BskA56ae8zjGza9sF1jhkgiaW1NH/zuu7LnfujjvvMcczrddv8P1r7yqsIwUrP0ObB+ylsCsrb6mAV5uqXuklS7e4\u003d"
        },
        {
          "name": "textures",
          "value": "ewogICJ0aW1lc3RhbXAiIDogMTY0Nzg5MjUwMzUyMywKICAicHJvZmlsZUlkIiA6ICIxN2Q0ODA1ZDRmMTA0YTA5OWRiYzJmNzYzMDNjYmRkZiIsCiAgInByb2ZpbGVOYW1lIiA6ICJnaWZ0bWV0b25uZXMiLAogICJzaWduYXR1cmVSZXF1aXJlZCIgOiB0cnVlLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNmQ4MDU0OWEyNTJjYzI4ODJhNDUxMDc4NTUxMTNhMTg0NzJlNmI1YTVjNjE2YjI4NTc2Yjk4MjVjNDUzZGMzZSIsCiAgICAgICJtZXRhZGF0YSIgOiB7CiAgICAgICAgIm1vZGVsIiA6ICJzbGltIgogICAgICB9CiAgICB9CiAgfQp9",
          "signature": "LtRvG/OteephxnjkSQfrdfbDUWUhoG1p4L2pIit1e7KF0UV/5BjgzfQUt+MXRrmJTGQVoJCZzHt+VFHT9UL1ptguabvM6sbBWaVmg7RPo1KKBYkmai+dP5ceCXPA2StVogKN+JjRwNF6Paw850IVha6h90It2VRk43/IbMzdSyTnMIH92WLb93BvENYX00yRCJY/m48tYECibH6FtX6vgqK6UgOgNVqW0g6Otuwx2Z4Pi0xUHn6i9gCayPrWSg6Y7cVQ5pM49t1A9tfN+Kt4J+sB63Ez0LSws3y/5MP/8sFUBQXKaZYpATK5dmBohZao9wroX9Ni9sADzPcGF3XAcHXZjRr2Qk6Y0AsukuAlXMPlDWFGxnVK+jElwcGEsx8g8cK5iufAuDAQLQSUJ6vgBUE8DndEfL+l8LpebRlgMT4kZIn75ZbhY4BU2zvs/fUp3mPhQjjkrTMqwofDFj6YxnZksUi+qwEIcRc3ysoFl6phMN5n2mRV6616l6DTSh6y7Vd6tT4s6UsfWlFUwC0gdaPrU0CSX96Afk+BSVceh6qxs0IJVBn1bBe0uDTwK1a3yUOMXvjosG0L8jzpNY7sGE6ybwHUxPMaNIilqvnhO2NdSgsNHVLlYHzh0jUMs5ap4U+9fAEYYr0OpkqgZ7l6aQeV4ME96RrGqZmEkxJPjas\u003d"
        },
        {
          "name": "textures",
          "value": "eyJ0aW1lc3RhbXAiOjE1ODc4MDcxMTkyNzEsInByb2ZpbGVJZCI6IjIzZjFhNTlmNDY5YjQzZGRiZGI1MzdiZmVjMTA0NzFmIiwicHJvZmlsZU5hbWUiOiIyODA3Iiwic2lnbmF0dXJlUmVxdWlyZWQiOnRydWUsInRleHR1cmVzIjp7IlNLSU4iOnsidXJsIjoiaHR0cDovL3RleHR1cmVzLm1pbmVjcmFmdC5uZXQvdGV4dHVyZS9iMjI4MTk0OWZlZDc2M2Q3OWYwODZiNGU4MjE0ZGVjNTdiZDM4NzgzODhkOTJmYWQ4NmRjMzQxNzE2MWNkYjJkIiwibWV0YWRhdGEiOnsibW9kZWwiOiJzbGltIn19fX0\u003d",
          "signature": "N/b/lSK6Y3Wqm4lTj47YHbec9yVAj7XmDjfWhVAa033UNA30U8o+2pTY0aVDAzFut624iC3xjqMzBlXt7SczsT0w8EV+MnW51V6aPlanj5SQ6zVwB20TdhhAzBNvIQbvo4x4BL99ZpyBJMBRcCVEehjaD3rgshBxH6t2z7WzzYM1cij/5egedjhm8ek8DMdYYakN6DWIOWDv05VQSiWRMhitSI2sqJMTYKaJcLph7/56Ke5zRNtA2mwEcdB+GnDPkeEINzx3A0WG/vOS3iYL8L4T5Dv1GzBlq9s10R1K4Ks5TQLhVJ4Rp2S4COLvvWsgREHQVf6NEIOG2ww4wqTi/xmHni2d6TM9K+vtLSBE7umEvLeOzp8oqbQvtD1ipa0iatR8lEXU1bcGITtwZi+i+zLeOIfx2592XevcOGwTuvhBBM53rN5suLnpcGFIT5TuOQrFinT1+vXoE2D/UkDll8nvtGzJyqFgSSFDrvf0e6ZkbFlIQRoJGkfhnDLON2aEycOe9EcD+NiLDXQc9++j+3Kl5QFyze3xd21+ConIZRGDXKqvoEhfp1ovR7ND76IVOAoGMcDT4N+n+NWdXIilipux3gQ5UZkALw1ocFzhEZY9pCYw9e7XGQRh27N/RYns+sSI1qXbtBbl0FCl7X5efvsJLWId0JuEag5f5RAYYYo\u003d"
        }
      ]
    },
    "back": {
      "Back@documentation": "This module provides `/back` command.\n",
      "enable": false,
      "ignore_distance@documentation": "If the player\u0027s teleportation destination is close enough, we ignore this telepotation.",
      "ignore_distance": 32.0
    },
    "tpa": {
      "Tpa@documentation": "This module provides `/tpa`, `/tpahere`, `/tpaacept` and `/tpadeny` commands.\n",
      "enable": false,
      "timeout@documentation": "Tpa request expiration duration. unit is second",
      "timeout": 300
    },
    "works": {
      "Works@documentation": "This module provides `/works` command.\n\nA `work` means a project (a building, a red-stone device ...) that crafted by a player.\n\nAll `work` types:\n1. Non-production work: the project don\u0027t produce any resource (e.g. bone, string, coal).\n2. Production work: the project produce some resource.\n   For a production-work, fuji provides the `production sample` to count the `hopper` and `minecart-hopper`\n\n",
      "enable": false,
      "sample_time_ms@documentation": "For a production-work, how long should we sample it ?",
      "sample_time_ms": 3600000,
      "sample_distance_limit@documentation": "For a production-work, how large the radius should we considered as the work\u0027s production",
      "sample_distance_limit": 512,
      "sample_counter_top_n@documentation": "For a production-work, we only display the topN output items",
      "sample_counter_top_n": 20
    },
    "world_downloader": {
      "WorldDownloader@documentation": "This module provides `/download` command.\n\nThis command allows to downlaod nearby chunks around a player.\n\nUse-case: if a player wants to download his buildings, or just want to download the redstone-structure\nso that he can debug in his single-player world.\n",
      "enable": false,
      "url_format@documentation": "The url format used to broadcast",
      "url_format": "http://example.com:%port%%path%",
      "port": 22222,
      "bytes_per_second_limit@documentation": "Max download speed limit for each connection.",
      "bytes_per_second_limit": 128000,
      "context_cache_size@documentation": "Max download request allowed in the memory at the same time.",
      "context_cache_size": 5
    },
    "deathlog": {
      "DeathLog@documentation": "This module provides `/deathlog` command.\n\nLog player\u0027s inventory when he die, so that we can restore his inventory later.\n\n",
      "enable": false
    },
    "placeholder": {
      "Placeholder@documentation": "This module provides some extra `placeholder`.\nExtra placeholder:\n- %fuji:player_mined%\n- %fuji:server_mined%\n- %fuji:player_placed%\n- %fuji:server_placed%\n- %fuji:player_killed%\n- %fuji:server_killed%\n- %fuji:player_moved%\n- %fuji:server_moved%\n- %fuji:player_playtime%\n- %fuji:server_playtime%\n\nYou can also use [the default available placeholders](https://placeholders.pb4.eu/user/default-placeholders/)\nin anywhere. (Yeah, you can use `placeholder` in the `en_us.json` language file, it works)\n",
      "enable": false
    },
    "multi_obsidian_platform": {
      "MultiObsidianPlatform@documentation": "In vanilla minecraft, each `ender-portal` links to `the only one obsidian platform`.\nThis module makes each `ender-portal` links to its own `obsidian platform`.\n\nmakes every EnderPortal generate its own Obsidian Platform (Up to 128 in survival-mode.\nYou can even use creative-mode to build more Ender Portal and more ObsidianPlatform.\n\nPlease note that: all the obsidian-platform are vanilla-respect, which means they have the same chunk-layout and the same behaviour as vanilla obsidian-platform which locates in (100,50,0))\n\nUse-case: you want more `obsidian platform` for your redstone-struture.\n",
      "enable": false,
      "factor@documentation": "The coordination-convertion factor between overworld and the_end.\nIn vanilla minecraft, the factor between overworld and the_nether is 8.",
      "factor": 4.0
    },
    "op_protect": {
      "OpProtect@documentation": "auto deop an op-player when he leaves the server.",
      "enable": false
    },
    "pvp": {
      "Pvp@documentation": "This module provides `/pvp` command.\n",
      "enable": false
    },
    "whitelist": {
      "Whitelist@documentation": "for offline whitelist, this makes whitelist ONLY compare the username and ignore UUID!\n",
      "enable": false
    },
    "command_permission": {
      "CommandPermission@documentation": "See [permission](https://github.com/sakurawald/fuji-fabric/wiki/Permission)\n",
      "enable": false
    },
    "head": {
      "Head@documentation": "This module provides `/head` command, so that players can buy custom-head.\n",
      "enable": false
    },
    "profiler": {
      "Profiler@documentation": "Enable this module requires `spark` mod installed.\n\nThis module provides `/profiler` command to show server health status (including os, vm, cpu, ram, tps, mspt and gc)\n",
      "enable": false
    },
    "command_spy": {
      "CommandSpy@documentation": "log command issue into the console.",
      "enable": false
    },
    "scheduler": {
      "Scheduler@documentation": "This module provides scheduler for auto-run jobs, and `/schudler_trigger` command.\n\nYou can add schedule jobs by cron expression, set the random command-list to be executed.\n\n",
      "enable": false
    },
    "config": {
      "Config@documentation": "This module provides `/fuji reload` command, so that you can reload modules in game.",
      "enable": false
    },
    "test": {
      "Test@documentation": "This module provides some test commands for development.\nThis module only works in development-environment.\nIf you enable this module in a production-environment, then nothing will happen.\n",
      "enable": false
    },
    "language": {
      "Language@documentation": "This module provides multi-language support for your players.\n\nDisable this module: all the players use the `default_language`\n\nEnable this module: will try to respect the player\u0027s client-side language, if the server-side supports its\nlanguage\n\n\nFeature:\n- Respect the player\u0027s client-side language-setting.\n- If the player\u0027s client-side language-setting is not supported, then use the default language.\n- Lazy-load support, which means if a language is not required, then it will not be loaded.\n- Dynamic-reload support, you need to enable `ConfigModule` to use reload command.\n\n",
      "enable": false
    },
    "afk": {
      "Afk@documentation": "This module provides afk detection.\n\nIf a player is idle long enough, he will be marked as afk state.\nA afk player will display in `tab list`.\n\nA player can issue `/afk` command to afk manually.\n",
      "enable": false,
      "format@documentation": "The tab-name format when a player is afk",
      "format": "\u003cgray\u003e[AFK] \u003creset\u003e%player:name_visual%",
      "afk_checker@documentation": "The afk checker is a timer to check and mark the player\u0027s recently active time.",
      "afk_checker": {
        "cron@documentation": "The cron to define how the afk_checker is triggered.",
        "cron": "0 0/5 * ? * *",
        "kick_player@documentation": "Should we kick a player if he is afk ?",
        "kick_player": false
      }
    },
    "command_interactive": {
      "CommandInteractive@documentation": "This module allows you to write commands in `sign block`.\n\nExample 1\n\n```\n/say hi %player:name%\nline 2 empty\nline 3 empty\nline 4 epmty\n```\n\nExample 2\n\n```\nprefix /say first\n/say the second\n/say hi %player:name%\n/say the last command\n```\n\nExample 3\n```\nprefix /say this is\nthe first /say and the\nsecond\nline 4 empty\n```\n\nNote:\n\n- You need to press `shift + right click` to edit an `interactive sign`\n- The command is executed as `the player in the console`. (Not executed as the console)\n",
      "enable": false
    },
    "home": {
      "Home@documentation": "This module provides `/home` command.\n\nMeta:\n- Integer `fuji.home.home_limit` # The home number per player limit.\n",
      "enable": false
    },
    "system_message": {
      "SystemMessage@documentation": "This module allows you to custom every system-message defined by mojang in `./assets/minecraft/lang/en_us.json`\n\nThe mojang offical en_us.json file may looks like: [en_us.json for minecraft 1.21](https://github.com/sakurawald/fuji-fabric/blob/dev/.github/files/en_us.json)\n\nThe system messages including:\n- Player join and leave server message\n- Player advancement message\n- Player death message\n- Player command feedback\n- Player white-list message\n- ... (and 7000+ other system messages)\n\n",
      "enable": false,
      "key2value@documentation": "The language keys to hijack.",
      "key2value@skip": "map type",
      "key2value": {
        "multiplayer.player.joined": "\u003crainbow\u003e+ %s",
        "multiplayer.disconnect.not_whitelisted": "\u003crainbow\u003ePlease apply a whitelist first!",
        "death.attack.explosion.player": "\u003crainbow\u003e%1$s booooooom because of %2$s",
        "commands.seed.success": "\u003crainbow\u003e Seeeeeeeeeeed: %s"
      }
    },
    "sit": {
      "Sit@documentation": "This module provides `/sit` command, and the ability to sit by right-click any chair.\n",
      "enable": false,
      "allow_right_click_sit": true,
      "max_distance_to_sit": -1,
      "must_be_stairs": true,
      "required_empty_hand": false,
      "allow_sneaking": false,
      "no_opaque_block_above": false
    },
    "command_alias": {
      "CommandAlias@documentation": "This module provides command alias.\n\nAn alias means we redirect a command-node into another command-node.\nThe requirement of comamnd-node is extended.\n",
      "enable": false,
      "alias@skip": "list type",
      "alias": [
        {
          "from": [
            "r"
          ],
          "to": [
            "reply"
          ]
        },
        {
          "from": [
            "i",
            "want",
            "to",
            "modify",
            "chat"
          ],
          "to": [
            "chat",
            "format"
          ]
        }
      ]
    },
    "command_rewrite": {
      "CommandRewrite@documentation": "This module provides command rewrite, so that you can use `regex language` to rewrite the `command line` a player issued.\n",
      "enable": false,
      "rules@skip": "list type",
      "rules": [
        {
          "from": "home",
          "to": "home tp default"
        }
      ]
    },
    "world": {
      "World@documentation": "This module provides `/world` command, which teleport the player to target dimension.",
      "enable": false
    },
    "multiplier": {
      "Multiplier@documentation": "This module provides some `numeric multiplier`.\n\nSupported `numeric types`:\n- `damage`: damage to plaer\n- `experience`: experience a player gained\n\nExample 1\n\nIf you want to `doubled` the damage from zombie to a player.\nYou can set a meta by: `/lp group default meta set fuji.multiplier.damage.minecraft:zombie 2`\n\nExample 2\n\nIf you want to cancel fall damage for all players. You can use `damage multiplier`.\nYou can set a meta by: `/lp group default meta set fuji.multiplier.damage.minecraft:fall 0`\n\nExample 3\n\nIf you want to `doubled` all the damages to a player.\nYou can set a meta by: `/lp group default meta set fuji.multiplier.damage.all 2`\n\nExample 4\n\nIf you want to `doubled` all the experience a player gained.\nYou can set a meta by: `/lp group default meta set fuji.multiplier.experience.all 2`\n\nExample 5\n\nIf you want to `half` all the damages to a player.\nYou can set a meta by: `/lp group default meta set fuji.multiplier.damage.all 0.5`\n\n",
      "enable": false
    },
    "command_warmup": {
      "enable": false,
      "regex2ms@skip": "map type",
      "regex2ms": {
        "back": 3000
      }
    },
    "disabler": {
      "Disabler@documentation": "This module provides `disabler` to disable checkers in `vaniila minecraft`.\n",
      "enable": false,
      "chat_speed_disabler": {
        "ChatSpeedDisabler@documentation": "This module bypass \"Kicked for spamming\"\n",
        "enable": true
      },
      "move_speed_disabler": {
        "MoveSpeedDisabler@documentation": "Disable `moved too quickly` and `vehicle too quickly` check",
        "enable": true
      },
      "max_player_disabler": {
        "MaxPlayerDisabler@documentation": "Bypass the max players limit of the server.\n",
        "enable": true
      }
    },
    "anti_build": {
      "AntiBuild@documentation": "This module provides anti-build purpose.\n\nUse-case: ban some item/block/entity\n\nAnti types:\n- break_block\n- place_block\n- interact_item\n- interact_block\n- interact_entity\n\nFor example, let\u0027s say you want to ban TNT:\n1. add `minecraft:tnt` into `place_block` list\n\nAnd it\u0027s done.\n\nUse `/lp user \u003cplayer\u003e permission set fuji.anti_build.place_block.bypass.minecraft:tnt` to\nallow a player place the tnt.\n\n",
      "enable": false,
      "anti": {
        "break_block": {
          "id@skip": "map type",
          "id": [
            "minecraft:gold_block"
          ]
        },
        "place_block": {
          "id@skip": "map type",
          "id": [
            "minecraft:tnt"
          ]
        },
        "interact_item": {
          "id@skip": "map type",
          "id": [
            "minecraft:lava_bucket"
          ]
        },
        "interact_block": {
          "id@skip": "map type",
          "id": [
            "minecraft:lever"
          ]
        },
        "interact_entity": {
          "id@skip": "map type",
          "id": [
            "minecraft:villager"
          ]
        }
      }
    },
    "nickname": {
      "Nickname@documentation": "This module provides `/nickname` command.\n",
      "enable": false
    },
    "color": {
      "Color@documentation": "This module provides colorize for: sign, anvil\n",
      "enable": false,
      "sign": {
        "enable": true
      },
      "anvil": {
        "enable": true
      }
    },
    "functional": {
      "Functional@documentation": "This module provides commands to open `remote functional blocks` (e.g. workbench, enderchest...)\n",
      "enable": false,
      "workbench": {
        "Workbench@documentation": "This module provides `/workbench` command.",
        "enable": true
      },
      "enchantment": {
        "Enchantment@documentation": "This module provides `/enchantment` command.",
        "enable": true,
        "override_power@documentation": "Should we override the power of proviers for the opened enchant table?",
        "override_power": {
          "enable": true,
          "power_provider_amount@documentation": "How many power providers for the opened enchant table.\nFor a max level of enchant table, it requires 15 power providers.",
          "power_provider_amount": 15
        }
      },
      "grindstone": {
        "GrindStone@documentation": "This module provides `/grindstone` command.",
        "enable": true
      },
      "stonecutter": {
        "StoneCutter@documentation": "This module provides `/stonecutter` command.",
        "enable": true
      },
      "anvil": {
        "Anvil@documentation": "This module provides `/anvil` command.",
        "enable": true
      },
      "cartography": {
        "Cartography@documentation": "This module provides `/cartography` command.",
        "enable": true
      },
      "enderchest": {
        "EnderChest@documentation": "This module provides `/enderchest` command.",
        "enable": true
      },
      "smithing": {
        "Smithing@documentation": "This module provides `/smithing` command.",
        "enable": true
      },
      "loom": {
        "Loom@documentation": "This module provides `/loom` command.",
        "enable": true
      }
    },
    "carpet": {
      "Carpet@documentation": "This module provides some purpose about `carpet-fabric` mod.\n",
      "enable": false,
      "fake_player_manager": {
        "FakePlayerManager@documentation": "Enable this module requires `carpet-fabric` mod installed.\n\nThis module provides some management for `fake-player` and `/player` command.\n",
        "enable": true,
        "caps_limit_rule@documentation": "How many fake-player can each player spawn (in different time)?\n\nThe tuple means (day_of_week, minutes_of_the_day, max_fake_player_per_player).\nThe range of day_of_week is [1,7].\nThe range of minutes_of_the_day is [0, 1440].\n\nFor example: (1, 0, 2) means if the days_of_week \u003e\u003d 1, and minutes_of_the_day \u003e\u003d 0, then the max_fake_player_per_player now is 2.\n\nBesides, you can add multi rules, the rules are checked from up to down.\nThe first rule that matches current time will be used to decide the max_fake_player_per_player.\n\nYou can issue `/player who` to see the owner of the fake-player.\nOnly the owner can operates the fake-player. (Op can bypass this limit)\n\n",
        "caps_limit_rule@skip": "list type",
        "caps_limit_rule": [
          [
            1,
            0,
            2
          ]
        ],
        "renew_duration_ms@documentation": "How long should we renew when a player issue command `/player renew`\n\nThe command `/player renew` allows the player to manually renew all of his `fake-player`.\n\nIf a fake-player don\u0027t gets renew, then it will expired and get killed.\n\nUse-case: to avoid some long-term alive fake-player.\n",
        "renew_duration_ms": 43200000,
        "transform_name@documentation": "The rule to transform the name of fake-player.\n\nUse-case: add prefix or suffix for fake-player.\n",
        "transform_name": "_fake_%name%",
        "use_local_random_skins_for_fake_player@documentation": "Should we use local skin for fake-player?\n\nEnable this can prevent fetching skins from mojang official server each time the fake-player is spawned.\nThis is mainly used in some network siatuation if your network to mojang official server is bad.\n",
        "use_local_random_skins_for_fake_player": true
      },
      "better_info": {
        "BetterInfo@documentation": "Adds nbt query and entity query for carpet command `/info`.\n",
        "enable": true
      }
    },
    "command_toolbox": {
      "CommandToolbox@documentation": "This module provies some `simple` commands.\nWe said a `command` is `simple` since its puporse is not big enough to be a standalone `facility`.\n",
      "enable": false,
      "bed": {
        "Bed@documentation": "This module provides `/bed` command, which teleports the player to his bed.",
        "enable": true
      },
      "extinguish": {
        "Extinguish@documentation": "This module provides `/extinguish` command.",
        "enable": true
      },
      "feed": {
        "Feed@documentation": "This module provides `/feed` command.",
        "enable": true
      },
      "fly": {
        "Fly@documentation": "This module provides `/fly` command.",
        "enable": true
      },
      "god": {
        "God@documentation": "This module provides `/god` command.",
        "enable": true
      },
      "hat": {
        "Hat@documentation": "This module provides `/hat` command.",
        "enable": true
      },
      "heal": {
        "Heal@documentation": "This module provides `/heal` command.",
        "enable": true
      },
      "more": {
        "More@documentation": "This module provides `/more` command.",
        "enable": true
      },
      "ping": {
        "Ping@documentation": "This module provides `/ping` command.",
        "enable": true
      },
      "realname": {
        "Realname@documentation": "This module provides `/realname` command.",
        "enable": true
      },
      "repair": {
        "Repair@documentation": "This module provides `/repair` command.",
        "enable": true
      },
      "reply": {
        "Reply@documentation": "This module provides `/reply` command, which replys the recent player who `/msg` you",
        "enable": true
      },
      "seen": {
        "Seen@documentation": "This module provides `/seen` command.",
        "enable": true
      },
      "suicide": {
        "Suicide@documentation": "This module provides `/suicide` command.",
        "enable": true
      },
      "top": {
        "Top@documentation": "This module provides `/top` command.\n",
        "enable": true
      },
      "send_message": {
        "SendMessage@documentation": "This module provides `/sendmessage` command.\n",
        "enable": true
      },
      "send_broadcast": {
        "SendBroadcast@documentation": "This module provides `/sendbroadcast` command.\n",
        "enable": true
      },
      "send_actionbar": {
        "enable": true
      },
      "for_each": {
        "enable": true
      },
      "shell": {
        "enable_warning": "ENABLE THIS MODULE IS POTENTIAL TO HARM YOUR COMPUTER! YOU NEED TO CHANGE THIS FIELD INTO `CONFIRM` TO ENABLE THIS MODULE",
        "enable": false
      }
    },
    "tab_list": {
      "TabList@documentation": "This module provides tab-list custom.\n",
      "enable": false,
      "update_tick": 20,
      "style": {
        "header": "\u003cgold\u003eTabList\u003cnewline\u003e\u003cgold\u003e------%server:online%/%server:max_players%------",
        "footer": "\u003cgold\u003e-----------------\u003cnewline\u003eTPS: %server:tps_colored% PING: %player:ping_colored%\u003cnewline\u003eMemory: %server:used_ram%/%server:max_ram% MB"
      }
    },
    "kit": {
      "enable": true
    }
  }
}
