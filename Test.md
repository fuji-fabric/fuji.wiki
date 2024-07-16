```
{
  "common": {
    "quartz": {
      "logger_level@documentation": "The fuji logger level.\nOptions: OFF/FATAL/ERROR/WARN/INFO/DEBUG/TRACE/ALL\n\nSet to `OFF` to supress all the messages from fuji.\nSet to `ALL` to display all the messages from fuji.\n",
      "logger_level": "WARN"
    },
    "backup": {
      "max_slots@documentation": "How many backup should we keep?",
      "max_slots": "15",
      "skip@documentation": "The list of `path resolver` to skip\n",
      "skip": [
        "head"
      ]
    },
    "language": {
      "default_language": "en_us"
    }
  },
  "modules": {
    "resource_world": {
      "enable": "false",
      "resource_worlds": {
        "enable_overworld": "true",
        "enable_the_nether": "true",
        "enable_the_end": "true"
      },
      "auto_reset_cron@documentation": "When to auto reset resource worlds",
      "auto_reset_cron": "0 0 20 * * ?",
      "seed@documentation": "The seed for resource worlds: overworld, the_nether and the_end.\n\nYou don\u0027t need to input this field, since the `seed` field will randomly generated and write every time resource worlds gets reset.\n",
      "seed": "0"
    },
    "newbie_welcome": {
      "enable": "false",
      "random_teleport": {
        "max_try_times": "32",
        "min_distance": "5000",
        "max_distance": "40000"
      }
    },
    "teleport_warmup": {
      "enable": "false",
      "warmup_second@documentation": "The second to wait before the teleportation.",
      "warmup_second": "3",
      "interrupt_distance@documentation": "How far should we cancel the teleportation.",
      "interrupt_distance": "1.0"
    },
    "motd": {
      "enable": "false",
      "enable_custom_server_icon": "true",
      "list@documentation": "Fuji will randomly pick a motd each time the player refresh server list.\n",
      "list": [
        "\u003cgradient:#FF66B2:#FFB5CC\u003ePure Survival %server:version% / Up %server:uptime% ❤ Discord Group XXX\u003c/gradient\u003e\u003cnewline\u003e\u003cgradient:#99CCFF:#BBDFFF\u003e%fuji:server_playtime%🔥 %fuji:server_mined%⛏ %fuji:server_placed%🔳 %fuji:server_killed%🗡 %fuji:server_moved%🌍"
      ]
    },
    "fake_player_manager": {
      "enable": "false",
      "caps_limit_rule@documentation": "How many fake-player can each player spawn (in different time)?\n\nThe tuple means (day_of_week, minutes_of_the_day, max_fake_player_per_player).\nThe range of day_of_week is [1,7].\nThe range of minutes_of_the_day is [0, 1440].\n\nFor example: (1, 0, 2) means if the days_of_week \u003e\u003d 1, and minutes_of_the_day \u003e\u003d 0, then the max_fake_player_per_player now is 2.\n\nBesides, you can add multi rules, the rules are checked from up to down.\nThe first rule that matches current time will be used to decide the max_fake_player_per_player.\n\nYou can issue `/player who` to see the owner of the fake-player.\nOnly the owner can operates the fake-player. (Op can bypass this limit)\n\n",
      "caps_limit_rule": [
        [
          1,
          0,
          2
        ]
      ],
      "renew_duration_ms@documentation": "How long should we renew when a player issue command `/player renew`\n\nThe command `/player renew` allows the player to manually renew all of his `fake-player`.\n\nIf a fake-player don\u0027t gets renew, then it will expired and get killed.\n\nUse-case: to avoid some long-term alive fake-player.\n",
      "renew_duration_ms": "43200000",
      "transform_name@documentation": "The rule to transform the name of fake-player.\n\nUse-case: add prefix or suffix for fake-player.\n",
      "transform_name": "_fake_%name%",
      "use_local_random_skins_for_fake_player@documentation": "Should we use local skin for fake-player?\n\nEnable this can prevent fetching skins from mojang official server each time the fake-player is spawned.\nThis is mainly used in some network siatuation if your network to mojang official server is bad.\n",
      "use_local_random_skins_for_fake_player": "true"
    },
    "better_info": {
      "enable": "false"
    },
    "command_cooldown": {
      "enable": "false",
      "command_regex_2_cooldown_ms@documentation": "Use `regex language` to define issued command cooldown.\n\nFor each player, each command has its cooldown.\n",
      "command_regex_2_cooldown_ms": {
        "download\\s*": 120000,
        "rw tp (overworld|the_nether|the_end)": 120000,
        "chunks\\s*": 60000
      }
    },
    "top_chunks": {
      "enable": "false",
      "rows": "10",
      "columns": "10",
      "nearest_distance@documentation": "For a chunk, how much the radius used to search `the nearest player` around the chunk.",
      "nearest_distance": "128",
      "hide_location@documentation": "Should we hide the chunk-position for a laggy-chunk?\n\nHide chunk location to avoid grief or privacy purpose.\n",
      "hide_location": "true",
      "type2score@documentation": "The dict to define how laggy a type(entity/entity_block) should be.\n\nFor example,\n`this.put(\"entity.minecraft.zombie\", 4);` means there are 15 zombies inside a chunk,\nthen the chunk gets score 15 * 4 \u003d 60\n\nAny other types not inside the dict used the score defined for type `default`\n",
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
      "enable": "false",
      "format@documentation": "The server chat format for all players.\n",
      "format": "\u003c#B1B2FF\u003e[%fuji:player_playtime%🔥 %fuji:player_mined%⛏ %fuji:player_placed%🔳 %fuji:player_killed%🗡 %fuji:player_moved%🌍]\u003creset\u003e \u003c\u003cdark_green\u003e\u003cclick:suggest_command:/msg %player:name% \u003e\u003chover:show_text:\"Time: %fuji:date%\u003cnewline\u003e\u003citalic\u003eClick to Message\"\u003e%player:displayname_visual%\u003c/hover\u003e\u003c/click\u003e\u003c/dark_green\u003e\u003e %message%",
      "mention_player": {
        "sound": "entity.experience_orb.pickup",
        "volume": "100.0",
        "pitch": "1.0",
        "repeat_count": "3",
        "interval_ms": "1000"
      },
      "history": {
        "cache_size@documentation": "How many chat components should we save, so that we can send for a new-join player.",
        "cache_size": "50"
      },
      "display": {
        "expiration_duration_s@documentation": "For each display data, how long should we save in the memory.\nNote that if a player shares its inventory items, then fuji will save a copy of his inventory data in the memory.\n",
        "expiration_duration_s": "3600"
      },
      "pattern": {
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
      "enable": "false",
      "default_skin@documentation": "The `default skin` used for player who has no skin set.",
      "default_skin": {},
      "random_skins@documentation": "Random skin for fake-player, if you enable the local skin for fake-player. See: FakePlayerManagerModule",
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
      "enable": "false",
      "ignore_distance@documentation": "If the player\u0027s teleportation destination is close enough, we ignore this telepotation.",
      "ignore_distance": "32.0"
    },
    "tpa": {
      "enable": "false",
      "timeout@documentation": "Tpa request expiration duration. unit is second",
      "timeout": "300"
    },
    "works": {
      "enable": "false",
      "sample_time_ms@documentation": "For a production-work, how long should we sample it ?",
      "sample_time_ms": "3600000",
      "sample_distance_limit@documentation": "For a production-work, how large the radius should we considered as the work\u0027s production",
      "sample_distance_limit": "512",
      "sample_counter_top_n@documentation": "For a production-work, we only display the topN output items",
      "sample_counter_top_n": "20"
    },
    "world_downloader": {
      "enable": "false",
      "url_format@documentation": "The url format used to broadcast",
      "url_format": "http://example.com:%port%%path%",
      "port": "22222",
      "bytes_per_second_limit@documentation": "Max download speed limit for each connection.",
      "bytes_per_second_limit": "128000",
      "context_cache_size@documentation": "Max download request allowed in the memory at the same time.",
      "context_cache_size": "5"
    },
    "deathlog": {
      "enable": "false"
    },
    "placeholder": {
      "enable": "false"
    },
    "multi_obsidian_platform": {
      "enable": "false",
      "factor@documentation": "The coordination-convertion factor between overworld and the_end.\nIn vanilla minecraft, the factor between overworld and the_nether is 8.",
      "factor": "4.0"
    },
    "op_protect": {
      "enable": "false"
    },
    "pvp": {
      "enable": "false"
    },
    "fix_player_list_cme": {
      "enable": "false"
    },
    "fix_whitelist": {
      "enable": "false"
    },
    "command_permission": {
      "enable": "false"
    },
    "head": {
      "enable": "false"
    },
    "profiler": {
      "enable": "false"
    },
    "command_spy": {
      "enable": "false"
    },
    "scheduler": {
      "enable": "false"
    },
    "bypass_chat_speed": {
      "enable": "false"
    },
    "bypass_move_speed": {
      "enable": "false"
    },
    "bypass_max_player_limit": {
      "enable": "false"
    },
    "config": {
      "enable": "false"
    },
    "test": {
      "enable": "false"
    },
    "hat": {
      "enable": "false"
    },
    "fly": {
      "enable": "false"
    },
    "god": {
      "enable": "false"
    },
    "language": {
      "enable": "false"
    },
    "reply": {
      "enable": "false"
    },
    "afk": {
      "enable": "false",
      "format@documentation": "The tab-name format when a player is afk",
      "format": "\u003cgray\u003e[AFK] \u003creset\u003e%player:name_visual%",
      "afk_checker@documentation": "The afk checker is a timer to check and mark the player\u0027s recently active time.",
      "afk_checker": {
        "cron@documentation": "The cron to define how the afk_checker is triggered.",
        "cron": "0 0/5 * ? * *",
        "kick_player@documentation": "Should we kick a player if he is afk ?",
        "kick_player": "false"
      }
    },
    "suicide": {
      "enable": "false"
    },
    "command_interactive": {
      "enable": "false",
      "log_use@documentation": "Should we log the command used by signs into the console ?",
      "log_use": "true"
    },
    "heal": {
      "enable": "false"
    },
    "feed": {
      "enable": "false"
    },
    "repair": {
      "enable": "false"
    },
    "seen": {
      "enable": "false"
    },
    "more": {
      "enable": "false"
    },
    "extinguish": {
      "enable": "false"
    },
    "home": {
      "enable": "false"
    },
    "ping": {
      "enable": "false"
    },
    "system_message": {
      "enable": "false",
      "key2value@documentation": "The language keys to hijack.",
      "key2value": {
        "multiplayer.player.joined": "\u003crainbow\u003e+ %s",
        "multiplayer.disconnect.not_whitelisted": "\u003crainbow\u003ePlease apply a whitelist first!",
        "death.attack.explosion.player": "\u003crainbow\u003e%1$s booooooom because of %2$s",
        "commands.seed.success": "\u003crainbow\u003e Seeeeeeeeeeed: %s"
      }
    },
    "enderchest": {
      "enable": "false"
    },
    "workbench": {
      "enable": "false"
    },
    "enchantment": {
      "enable": "false",
      "override_power@documentation": "Should we override the power of proviers for the opened enchant table?",
      "override_power": {
        "enable": "true",
        "power_provider_amount@documentation": "How many power providers for the opened enchant table.\nFor a max level of enchant table, it requires 15 power providers.",
        "power_provider_amount": "15"
      }
    },
    "anvil": {
      "enable": "false"
    },
    "grindstone": {
      "enable": "false"
    },
    "stonecutter": {
      "enable": "false"
    },
    "bed": {
      "enable": "false"
    },
    "sit": {
      "enable": "false",
      "allow_right_click_sit": "true",
      "max_distance_to_sit": "-1",
      "must_be_stairs": "true",
      "required_empty_hand": "false",
      "allow_sneaking": "false",
      "no_opaque_block_above": "false"
    },
    "command_alias": {
      "enable": "false",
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
      "enable": "false",
      "rules": [
        {
          "from": "home",
          "to": "home tp default"
        }
      ]
    },
    "loom": {
      "enable": "false"
    },
    "cartography": {
      "enable": "false"
    },
    "smithing": {
      "enable": "false"
    },
    "world": {
      "enable": "false"
    },
    "realname": {
      "enable": "false"
    },
    "multiplier": {
      "enable": "false"
    },
    "anti_build": {
      "enable": "false",
      "anti": {
        "break_block": {
          "id": {}
        },
        "place_block": {
          "id": {}
        },
        "interact_item": {
          "id": {}
        },
        "interact_block": {
          "id": {}
        },
        "interact_entity": {
          "id": {}
        }
      }
    },
    "nickname": {
      "enable": "false"
    },
    "color": {
      "enable": "false"
    }
  }
}
```