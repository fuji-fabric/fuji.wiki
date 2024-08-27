> <table><tr><td>
> 
> Welcome to fuji-fabric 's official documentation.
> 
> 
> 
> Tips:
> 
> - The `quote bar` on the left side of your browser = the strucutre nested level. You can see which level you are in.
> 
> - You can press `CTRL + F` keys in your keyboard, and search any `configuration key` that you want to konw.
> 
> - If anything is unclear, please create an issue in github.
> 
> 
> 
> Note:
> 
> - Most of the configuration files use `.json` file format, so you might want to use a better `text-editor` to highlight the file.
> 
>   A good editor for json is `visual studio code`: [Visual Studio Code - Web Online Editor](https://vscode.dev/)
> 
> - Some files are saved as `vanilla minecraft NBT format`, you can use the [Onlien NBT Editor](https://www.brandonfowler.me/nbtreader/)
>
> </td></tr></table>
> 
>> **common**
>> 
>> <table><tr><td>
>> 
>> Common options for this mod, which will influence `all modules`.
>>
>> </td></tr></table>
>> 
>>> **quartz**
>>> 
>>> <table><tr><td>
>>> 
>>> Fuji use `quartz` library as scheduler, all the timer are managed by quartz.
>>> 
>>> 
>>> 
>>> Quartz library use a language called `cron language` to define when to trigger a job.
>>> 
>>> See: [cron language generator](https://www.freeformatter.com/cron-expression-generator-quartz.html)
>>>
>>> </td></tr></table>
>>> 
>>> <table><tr><td>
>>> 
>>> Logger level for quartz.
>>> 
>>> 
>>> 
>>> Logger levels: OFF > FATAL > ERROR > WARN > INFO > DEBUG > TRACE > ALL
>>> 
>>> - Set to `OFF` to supress all the messages from fuji.
>>> 
>>> - Set to `ALL` to display all the messages from fuji.
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> - It's recommended to set at least `WARN`, to avoid `console spam`
>>>
>>> 
>>> 
>>> ```json
>>> "logger_level": "WARN"
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>> 
>>> **backup**
>>> 
>>> <table><tr><td>
>>> 
>>> Fuji will backup the folder `config/fuji` automatically before it loads any module.
>>>
>>> </td></tr></table>
>>> 
>>> <table><tr><td>
>>> 
>>> How many `backup` should we keep?
>>>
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
>>> 
>>> The list of `path resolver` to skip in backup.
>>> 
>>> 
>>> 
>>> Insert `head` means skip the folder `config/fuji/head`.
>>>
>>> 
>>> 
>>> ```json
>>> "skip": ["head"]
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>> 
>>> **language**
>>> 
>>> <table><tr><td>
>>> 
>>> The default language to use.
>>> 
>>> 
>>> 
>>> Fuji also supports multi-language based on player's client-side language if the server is able to do so.
>>> 
>>> You need to enable `language module` to let fuji respect client-side's language settings.
>>> 
>>> Also, if the server can't support client-side's language, it will fallback to the `deafult_language`
>>>
>>> </td></tr></table>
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
>> 
>> A module means a standalone unit to provide a purpose.
>> 
>> 
>> 
>> All the module can work standalone, you can enable or disable `any module` if you like.
>> 
>> 
>> 
>> Some modules can work together to achieve more purpose.
>> 
>> e.g. the `placeholder module` can provides some placeholders for `chat module`, `motd module` and other modules to use.
>> 
>> 
>> 
>> Q: How can I konw which is a `module` ?
>> 
>> A: All the modules will has an option called `enable`, or you can see a `module` tag right in the field.
>>
>> </td></tr></table>
>> 
>>> **config**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provides `/fuji reload` command, so that you can reload modules in game.
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> - After you `enable` or `disable` a `module`, you must `restart` the server.
>>> 
>>>   The command `/fuji reload` only works for `module options`.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **language**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provides multi-language support for your players.
>>> 
>>> 
>>> 
>>> Difference:
>>> 
>>> - Disable this module: all the players use the `default_language`
>>> 
>>> - Enable this module: will try to respect the player's client-side language, if the server-side supports its language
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
>>> - Lazy-reload support, you need to enable `ConfigModule` to use reload command.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **chat**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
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
>>> - You can insert player's prefix and suffix. Just insert `%fuji:player_prefix%` and `%fuji:player_suffix%`.
>>> 
>>>     Requires `luckperms` installed. See also: https://luckperms.net/wiki/Prefixes,-Suffixes-&-Meta
>>> 
>>>       After you installed `luckperms` mod, just issue `/lp group default meta setprefix <yellow>[awesome]` to assign prefix.
>>> 
>>>       Don't forget to change the format of `Chat module`, and issue `/fuji reload`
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
>>>     See: https://docs.advntr.dev/minimessage/format.html
>>> 
>>>     See: https://placeholders.pb4.eu/user/quicktext
>>> 
>>> - Besides the `server chat format`, each player can use `/chat format set` command to set their `per-player chat format`
>>> 
>>> - This module doesn't `cancel` the vanilla chat events, so it can work with `other chat realvent mods`.
>>> 
>>> 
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
>>> - %fuji:player_prefix%
>>> 
>>> - %fuji:player_suffix%
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> The server chat format for all players.
>>>
>>> 
>>> 
>>> ```json
>>> "format": "<#B1B2FF>[%fuji:player_playtime%🔥 %fuji:player_mined%⛏ %fuji:player_placed%🔳 %fuji:player_killed%🗡 %fuji:player_moved%🌍]<reset> <<dark_green><click:suggest_command:'/msg %player:name% '><hover:show_text:'Time: %fuji:date%<newline><italic>Click to Message'>%player:displayname_visual%</hover></click></dark_green>> %message%"
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>>>> **rewrite**
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> The `regex language` list used to `rewrite` the `player chat message`.
>>>> 
>>>> 
>>>> 
>>>> You can use `regex language` to transform player's chat input (only chat message, no command usage).
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "regex": [{"regex":"^BV(\\w{10})","replacement":"<underline><blue><hover:show_text:'$1'><click:open_url:'https://www.bilibili.com/video/BV$1'>bilibili $1</click></hover></blue></underline>"},{"regex":"(?<=^|\\s)item(?=\\s|$)","replacement":"%fuji:item%"},{"regex":"(?<=^|\\s)inv(?=\\s|$)","replacement":"%fuji:inv%"},{"regex":"(?<=^|\\s)ender(?=\\s|$)","replacement":"%fuji:ender%"},{"regex":"(?<=^|\\s)pos(?=\\s|$)","replacement":"%fuji:pos%"},{"regex":"((https?)://[^\\s/$.?#].\\S*)","replacement":"<underline><blue><hover:show_text:'$1'><click:open_url:'$1'>$1</click></hover></blue></underline>"}]
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **mention_player**
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> If you insert `Steve` in chat message, then the player named `Steve` will get audio mention.
>>>>
>>>> </td></tr></table>
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> You can query all the `sound identifier` using `/playsound ...` command.
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "sound": "entity.experience_orb.pickup"
>>>> ```
>>>> 
>>>> </td></tr></table>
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
>>>> <table><tr><td>
>>>> 
>>>> The sound repeat count.
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "repeat_count": 3
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> The interval between each repeat.
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "interval_ms": 1000
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>> 
>>>> **display**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> You can insert `item`, `inv` and `ender` in message to `display` something with other players.
>>>> 
>>>> 
>>>> 
>>>> Placeholder:
>>>> 
>>>> - %fuji:item%
>>>> 
>>>> - %fuji:inv%
>>>> 
>>>> - %fuji:ender%
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> For each display data, how long should we save in the memory.
>>>> 
>>>> Note that if a player shares its inventory items, then fuji will save a copy of his inventory data in the memory.
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "expiration_duration_s": 3600
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>> 
>>>> **history**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> New joined players can see the historical chat messages.
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> How many chat messages should we save, so that we can send for a new-joined player.
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "buffer_size": 50
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>> 
>>>> **spy**
>>>> 
>>>> ```json
>>>> "output_unparsed_message_into_console": false
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **placeholder**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provides some extra `placeholder`.
>>> 
>>> 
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
>>> - %fuji:health_bar% -> shows the health bar of the player
>>> 
>>> - %fuji:rotate hello% -> rotate the "hello" string each time.
>>> 
>>> - %fuji:has_permission <permission>% -> check luckperms permission
>>> 
>>> - %fuji:get_meta <meta>% -> get luckperms meta
>>> 
>>> - %fuji:random_player% -> get a random player from online players
>>> 
>>> - %fuji:random <min> <max>% -> get a random number
>>> 
>>> - %fuji:escape <placeholer-name>% -> escape a placeholder.
>>> 
>>>   You can use multi-level escape in a convenient way: `%fuji:escape player:name%` = `%fuji:escape player:name 1`
>>> 
>>> - %fuji:date% -> You can use custom `date formatter`: `%fuji:date HH:MM`
>>> 
>>>   See also: https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html
>>> 
>>> 
>>> 
>>> Tips:
>>> 
>>> - You can also use [the default available placeholders](https://placeholders.pb4.eu/user/default-placeholders/) in anywhere. (Yeah, you can use `placeholder` in the `en_us.json` language file, it works)
>>> 
>>> - There are some mods also provides extra placeholders, see: [other mods that provides extra placeholders](https://placeholders.pb4.eu/user/mod-placeholders/)
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **motd**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module customs your MOTD in server-list.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> Fuji will `randomly` pick a motd each time the player refresh server list.
>>> 
>>> 
>>> 
>>> Tips:
>>> 
>>> - You may need to enable `placeholder` to support some placeholders.
>>>
>>> 
>>> 
>>> ```json
>>> "list": ["<gradient:#FF66B2:#FFB5CC>Pure Survival %server:version% / Up %server:uptime% ❤ Discord Group XXX</gradient><newline><gradient:#99CCFF:#BBDFFF>%fuji:server_playtime%🔥 %fuji:server_mined%⛏ %fuji:server_placed%🔳 %fuji:server_killed%🗡 %fuji:server_moved%🌍"]
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>>>> **icon**
>>>>  `module`
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **nametag**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> Provides nametag custom.
>>> 
>>> 
>>> 
>>> Example 1:
>>> 
>>> Set `background` to standard BLUE
>>> 
>>> ```
>>> 
>>> "background": -16776961
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> Example 2:
>>> 
>>> Set `half transparency`
>>> 
>>> ```
>>> 
>>> "text_opacity": 128
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> Example 3:
>>> 
>>> Scale the whole size of text into double
>>> 
>>> ```
>>> 
>>> "scale": {
>>> 
>>>   "x": 2.0,
>>> 
>>>   "y": 2.0,
>>> 
>>>   "z": 2.0
>>> 
>>> },
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> - Minecraft display entity: https://minecraft.wiki/w/Display
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "update_cron": "* * * ? * *"
>>> ```
>>> 
>>> 
>>>> **style**
>>>> 
>>>> ```json
>>>> "text": "<#B1B2FF>%fuji:player_playtime%🔥 %fuji:player_mined%⛏ %fuji:player_placed%🔳 %fuji:player_killed%🗡 %fuji:player_moved%🌍\n<dark_green>%player:displayname_visual%"
>>>> ```
>>>> 
>>>> 
>>>>> **offset**
>>>>> 
>>>>> ```json
>>>>> "x": 0.0
>>>>> ```
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "y": 0.2
>>>>> ```
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "z": 0.0
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **size**
>>>>> 
>>>>> ```json
>>>>> "height": 0.0
>>>>> ```
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "width": 0.0
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **scale**
>>>>> 
>>>>> ```json
>>>>> "x": 1.0
>>>>> ```
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "y": 1.0
>>>>> ```
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "z": 1.0
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **brightness**
>>>>> 
>>>>> ```json
>>>>> "override_brightness": false
>>>>> ```
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "block": 15
>>>>> ```
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "sky": 15
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **shadow**
>>>>> 
>>>>> ```json
>>>>> "shadow": false
>>>>> ```
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "shadow_radius": 0.0
>>>>> ```
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "shadow_strength": 1.0
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **color**
>>>>> 
>>>>> ```json
>>>>> "background": 1073741824
>>>>> ```
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "text_opacity": "-1"
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>> 
>>>> **render**
>>>> 
>>>> ```json
>>>> "see_through_blocks": false
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "view_range": 1.0
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **tab_list**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provides tab-list custom.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "update_cron": "* * * ? * *"
>>> ```
>>> 
>>> 
>>>> **style**
>>>> 
>>>> ```json
>>>> "header": ["<#FFA1F5>PlayerList<newline>------%server:online%/%server:max_players%------"]
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "body": ["<rainbow>%player:displayname_visual%"]
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "footer": ["<#FFA1F5>-----------------<newline>TPS: %server:tps_colored% PING: %player:ping_colored%<newline><rainbow>Memory: %server:used_ram%/%server:max_ram% MB<newline>%fuji:rotate Welcome to the server. %"]
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **sort**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> If enable this moudle, the `player names` in `tab list` will be sorted by `weight`.
>>>> 
>>>> 
>>>> 
>>>> You can set sort `weight` for a group using `/lp group default meta set fuji.tab_list.sort.weight 1` to set weight to 1.
>>>> 
>>>> You can set sort `weight` for a player using `/lp user Steve meta set fuji.tab_list.sort.weight 2`
>>>> 
>>>> The default weight is 0, the range of weight is [0, 675], which means you can set at most 676 sort groups.
>>>> 
>>>> After you set a new `weight`, you should issue `/fuji reload` or re-connect to refresh the tab-list.
>>>> 
>>>> 
>>>> 
>>>> Issue:
>>>> 
>>>> - The `tab list` sort method is client-side decided. So the workaround is to send dummy-player entry to the client-side, and hide the real entry in client-side's tablist.
>>>> 
>>>>   In this case, the client-side will find that, all `command target selector` will display the dummy-entry.
>>>> 
>>>>   And you can see the dummy-entry in client-side's `Player Reporting` UI.
>>>> 
>>>> 
>>>> 
>>>> Note:
>>>> 
>>>> - The dummy-entry is just an entry listed in `tab list`, when the client ask the server tab list, the server lie with the dummy-entry list.
>>>> 
>>>>   There is not a real player entity in the server side, so no extra performance problem.
>>>> 
>>>> - The sync method is event-based, and cached, so the performance is good.
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>>>> **sync_game_profile**
>>>>>  `module`
>>>>> 
>>>>> ```json
>>>>> "enable": true
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>> 
>>>> **faker**
>>>>  `module`
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>>>> **ping**
>>>>> 
>>>>> ```json
>>>>> "min_ping": 15
>>>>> ```
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "max_ping": 35
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>> 
>> 
>>> **tpa**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> Command:
>>> 
>>> - /tpa
>>> 
>>> - /tpahere
>>> 
>>> - /tpaacept
>>> 
>>> - /tpadeny
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> Tpa request expiration duration. unit is second
>>>
>>> 
>>> 
>>> ```json
>>> "timeout": 300
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>> 
>>> **back**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> Command: /back
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> If the player's teleportation destination is close enough, we ignore this telepotation.
>>>
>>> 
>>> 
>>> ```json
>>> "ignore_distance": 32.0
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>> 
>>> **home**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> Command: /home
>>> 
>>> 
>>> 
>>> Meta:
>>> 
>>> - Integer `fuji.home.home_limit` # The home number per player limit.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **pvp**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> Command: /pvp
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **afk**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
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
>>> Command: /afk
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> - There is no protect for a `afk player`
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> The tab-name format when a player is afk
>>>
>>> 
>>> 
>>> ```json
>>> "format": "<gray>[AFK] %player:displayname_visual%"
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>>>> **afk_checker**
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> The cron to define how the afk_checker is triggered.
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "cron": "0 0/5 * ? * *"
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>> 
>>>> **afk_event**
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Execute commands on afk evnets.
>>>> 
>>>> 
>>>> 
>>>> Example 1: kick the player if he enters afk state.
>>>> 
>>>> ```
>>>> 
>>>> "on_enter_afk": [
>>>> 
>>>>   "send-broadcast <gold>Player %player:name% is now afk",
>>>> 
>>>>   "kick %player:name% You are kicked beacause on afk."
>>>> 
>>>> ]
>>>> 
>>>> ```
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "on_enter_afk": ["send-broadcast <gold>Player %player:name% is now afk"]
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "on_leave_afk": ["send-broadcast <gold>Player %player:name% is no longer afk","effect give %player:name% minecraft:absorption 5 4"]
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **effect**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Afk effects are applied if a player enters afk state.
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Immune to all damage?
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "invulnerable": true
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Can be targeted by a hostile entity ?
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "targetable": false
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Can be moved if in afk state ?
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "moveable": false
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>> 
>> 
>>> **rtp**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> Command: /rtp
>>> 
>>> 
>>> 
>>> Feature:
>>> 
>>> - Per dimension configurable.
>>> 
>>> - Ignore flulid blocks (water, lava...).
>>> 
>>> - Ignore powered snow
>>> 
>>> 
>>> 
>>> Argument:
>>> 
>>> - --dimension: target dimension
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> - It's highly recommended to pre-gen the world chunks. To gen a new chunk during rtp rquires about 2~10 seconds.
>>> 
>>>   If a chunk is pre-gen, then it will be fast.
>>> 
>>> - If you are using rtp in the_end, and the chunks are not generated, then it will be very very slow.
>>> 
>>>   If it's so, you can adjust the range of the_end to a small number.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **setup**
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Teleport setup per dimension. Dimensions that are not in the list will be disabled to rtp.
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "dimension": [{"dimension":"minecraft:overworld","centerX":0,"centerZ":0,"circle":false,"minRange":1000,"maxRange":5000,"minY":-64,"maxY":320,"maxTryTimes":16},{"dimension":"minecraft:the_nether","centerX":0,"centerZ":0,"circle":false,"minRange":1000,"maxRange":5000,"minY":0,"maxY":128,"maxTryTimes":16},{"dimension":"minecraft:the_end","centerX":0,"centerZ":0,"circle":false,"minRange":1000,"maxRange":5000,"minY":0,"maxY":256,"maxTryTimes":16},{"dimension":"fuji:overworld","centerX":0,"centerZ":0,"circle":false,"minRange":1000,"maxRange":5000,"minY":-64,"maxY":320,"maxTryTimes":16},{"dimension":"fuji:the_nether","centerX":0,"centerZ":0,"circle":false,"minRange":1000,"maxRange":5000,"minY":0,"maxY":128,"maxTryTimes":16},{"dimension":"fuji:the_end","centerX":0,"centerZ":0,"circle":false,"minRange":0,"maxRange":48,"minY":0,"maxY":256,"maxTryTimes":16}]
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **works**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> Command: /works
>>> 
>>> 
>>> 
>>> A `work` means a project (a building, a red-stone device ...) that crafted by a player.
>>> 
>>> 
>>> 
>>> `work` types:
>>> 
>>> - `Non-production work`: the project don't produce any resource (e.g. bone, string, coal).
>>> 
>>> - `Production work`: the project produce some resource.
>>> 
>>>      For a production-work, fuji provides the `production sample` to count the `hopper` and `minecart-hopper`
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> - You can use the `production counter` provided by `production work` to sample the output.
>>> 
>>> - This module works with `carpet-fabric`'s `hopper counter`. You can use both of them at the same time.
>>> 
>>> - The hopper counter provided by this module will not `destroy the item`.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> For a production-work, how long should we sample it ?
>>>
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
>>> 
>>> For a production-work, how large the radius should we considered as the work's production
>>>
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
>>> 
>>> For a production-work, we only display the topN output items
>>>
>>> 
>>> 
>>> ```json
>>> "sample_counter_top_n": 20
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>> 
>>> **deathlog**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> Command: /deathlog
>>> 
>>> 
>>> 
>>> Log player's inventory when he die, so that we can restore his inventory later.
>>> 
>>> 
>>> 
>>> Usage:
>>> 
>>> - If you want to query the death logs for player `Steve`: `/deathlog view Steve`
>>> 
>>> - If you want to restore **the death log indexed 0 from `Steve`** for player `Steve`: `/deathlog restore Steve 0 Steve`
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **functional**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provides commands to open `remote functional blocks`.
>>> 
>>> 
>>> 
>>> Functional blocks:
>>> 
>>> - /workbench
>>> 
>>> - /enchantment
>>> 
>>> - /grindstone
>>> 
>>> - /stonecutter
>>> 
>>> - /anvil
>>> 
>>> - /cartography
>>> 
>>> - /enderchest
>>> 
>>> - /smithing
>>> 
>>> - /loom
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **workbench**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /workbenc
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **enchantment**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /enchantment
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>>>> **override_power**
>>>>>  `module`
>>>>> 
>>>>> ```json
>>>>> "enable": true
>>>>> ```
>>>>> 
>>>>> 
>>>>> <table><tr><td>
>>>>> 
>>>>> How many power providers for the opened enchant table.
>>>>> 
>>>>> For a max level of enchant table, it requires 15 power providers.
>>>>>
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "power_provider_amount": 15
>>>>> ```
>>>>> 
>>>>> </td></tr></table>
>>>>> 
>>>>> 
>>>> 
>>> 
>>>> **grindstone**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /grindstone
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **stonecutter**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /stonecutter
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **anvil**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /anvil
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **cartography**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /cartography
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **enderchest**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /enderchest
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **smithing**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /smithing
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **loom**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /loom
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **system_message**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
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
>>> - ... (and more other system messages)
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> - Some messages in `en_us.json` are only used in the client-side, so you may more interested in keys that start with `multiplayer.`
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> The language keys to modify.
>>>
>>> 
>>> 
>>> ```json
>>> "key2value": {"multiplayer.player.left":"<dark_gray>%s leeeeeeeeft the game","multiplayer.disconnect.server_shutdown":"Server closeeeeeeeed","multiplayer.player.joined":"<rainbow>+ %s","multiplayer.disconnect.not_whitelisted":"<rainbow>Please apply a whitelist first!","death.attack.explosion.player":"<rainbow>%1$s booooooom because of %2$s","commands.seed.success":"<rainbow> Seeeeeeeeeeed: %s"}
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **cleaner**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> The cleaner to clean `item` and `entity` automatically.
>>> 
>>> 
>>> 
>>> Since the vanilla minecraft also has a `cleaner` to remove the item stack in the ground, so it's recommended to only use this module to `clean` some `weak-loading entities`, like: the sand item stack ...
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> The job used to trigger `/cleaner clean`.
>>> 
>>> 
>>> 
>>> - The `cleaner clean` will only be triggered by the job.
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> - If the `cleaner` cleans nothing, then it will keep silent. (Which means you will not see any message in console, or in-game chat)
>>>
>>> 
>>> 
>>> ```json
>>> "cron": "0 * * ? * * *"
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> The `key` is `translatable key`, which you can query in [en_us.json language file in minecraft 1.21](https://github.com/sakurawald/fuji-fabric/blob/dev/.github/files/en_us.json).
>>> 
>>>   - The translable key of `entity` starts with `entity.minecraft`.
>>> 
>>>   - The translable key of `item` starts with `item.minecraft` and `block.minecraft`.
>>> 
>>> 
>>> 
>>> The `age` is the existence time of the `entity`, the unit of `age` is `game tick`, which means `20 age` = `20 ticks` = `1 second`.
>>> 
>>> 
>>> 
>>> Example 1: If you want to clean the `sand` item which exsits more than 60 seconds, you can write `"block.minecraft.sand": 1200`.
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> - The `cleaner` will only `remove` the `entities` whose `translatable key` equals `key`, and `age` >= `the defined age`. (And the `entity` must not in the `ignore` list)
>>> 
>>> - Hover your mosue on the `cleaner broadcast`, you can see waht is been removed.
>>>
>>> 
>>> 
>>> ```json
>>> "key2age": {"block.minecraft.sand":1200,"item.minecraft.ender_pearl":1200,"block.minecraft.white_carpet":1200,"block.minecraft.cobblestone":1200}
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>>> **ignore**
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Entities match the `ignore list` will not be `cleaned`.
>>>> 
>>>> 
>>>> 
>>>> The `cleaner` will always ignore the following types:
>>>> 
>>>> - player
>>>> 
>>>> - any block attached entity (e.g. leash_knot)
>>>> 
>>>> - any vehicle entity (e.g. minecart, boat ...)
>>>> 
>>>> 
>>>> 
>>>> Note:
>>>> 
>>>> - The `item entity` = item stack dropped in the ground
>>>> 
>>>> - The `living entity` = pig, sheep, zombie, villager ...
>>>>
>>>> </td></tr></table>
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Should we ignore all `item entity`.
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "ignoreItemEntity": false
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Should we ignore all `living entity`.
>>>> 
>>>> If you want the `cleaner` to remove `monster` or `animals`, you should enable this option.
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "ignoreLivingEntity": true
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Should we ignore named entity. (With name tag, or name changed by anvil.)
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "ignoreNamedEntity": true
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Like entity riding in some other entity, e.g. minecraft, pig or spider
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "ignoreEntityWithVehicle": true
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Contrary to above.
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "ignoreEntityWithPassengers": true
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>>> ```json
>>>> "ignoreGlowingEntity": true
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "ignoreLeashedEntity": true
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **command_scheduler**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provides scheduler for auto-run jobs.
>>> 
>>> 
>>> 
>>> You can add schedule jobs by `cron expression`, set the random command-list to be executed.
>>> 
>>> 
>>> 
>>> Command:
>>> 
>>> - /command-scheduler
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **command_permission**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> 
>>> 
>>> Background:
>>> 
>>>   The vanilla minecraft use a command system called `brigadier`.
>>> 
>>>   All the commands are `registered`, `parsed` and `executed` by `brigadier`.
>>> 
>>> 
>>> 
>>>   In this system, all commands are build into a tree strucutre.
>>> 
>>> 
>>> 
>>>   For example, like the command `/gamemode creative Steve` is composed by 3 `command node`:
>>> 
>>>   - `literal command node` -> "gamemode"
>>> 
>>>   - `argument command node` -> a valid gamemode
>>> 
>>>   - `argument command node` -> a valid player
>>> 
>>> 
>>> 
>>>   And the `command node path` stands the `tree node path`.
>>> 
>>>   For `/gamemode creative Steve`, the path is ["gamemode", "gamemode", "target"].
>>> 
>>> 
>>> 
>>>   You can query a command path using `/lp group default permission set fuji.permission...` way.
>>> 
>>> 
>>> 
>>>   Also, each `command node` has its `requirement`, which is a condition to check if the `command user` can use the `command node`.
>>> 
>>> 
>>> 
>>> This module can `override` the `requirement` of a `command node` into a `permission` with prefix `fuji.permission.<command_node_path>`.
>>> 
>>> 
>>> 
>>> See [permission](https://github.com/sakurawald/fuji-fabric/wiki/Permission)
>>> 
>>> 
>>> 
>>> Example 1: let everyone use `/op` -> `/lp group default permission set fuji.permission.op true`
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **command_rewrite**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provides command rewrite, so that you can use `regex language` to rewrite the `command line` a player issued.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "regex": [{"regex":"home","replacement":"home tp default"}]
>>> ```
>>> 
>>> 
>> 
>>> **command_alias**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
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
>>> The format is: `source command node path` and `destination command node path`
>>>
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
>>> **command_attachment**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> Allows you to `attch` commands to `item stack` !
>>> 
>>> 
>>> 
>>> Command: /command-attachment
>>> 
>>> 
>>> 
>>> Argument:
>>> 
>>> - --interactType
>>> 
>>> - --executeAsType
>>> 
>>> - --maxUseTimes
>>> 
>>> - --destroyItem
>>> 
>>> 
>>> 
>>> Example 1:
>>> 
>>> Create a magic-stick, which will heal the player when left-click/right-click it.
>>> 
>>> ```
>>> 
>>> Hold a `stick` item in your main hand.
>>> 
>>> Issue command: /command-attachment attach-one heal
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> Example 2:
>>> 
>>> Create a magic-stick, give you dimaond when left click (with use limit 3 times), give you gold when right click (with use limit 5 times).
>>> 
>>> ```
>>> 
>>> Hold a `stick` item in your main hand.
>>> 
>>> Issue command: /command-attachment attach-one --maxUseTimes 3 --interactType LEFT give %player:name% minecraft:diamond 1
>>> 
>>> Issue command: /command-attachment attach-one --maxUseTimes 5 --interactType RIGHT give %player:name% minecraft:gold_ingot 1
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> Example 3: query the `attached commands` in the mainhand item. -> `/command-attachment query`
>>> 
>>> 
>>> 
>>> Example 4: a magic-stick, each click gives you an apple, don't destory if run out the times.
>>> 
>>> ```
>>> 
>>> Issue command: /command-attachment attach-one --maxUseTimes 3 --destroyItem false give %player:name% minecraft:apple 1
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> Example 5: a magic-stick, which teleports the player to a specific destination.
>>> 
>>> ```
>>> 
>>> Issue command: /command-attachment attach-one execute in minecraft:overworld run teleport %player:name% 0 64 0
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> Tips:
>>> 
>>> - You can sue `attached commands` to create some `magic items`: give player items, teleport player to target destination, execute routine commands, and more...
>>> 
>>> 
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> - If you hold `stick * 64` in your mainhand, then all the sticks share the same `attached commands`.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **command_interactive**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module allows you to write commands in `sign block`.
>>> 
>>> 
>>> 
>>> Example 1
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
>>> - You need to press `shift + right click` to edit an `interactive sign`
>>> 
>>> - The command is executed as `the player in the console`. (Not executed as the console)
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **command_warmup**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provides `warmup` for `command usage`.
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> - `command warmup` is before `command usage`, while `command cooldown` is after `command usage`.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> See `command_cooldown module`
>>>
>>> 
>>> 
>>> ```json
>>> "regex2ms": {"back":3000}
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **command_cooldown**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provides a cooldown for command usage.
>>> 
>>> 
>>> 
>>> Use-case: use this module to avoid some heavy cost commands.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> Use `regex language` to define issued command cooldown.
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> - For each player, each command has its cooldown.
>>> 
>>> - Some other useful information about `regex language`.
>>> 
>>>     See regex editor:
>>> 
>>>     - https://regexr.com/
>>> 
>>>     - https://regex101.com/
>>> 
>>> 
>>> 
>>>     See regex tutorial:
>>> 
>>>     - https://www.youtube.com/watch?v=sXQxhojSdZM
>>> 
>>>     - https://www.youtube.com/watch?v=rhzKDrUiJVk
>>>
>>> 
>>> 
>>> ```json
>>> "regex2ms": {"download\\s*":120000,"rw tp (overworld|the_nether|the_end)":120000,"chunks\\s*":60000}
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **command_toolbox**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provies some `simple` commands.
>>> 
>>> We said a `command` is `simple` since its puporse is not big enough to be a standalone `facility`.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **bed**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> This module provides `/bed` command, which teleports the player to his bed.
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **extinguish**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /extinguish
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **feed**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /feed
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **fly**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /fly
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **god**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /god
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **hat**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /had
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **sit**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> This module provides `/sit` command, and the ability to sit by right-click any chair.
>>>> 
>>>> 
>>>> 
>>>> Command: /sit
>>>> 
>>>> 
>>>> 
>>>> Note:
>>>> 
>>>> - You can only right-click to sit on the ChairBlock/SlabBlock.
>>>> 
>>>> - You can sit on any block using `/sit` command, like, sitting on the bed...
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "allow_right_click_sit": true
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "allow_sneaking_to_sit": false
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "require_empty_hand_to_sit": false
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "require_no_opaque_block_above_to_sit": false
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "max_distance_to_sit": -1
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **heal**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /heal
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **lore**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Allows you to custom lore in your hand.
>>>> 
>>>> 
>>>> 
>>>> Command: /lore
>>>> 
>>>> 
>>>> 
>>>> Example 1: `/lore set <rainbow>the first line<newline><bold><green>the second`
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **more**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /more
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **ping**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /ping
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **realname**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /realname
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **nickname**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /nickname
>>>> 
>>>> 
>>>> 
>>>> Tips:
>>>> 
>>>> - You can query real name using `realname module`
>>>> 
>>>> - To show the `nickname`, you need to use `%player:displayname%` or `%player:displayname_visual%` placeholders.
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **repair**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /repair
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **reply**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> This module provides `/reply` command, which replys the recent player who `/msg` you
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **seen**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /seen
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **suicide**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /suicide
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **top**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /top
>>>> 
>>>> 
>>>> 
>>>> Go up to the ground conveniently !
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **send_message**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /send-message
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **send_broadcast**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /send-broadcast
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **send_actionbar**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /send-actionbar
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **send_title**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /send-title
>>>> 
>>>> 
>>>> 
>>>> Argument:
>>>> 
>>>> - --mainTitle
>>>> 
>>>> - --subTitle
>>>> 
>>>> - --fadeInTicks
>>>> 
>>>> - --stayTicks
>>>> 
>>>> - --fadeOutTIcks
>>>> 
>>>> 
>>>> 
>>>> Example 1: `/send-title SakuraWald --mainTitle "<rainbow>Hello" --subTitle "<blue>World" --fadeInTicks 60 --stayTicks 60 --fadeOutTicks 60`
>>>> 
>>>> 
>>>> 
>>>> Example 2: `/foreach send-title SakuraWald --mainTitle "<rainbow>Hello %player:name%"`
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **send_toast**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /send-toast
>>>> 
>>>> 
>>>> 
>>>> Argument:
>>>> 
>>>> - --icon
>>>> 
>>>> - --toastType
>>>> 
>>>> 
>>>> 
>>>> Example 1: `/send-toast Steve --icon minecraft:golden_axe --toastType GOAL <rainbow> hello %player:name%`
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **trashcan**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /trashcan
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **tppos**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> The unified teleport command.
>>>> 
>>>> 
>>>> 
>>>> Argument:
>>>> 
>>>> - --dimension: target dimension
>>>> 
>>>> - --x: target x
>>>> 
>>>> - --y: target y
>>>> 
>>>> - --z: target z
>>>> 
>>>> - --yaw: target yaw
>>>> 
>>>> - --pitch: target pitch
>>>> 
>>>> - --centerX: centerX for rtp
>>>> 
>>>> - --centerZ: centerZ for rtp
>>>> 
>>>> - --circle: rtp shape, circle or rectangle
>>>> 
>>>> - --minRange: rtp min range
>>>> 
>>>> - --maxRange: rtp max range
>>>> 
>>>> - --minY: rtp min Y
>>>> 
>>>> - --maxY: rtp max Y
>>>> 
>>>> - --maxTryTimes: rtp max try times.
>>>> 
>>>> 
>>>> 
>>>> Note:
>>>> 
>>>> - If you specify the `--x`, `--y` or `--z` argument, then the command will teleport to a `fix position`, or else to `random position`.
>>>> 
>>>> 
>>>> 
>>>> Command: /tppos
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **warp**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /warp
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **burn**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /burn
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **help_op**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /helpop
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **near**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /near
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **jump**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /jump
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **compass**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Command: /compass
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **command_spy**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> log command issue into the console.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **command_event**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module allows the `server` to execute commands after an `event` occurs.
>>> 
>>> 
>>> 
>>> Example 1:
>>> 
>>> Let's say you want to send broadcast and set random spawnpoint of a newbie player.
>>> 
>>> You can write the command list in player first join event
>>> 
>>> ```
>>> 
>>> "on_player_first_joined": {
>>> 
>>>   "command_list": [
>>> 
>>>     "send-broadcast <light_purple>Welcome new player %player:name% to join us!",
>>> 
>>>     "execute as %player:name% run rtp",
>>> 
>>>     "delay 10 spawnpoint %player:name%"
>>> 
>>>   ]
>>> 
>>> },
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> Example 2:
>>> 
>>> You want to give a `kit` to a newbie player.
>>> 
>>> ```
>>> 
>>> "on_player_first_joined": {
>>> 
>>>   "command_list": [
>>> 
>>>     "kit give %player:name% <kit-name>"
>>> 
>>>   ]
>>> 
>>> },
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> - You can use placeholders provided by `placeholder module`.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **event**
>>>> 
>>>>> **on_player_death**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["send-message %player:name% you just die."]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **after_player_break_block**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["send-message %player:name% you just break a block.","experience add %player:name% %fuji:random 2 8%"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **after_player_place_block**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["send-message %player:name% you just place a block."]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **after_player_respawn**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["give %player:name% minecraft:apple 8"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **after_player_change_world**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["send-message %player:name% You are in %world:id% now!"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **on_player_first_joined**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["send-broadcast <rainbow>welcome new player %player:name% to join us!"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **on_player_joined**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["send-message %player:name% welcome to the server."]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **on_player_left**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["send-broadcast %player:name% left the server."]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>> 
>> 
>>> **world**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module allows you to create extra `dimension` of a specific `dimension type`.
>>> 
>>> 
>>> 
>>> Command: /world
>>> 
>>> 
>>> 
>>> Example 1
>>> 
>>> To create another the_nether world: `/world create my_nether minecraft:the_nether`
>>> 
>>>   - This will create anohter `dimension` named `fuji:my_nether`, whose `dimension type` is `minecraft:the_nether`
>>> 
>>> 
>>> 
>>> Example 2
>>> 
>>> Delete the extra dimension: `/world delete fuji:my_nether`
>>> 
>>> 
>>> 
>>> Example 3
>>> 
>>> Reset the extra dimension with random seed: `/world reset fuji:my_nether`
>>> 
>>> 
>>> 
>>> Tips:
>>> 
>>> - The `/world tp` command use the `setup` list defined by `rtp module`.
>>> 
>>> - If you want to run `/world reset ...` command automatically, just use `command scheduler module`
>>> 
>>> 
>>> 
>>> Note:
>>> 
>>> - What is the difference between `world`, `dimension` and `dimension type` ?
>>> 
>>>   Well, in the early stage of minecraft, it only support single-dimension, which means `1 world` only contains `1 dimension`.
>>> 
>>>   And now, `1 world` can support `multi dimension`. Sometimes, you will see `world` and `dimension` means the same thing.
>>> 
>>>   But clearer, we say: 1 `world` can contains 1 or more `dimension`, and each `dimension` has its `dimension type`.
>>> 
>>> 
>>> 
>>>   Usually, you can say a mod adds `extra dimension type` and `create extra dimension with that dimension type`  instead of `extra world`
>>> 
>>>   See also: https://minecraft.wiki/w/Dimension_definition
>>> 
>>>   See also: https://minecraft.wiki/w/Dimension_type
>>> 
>>> 
>>> 
>>> - In vanilla minecraft, 1 world contains 3 dimensions (minecraft:overworld, minecraft:the_nether, minecraft:the_end)
>>> 
>>>   You can see the `dimension` of a `world` in `world/level.dat` file.
>>> 
>>> - `dimension type` is used to create `dimension`, there are 4 `dimension type` in vanilla minecraft: `minecraft:overworld`, `minecraft:overworld_caves`, `minecraft:the_nether` and `minecraft:the_end`
>>> 
>>> - In order to create extra dimensions of a `dimension type`, you need to at least exist one dimension of that dimension type.
>>> 
>>> - Instead of writing data into the file `world/level.dat`, fuji will load the extra dimensions in game dynamically.
>>> 
>>> - The file `server.properties` is used for the default `world properties` of extra dimensions
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **blacklist**
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> The dimensions in the `blacklist` will not be operated by this module.
>>>> 
>>>> 
>>>> 
>>>> Use `blacklist` to avoid mis-operation.
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "dimension_list": ["minecraft:overworld","minecraft:the_nether","minecraft:the_end"]
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **teleport_warmup**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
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
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> The second to wait before the teleportation.
>>>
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
>>> 
>>> How far should we cancel the teleportation.
>>>
>>> 
>>> 
>>> ```json
>>> "interrupt_distance": 1.0
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>>>> **dimension**
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Only allowed in the following dimensions.
>>>> 
>>>> 
>>>> 
>>>> Note:
>>>> 
>>>>   - Some other mods will add extra `dimension` (like, the mod `the-bumblezone-fabric`). Their dimension portal will work in a different way, so `teleport warmup module` may not compatibility with these mods.
>>>> 
>>>> 
>>>> 
>>>>     In the default options, we only allow teleport warmup works in the `vanilla miencraft` dimensions.
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "list": ["minecraft:overworld","minecraft:the_nether","minecraft:the_end"]
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **top_chunks**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> Command: /chunks
>>> 
>>> 
>>> 
>>> This module provides the `/chunks` command, which shows the `top laggy chunks` in the server.
>>> 
>>> 
>>> 
>>> The output is a score list, each score means a chunk, and how laggy the chunk is. (Large score means more laggy)
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **top**
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> The `top chunks` to show in `/chunks` command
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "rows": 10
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "columns": 10
>>>> ```
>>>> 
>>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> For a chunk, how much the radius used to search `the nearest player` around the chunk.
>>>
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
>>> 
>>> Should we hide the chunk-position for a laggy-chunk?
>>> 
>>> 
>>> 
>>> Hide chunk location to avoid grief or privacy purpose.
>>>
>>> 
>>> 
>>> ```json
>>> "hide_location": true
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> The dict to define how laggy a type(entity/entity_block) should be.
>>> 
>>> 
>>> 
>>> For example:
>>> 
>>> `this.put("entity.minecraft.zombie", 4);` means there are 15 zombies inside a chunk,
>>> 
>>> then the chunk gets score 15 * 4 = 60
>>> 
>>> 
>>> 
>>> Any other types not inside the dict used the score defined for type `default`
>>>
>>> 
>>> 
>>> ```json
>>> "type2score": {"entity.minecraft.armor_stand":10,"block.minecraft.jukebox":35,"block.minecraft.beehive":15,"entity.minecraft.falling_block":10,"entity.minecraft.item":10,"block.minecraft.beacon":35,"entity.minecraft.zoglin":8,"entity.minecraft.vindicator":20,"entity.minecraft.villager":25,"entity.minecraft.bee":15,"block.minecraft.mob_spawner":100,"entity.minecraft.endermite":5,"entity.minecraft.chest_boat":5,"block.minecraft.conduit":40,"entity.minecraft.cow":3,"block.minecraft.piston":10,"block.minecraft.comparator":5,"entity.minecraft.creeper":3,"entity.minecraft.item_frame":3,"entity.minecraft.skeleton":2,"entity.minecraft.cat":8,"entity.minecraft.glow_item_frame":3,"entity.minecraft.player":15,"block.minecraft.trapped_chest":2,"entity.minecraft.zombie":4,"block.minecraft.chest":1,"block.minecraft.dispenser":10,"block.minecraft.furnace":3,"entity.minecraft.zombified_piglin":5,"entity.minecraft.ravager":80,"entity.minecraft.panda":5,"entity.minecraft.tnt":70,"entity.minecraft.chicken":3,"entity.minecraft.piglin":2,"entity.minecraft.spider":2,"default":1,"entity.minecraft.evoker":20,"entity.minecraft.enderman":4,"entity.minecraft.boat":5,"block.minecraft.smoker":3,"entity.minecraft.hopper_minecart":20,"block.minecraft.hopper":8,"entity.minecraft.pillager":20,"entity.minecraft.mooshroom":3,"entity.minecraft.zombie_villager":8,"entity.minecraft.wither":55,"block.minecraft.daylight_detector":25,"block.minecraft.blast_furnace":4,"entity.minecraft.guardian":6,"block.minecraft.dropper":10,"entity.minecraft.drowned":2,"entity.minecraft.sheep":5,"block.minecraft.barrel":1,"entity.minecraft.vex":20,"entity.minecraft.experience_orb":3,"entity.minecraft.wolf":8}
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **skin**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provides player skin management.
>>> 
>>> 
>>> 
>>> Command: /skin
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> The `default skin` used for player who has no skin set.
>>>
>>> 
>>> 
>>> ```json
>>> "default_skin": {"name":"textures","value":"eyJ0aW1lc3RhbXAiOjE1ODYzMjc4ODA1NjYsInByb2ZpbGVJZCI6ImI3MzY3YzA2MjYxYzRlYjBiN2Y3OGY3YzUxNzBiNzQ4IiwicHJvZmlsZU5hbWUiOiJFbXB0eUlyb255Iiwic2lnbmF0dXJlUmVxdWlyZWQiOnRydWUsInRleHR1cmVzIjp7IlNLSU4iOnsidXJsIjoiaHR0cDovL3RleHR1cmVzLm1pbmVjcmFmdC5uZXQvdGV4dHVyZS84NWZmZjI1ZDY2NzIwNmYyZTQ2ZDQ0MmNmMzU4YjNmMWVjMzYxMzgzOTE3NTFiYTZlZGY5NjVmZmM4M2I4NjAzIiwibWV0YWRhdGEiOnsibW9kZWwiOiJzbGltIn19fX0=","signature":"PoUf4TsNx6SVHTWZJ6Iwk3acWyiDk84VeKBVcOeqimaSBAGYKfeuXRTFV8c9IBE9cjsRAVaTGC/mwRfHlcD/rmxeDDOkhsFVidr8UL+91afIO8d+EnyoBghmnbZonqpcjCv+nkxQ5SP93qTDelD3jd8xF1FAU97BBvrx0yK+QNn5rPg2RUGGoUZUg75KlEJds1dNftpHc8IyAHz/FQIywlkohu26ghOqFStjok4WPHD3ok0z7Kwcjk7u58PYf67TkEGnGbmxTUDlNbLmxUqjxCr4NshS+e3y3jRfJN0nP82dbYh/NP2Fx8m7pSMsQtm/Ta2MN7JC0Pm2yvZB/APNoNHVSZZ2SOITbPF/yAkIdHrk+ieCKqDbeuc8TFs2n+6FktYdwPXcqrK266CzlSTPycVZQeyrgrOI+fqU1HwCz+MgdlcsAdAoyuFlFPaVqDesI46YPsSJzA3C3CNhjvuebOn357U9Po82eSFAPYbtBPVNjiNgiqn5l+1x8ZVHImwpGv/toa5/fUyfMmlxijwG/C9gQ4mE+buutMn9nfE1y/AisU/2DWeFBESw3eRAICcmVVi875N8kT+Wja8WsbpDCw+pV2wZC3x3nEdOceAdXtDEb0oy3bQPW3TSZ+Wnp68qwSxjI/aDosqVuyyqqlm+w/irUmNHGL+t7g/kD932g0Q="}
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> <table><tr><td>
>>> 
>>> Random skin for fake-player, if you enable the local skin for fake-player. See: FakePlayerManagerModule
>>>
>>> 
>>> 
>>> ```json
>>> "random_skins": [{"name":"textures","value":"eyJ0aW1lc3RhbXAiOjE1ODYzMjc4ODA1NjYsInByb2ZpbGVJZCI6ImI3MzY3YzA2MjYxYzRlYjBiN2Y3OGY3YzUxNzBiNzQ4IiwicHJvZmlsZU5hbWUiOiJFbXB0eUlyb255Iiwic2lnbmF0dXJlUmVxdWlyZWQiOnRydWUsInRleHR1cmVzIjp7IlNLSU4iOnsidXJsIjoiaHR0cDovL3RleHR1cmVzLm1pbmVjcmFmdC5uZXQvdGV4dHVyZS84NWZmZjI1ZDY2NzIwNmYyZTQ2ZDQ0MmNmMzU4YjNmMWVjMzYxMzgzOTE3NTFiYTZlZGY5NjVmZmM4M2I4NjAzIiwibWV0YWRhdGEiOnsibW9kZWwiOiJzbGltIn19fX0=","signature":"PoUf4TsNx6SVHTWZJ6Iwk3acWyiDk84VeKBVcOeqimaSBAGYKfeuXRTFV8c9IBE9cjsRAVaTGC/mwRfHlcD/rmxeDDOkhsFVidr8UL+91afIO8d+EnyoBghmnbZonqpcjCv+nkxQ5SP93qTDelD3jd8xF1FAU97BBvrx0yK+QNn5rPg2RUGGoUZUg75KlEJds1dNftpHc8IyAHz/FQIywlkohu26ghOqFStjok4WPHD3ok0z7Kwcjk7u58PYf67TkEGnGbmxTUDlNbLmxUqjxCr4NshS+e3y3jRfJN0nP82dbYh/NP2Fx8m7pSMsQtm/Ta2MN7JC0Pm2yvZB/APNoNHVSZZ2SOITbPF/yAkIdHrk+ieCKqDbeuc8TFs2n+6FktYdwPXcqrK266CzlSTPycVZQeyrgrOI+fqU1HwCz+MgdlcsAdAoyuFlFPaVqDesI46YPsSJzA3C3CNhjvuebOn357U9Po82eSFAPYbtBPVNjiNgiqn5l+1x8ZVHImwpGv/toa5/fUyfMmlxijwG/C9gQ4mE+buutMn9nfE1y/AisU/2DWeFBESw3eRAICcmVVi875N8kT+Wja8WsbpDCw+pV2wZC3x3nEdOceAdXtDEb0oy3bQPW3TSZ+Wnp68qwSxjI/aDosqVuyyqqlm+w/irUmNHGL+t7g/kD932g0Q="},{"name":"textures","value":"ewogICJ0aW1lc3RhbXAiIDogMTYyMDIyMDc4MTQyNCwKICAicHJvZmlsZUlkIiA6ICJiYjdjY2E3MTA0MzQ0NDEyOGQzMDg5ZTEzYmRmYWI1OSIsCiAgInByb2ZpbGVOYW1lIiA6ICJsYXVyZW5jaW8zMDMiLAogICJzaWduYXR1cmVSZXF1aXJlZCIgOiB0cnVlLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZjVmMTcyMGM3ODBhNzk1OGI0MWYxNTNlNTA2OWRiNjg2MWJkMjgxYmU0MzJlN2JjNzk0MTE0YTdmNGVjNTJmZCIsCiAgICAgICJtZXRhZGF0YSIgOiB7CiAgICAgICAgIm1vZGVsIiA6ICJzbGltIgogICAgICB9CiAgICB9CiAgfQp9","signature":"olnQih89nZxKFe0UzWiXU8+wlndGBClUqXxAabwEm6j15SZH9ue7Xd2OM2kRKBiHoqbT+2TSg4xG7cBeAeapVN4vpRP5NPujERl/JI41jYNhMb+DmskreS59fh0QfZPAxOpj/rmmAJVfNN1QblxRM3wlMGaEgS5TH9HfeehgLrBaaDM8/JAgnas4Yh6L0uRoNebjXHrhqgguVBMF3xsWpvpAPCzQCYX2vjCCF3WtOEy7EEUF4u5Lo4teQhr9yfnYGBc/ktE4I0MByqTaKrLqvF45n4jOShPP0RcmLh9JpOXyrScRuaUDhQ8bd8xhkWEb94HMzwznvDLNh1/nbNybCMb5GydYf51hJVfqjU5TMWID71F8FTTBJrCZDBRESFIP+QZ3czYP+urgzmfLgDmcoPIukMaHWLU6qFpTF0QazAgF4u5Fe4J6QEZSyZz0B2kqQG3vN1dXxLgHItjQbEeceChNYNjuZFOTleXzpYkg5/4Zqy6Oek3bMscTYY7IPBV56WiO8eGw5JYMfyDeM3iyh4ZxLEC3HDRtOTBHo7WxWPR/AUOU9HP9CdmKQbGThGAUuqlqRJzbg5XNRvKIcnngI329VZV5RmAnt+G5Vfy6uqBagpMQZ3720PXPG6H5q4SBuXmHt1ccKgJvQv9lTh20EymuIALTnCodr8qDbnRfdrI="},{"name":"textures","value":"ewogICJ0aW1lc3RhbXAiIDogMTYzODY4MjMwMjQ3MSwKICAicHJvZmlsZUlkIiA6ICI0ZjU2ZTg2ODk2OGU0ZWEwYmNjM2M2NzRlNzQ3ODdjOCIsCiAgInByb2ZpbGVOYW1lIiA6ICJDVUNGTDE1IiwKICAic2lnbmF0dXJlUmVxdWlyZWQiIDogdHJ1ZSwKICAidGV4dHVyZXMiIDogewogICAgIlNLSU4iIDogewogICAgICAidXJsIiA6ICJodHRwOi8vdGV4dHVyZXMubWluZWNyYWZ0Lm5ldC90ZXh0dXJlLzE0YjRlODI2OTJiOWRjYmY2YzEyOTJkNjJiNzMxN2MxMjRjNGMzOTQ2Y2FiMjFlY2E4NDJiNDJlNzBmMGMwMjIiLAogICAgICAibWV0YWRhdGEiIDogewogICAgICAgICJtb2RlbCIgOiAic2xpbSIKICAgICAgfQogICAgfQogIH0KfQ==","signature":"renIrkVFQUor3+5AeDYOcGtUnUpdk9/i5ANWFGCBTSVZjeKQ/t5xDEe9kqwsWawR/55N2+1Db2c7lIpHpJ4cGqtG7BzTm+TZNUgSOu0rG27DwxheiuGbYSMm/lQSiNi7FvRlhLXuxsYZ0nHhXKoeG4xW5PXaE/zjXeXR1hffnfR/ROanmK/m2nIbkfPo59wjc+ZTF3nxhX+tGay+7dy/Y6xqhyZ4ZnM1a9+z8hC8ERgXzUUczfhRaDPQcv9dEdpyQhlfJyEV6r6NBSpBVVNaZ2bGs+VyxrRVtr/nXigps1KtFXH3j+gBiNYJWu7LpDS+1DTezlP9qkbDUPSKuO1O913GDRdJxdcVn7HGYD3W6yGB0r6sDBvb7RYESMzafRIFbBjhJrJFi3/aQjxTuFSc66bUkDqNBGYQcXyUXP1wEuB22mwQABv2OZiFdXMMRDniSZvPsxoriDdAS+umHcrAgTApu13xLyJJa8tFBD9rpGxDDoUbnNJdzZSpjrgfu38Kgpa3pW45HY21eSOubQNdz7qBTBmQwVViuVoAqH9mM/HqeIrGzwdRJaOH3GsZRofr4zh9HVc+5o02W72d39BskA56ae8zjGza9sF1jhkgiaW1NH/zuu7LnfujjvvMcczrddv8P1r7yqsIwUrP0ObB+ylsCsrb6mAV5uqXuklS7e4="},{"name":"textures","value":"ewogICJ0aW1lc3RhbXAiIDogMTY0Nzg5MjUwMzUyMywKICAicHJvZmlsZUlkIiA6ICIxN2Q0ODA1ZDRmMTA0YTA5OWRiYzJmNzYzMDNjYmRkZiIsCiAgInByb2ZpbGVOYW1lIiA6ICJnaWZ0bWV0b25uZXMiLAogICJzaWduYXR1cmVSZXF1aXJlZCIgOiB0cnVlLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNmQ4MDU0OWEyNTJjYzI4ODJhNDUxMDc4NTUxMTNhMTg0NzJlNmI1YTVjNjE2YjI4NTc2Yjk4MjVjNDUzZGMzZSIsCiAgICAgICJtZXRhZGF0YSIgOiB7CiAgICAgICAgIm1vZGVsIiA6ICJzbGltIgogICAgICB9CiAgICB9CiAgfQp9","signature":"LtRvG/OteephxnjkSQfrdfbDUWUhoG1p4L2pIit1e7KF0UV/5BjgzfQUt+MXRrmJTGQVoJCZzHt+VFHT9UL1ptguabvM6sbBWaVmg7RPo1KKBYkmai+dP5ceCXPA2StVogKN+JjRwNF6Paw850IVha6h90It2VRk43/IbMzdSyTnMIH92WLb93BvENYX00yRCJY/m48tYECibH6FtX6vgqK6UgOgNVqW0g6Otuwx2Z4Pi0xUHn6i9gCayPrWSg6Y7cVQ5pM49t1A9tfN+Kt4J+sB63Ez0LSws3y/5MP/8sFUBQXKaZYpATK5dmBohZao9wroX9Ni9sADzPcGF3XAcHXZjRr2Qk6Y0AsukuAlXMPlDWFGxnVK+jElwcGEsx8g8cK5iufAuDAQLQSUJ6vgBUE8DndEfL+l8LpebRlgMT4kZIn75ZbhY4BU2zvs/fUp3mPhQjjkrTMqwofDFj6YxnZksUi+qwEIcRc3ysoFl6phMN5n2mRV6616l6DTSh6y7Vd6tT4s6UsfWlFUwC0gdaPrU0CSX96Afk+BSVceh6qxs0IJVBn1bBe0uDTwK1a3yUOMXvjosG0L8jzpNY7sGE6ybwHUxPMaNIilqvnhO2NdSgsNHVLlYHzh0jUMs5ap4U+9fAEYYr0OpkqgZ7l6aQeV4ME96RrGqZmEkxJPjas="},{"name":"textures","value":"eyJ0aW1lc3RhbXAiOjE1ODc4MDcxMTkyNzEsInByb2ZpbGVJZCI6IjIzZjFhNTlmNDY5YjQzZGRiZGI1MzdiZmVjMTA0NzFmIiwicHJvZmlsZU5hbWUiOiIyODA3Iiwic2lnbmF0dXJlUmVxdWlyZWQiOnRydWUsInRleHR1cmVzIjp7IlNLSU4iOnsidXJsIjoiaHR0cDovL3RleHR1cmVzLm1pbmVjcmFmdC5uZXQvdGV4dHVyZS9iMjI4MTk0OWZlZDc2M2Q3OWYwODZiNGU4MjE0ZGVjNTdiZDM4NzgzODhkOTJmYWQ4NmRjMzQxNzE2MWNkYjJkIiwibWV0YWRhdGEiOnsibW9kZWwiOiJzbGltIn19fX0=","signature":"N/b/lSK6Y3Wqm4lTj47YHbec9yVAj7XmDjfWhVAa033UNA30U8o+2pTY0aVDAzFut624iC3xjqMzBlXt7SczsT0w8EV+MnW51V6aPlanj5SQ6zVwB20TdhhAzBNvIQbvo4x4BL99ZpyBJMBRcCVEehjaD3rgshBxH6t2z7WzzYM1cij/5egedjhm8ek8DMdYYakN6DWIOWDv05VQSiWRMhitSI2sqJMTYKaJcLph7/56Ke5zRNtA2mwEcdB+GnDPkeEINzx3A0WG/vOS3iYL8L4T5Dv1GzBlq9s10R1K4Ks5TQLhVJ4Rp2S4COLvvWsgREHQVf6NEIOG2ww4wqTi/xmHni2d6TM9K+vtLSBE7umEvLeOzp8oqbQvtD1ipa0iatR8lEXU1bcGITtwZi+i+zLeOIfx2592XevcOGwTuvhBBM53rN5suLnpcGFIT5TuOQrFinT1+vXoE2D/UkDll8nvtGzJyqFgSSFDrvf0e6ZkbFlIQRoJGkfhnDLON2aEycOe9EcD+NiLDXQc9++j+3Kl5QFyze3xd21+ConIZRGDXKqvoEhfp1ovR7ND76IVOAoGMcDT4N+n+NWdXIilipux3gQ5UZkALw1ocFzhEZY9pCYw9e7XGQRh27N/RYns+sSI1qXbtBbl0FCl7X5efvsJLWId0JuEag5f5RAYYYo="}]
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>> 
>>> **world_downloader**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> Command: /download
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
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> The url format used to broadcast
>>>
>>> 
>>> 
>>> ```json
>>> "url_format": "http://example.com:%port%%path%"
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>>> ```json
>>> "port": 22222
>>> ```
>>> 
>>> 
>>> <table><tr><td>
>>> 
>>> Max download speed limit for each connection.
>>>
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
>>> 
>>> Max download request allowed in the memory at the same time.
>>>
>>> 
>>> 
>>> ```json
>>> "context_cache_size": 5
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>> 
>>> **whitelist**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> for `offline-mode` whitelist, this makes whitelist `only` compare the username and `ignore` UUID!
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **head**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> Command: /head
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **profiler**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> Enable this module requires `spark` mod installed.
>>> 
>>> 
>>> 
>>> This module shows server health status (including os, vm, cpu, ram, tps, mspt and gc)
>>> 
>>> 
>>> 
>>> Command: /profiler
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **tester**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provides some test commands for development.
>>> 
>>> This module only works in development-environment.
>>> 
>>> If you enable this module in a production-environment, then nothing will happen.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **multiplier**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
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
>>> If you want to `doubled` the damage from zombie to a player.
>>> 
>>> You can set a meta by: `/lp group default meta set fuji.multiplier.damage.minecraft:zombie 2`
>>> 
>>> 
>>> 
>>> Example 2
>>> 
>>> If you want to cancel fall damage for all players. You can use `damage multiplier`.
>>> 
>>> You can set a meta by: `/lp group default meta set fuji.multiplier.damage.minecraft:fall 0`
>>> 
>>> 
>>> 
>>> Example 3
>>> 
>>> If you want to `doubled` all the damages to a player.
>>> 
>>> You can set a meta by: `/lp group default meta set fuji.multiplier.damage.all 2`
>>> 
>>> 
>>> 
>>> Example 4
>>> 
>>> If you want to `doubled` all the experience a player gained.
>>> 
>>> You can set a meta by: `/lp group default meta set fuji.multiplier.experience.all 2`
>>> 
>>> 
>>> 
>>> Example 5
>>> 
>>> If you want to `half` all the damages to a player.
>>> 
>>> You can set a meta by: `/lp group default meta set fuji.multiplier.damage.all 0.5`
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **disabler**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provides `disabler` to disable checkers in `vaniila minecraft`.
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **chat_speed_disabler**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Disable `Kicked for spamming`
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **move_speed_disabler**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Disable `moved too quickly` and `vehicle too quickly` check
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **max_player_disabler**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Disable the max players limit of the server.
>>>>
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
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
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
>>> Tips:
>>> 
>>> - To query `blcok identifier`, use `/setblock ~ ~ ~ ...` command.
>>> 
>>> - To query `entity identifier`, use `/summon ...` command.
>>> 
>>> - To query `item identifier`, use `/give ...` command.
>>>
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
>>> **color**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provides colorize for: sign, anvil
>>> 
>>> 
>>> 
>>> Tips:
>>> 
>>> - You can use `mini-message language` to define complex message format. (See more in `chat module`)
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **sign**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Enable `color` for all sign blocks.
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **anvil**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Enable `color` for anvil.
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>> 
>>> **kit**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> 
>>> 
>>> Command: /kit
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **temp_ban**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> Command: /temp-ban
>>> 
>>> 
>>> 
>>> Example 1: `/temp-ban player Steve 12h30m15s bad boy`
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **command_meta**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> This module provides commands to run commands to run commands to run commands...
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **run**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> This module provides `/run` command, which can run a `command` with `context`.
>>>> 
>>>> 
>>>> 
>>>> Example 1
>>>> 
>>>> Give random diamonds to all online players: `/run as console give @a minecraft:diamond %fuji:random 8 32%`
>>>> 
>>>> 
>>>> 
>>>> Example 2
>>>> 
>>>> Give all online players random diamonds: `/run as console foreach give %fuji:escape player:name% minecraft:diamond %fuji:escape fuji:random 8 32%`
>>>> 
>>>> 
>>>> 
>>>> Example 3
>>>> 
>>>> Execute as a player, to run other commands. (Similar to `/execute as ...`): `/run as player Steve back`
>>>> 
>>>> 
>>>> 
>>>> Example 4
>>>> 
>>>> Execute as fake-op: `/run as fake-op Steve give %player:name% minecraft:apple 1`
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **for_each**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> This module provides `/foreach` command.
>>>> 
>>>> 
>>>> 
>>>> If a command is only targeted for `single player`, you can use `foreach` to apply it for `all players`
>>>> 
>>>> 
>>>> 
>>>> Example 1: `/foreach say hello %player:name%`
>>>> 
>>>> 
>>>> 
>>>> Note:
>>>> 
>>>> - If you use `foreach` in `scheduler module`, then you should `escape` (Write `%fuji:escape player:name%` insted of `%player:name%`) the `placeholder`.
>>>> 
>>>>     It's because the scheduler module will try to parse the placeholder, and you need to escape the placeholder, so that the placeholder can be parsed by foreach commnad.
>>>> 
>>>>     Here is an example about `escape` the `foreach command` in scheduler command list: `foreach give %fuji:escape player:name% minecraft:diamond 16`
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **chain**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> A chain command allows you to run another 2 commands, the first is any command, and the second is the chain command.
>>>> 
>>>> 
>>>> 
>>>> Example 1:
>>>> 
>>>> The command will be executed one by one.
>>>> 
>>>> `/chain say 1 chain say 2 chain say 3`
>>>> 
>>>> 
>>>> 
>>>> Example 2:
>>>> 
>>>> The chain will `break` if the previous command `failed`.
>>>> 
>>>> `/chain bad command here chain say 2`
>>>> 
>>>> 
>>>> 
>>>> Note:
>>>> 
>>>> - In vanilla minecraft, the `return value` of command, are `failed`, `pass` and `success`
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **delay**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Delay command allows you to ............................ execute a command.
>>>> 
>>>> 
>>>> 
>>>> Example 1: `/delay 3 say three seconds passed`
>>>> 
>>>> 
>>>> 
>>>> Example 2: `/delay 1 delay 2 delay 3 say 6 seconds passed.`
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **json**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Provides a unified `json editor`.
>>>> 
>>>> 
>>>> 
>>>> Example 1: `/json read "config/fuji/config.json" "$.common.quartz.logger_level"`
>>>> 
>>>> 
>>>> 
>>>> Example 2: `/json read "config/fuji/config.json" "$.modules.keys()"`
>>>> 
>>>> 
>>>> 
>>>> Example 3: `/json write "config/fuji/config.json" "$.common.quartz.logger_level" NULL null`
>>>> 
>>>> 
>>>> 
>>>> Note:
>>>> 
>>>> - You can see more about `json path`: https://goessner.net/articles/JsonPath/
>>>> 
>>>> 
>>>> 
>>>> Command: /json
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **attachment**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> Provides a unified `attachment` facility, which can attach any `data` to any `object`.
>>>> 
>>>> 
>>>> 
>>>> Command: /attachment
>>>> 
>>>> 
>>>> 
>>>> Example 1: `/attachment set news today hello world`
>>>> 
>>>> 
>>>> 
>>>> Example 2: `/attachment get news today`
>>>> 
>>>> 
>>>> 
>>>> Command: /attachment
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **shell**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> This module provides `/shell` command, which executes `command line` in your `host shell`.
>>>> 
>>>> 
>>>> 
>>>> This module is a powerful and **`dangerous`** module, **not recommended to enable it**.
>>>> 
>>>> 
>>>> 
>>>> Exmaple 1: `/shell touch %player:name%.dangerous` (Create a file using placeholder)
>>>> 
>>>> 
>>>> 
>>>> Exmaple 2: `/shell emacs` (Execute a program in the host os)
>>>> 
>>>> 
>>>> 
>>>> Example 3: `/shell ...` (Possible to download a virus from Internet and execute it!)
>>>>
>>>> </td></tr></table>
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
>>> **gameplay**
>>>  `module`
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **multi_obsidian_platform**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> In vanilla minecraft, each `ender-portal` links to `the only one obsidian platform`.
>>>> 
>>>> This module makes each `ender-portal` links to its own `obsidian platform`.
>>>> 
>>>> 
>>>> 
>>>> makes every EnderPortal generate its own Obsidian Platform (Up to 128 in survival-mode.
>>>> 
>>>> You can even use creative-mode to build more Ender Portal and more ObsidianPlatform.
>>>> 
>>>> 
>>>> 
>>>> Please note that: all the obsidian-platform are vanilla-respect, which means they have the same chunk-layout and the same behaviour as vanilla obsidian-platform which locates in (100,50,0))
>>>> 
>>>> 
>>>> 
>>>> Use-case: you want more `obsidian platform` for your redstone-struture.
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> The coordination-convertion factor between overworld and the_end.
>>>> 
>>>> In vanilla minecraft, the factor between overworld and the_nether is 8.
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "factor": 4.0
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>> 
>>>> **carpet**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> This module provides some purpose about `carpet-fabric` mod.
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>>>> **fake_player_manager**
>>>>>  `module`
>>>>> 
>>>>> <table><tr><td>
>>>>> 
>>>>> Enable this module requires `carpet-fabric` mod installed.
>>>>> 
>>>>> 
>>>>> 
>>>>> This module provides some management for `fake-player`.
>>>>> 
>>>>> 
>>>>> 
>>>>> Command:
>>>>> 
>>>>> - /player who -> query the owner of the fake-player.
>>>>> 
>>>>> - /player renew -> renew all of your fake-players.
>>>>>
>>>>> </td></tr></table>
>>>>> 
>>>>> ```json
>>>>> "enable": true
>>>>> ```
>>>>> 
>>>>> 
>>>>> <table><tr><td>
>>>>> 
>>>>> How many fake-player can each player spawn (in different time)?
>>>>> 
>>>>> 
>>>>> 
>>>>> The tuple means (day_of_week, minutes_of_the_day, max_fake_player_per_player).
>>>>> 
>>>>> The range of day_of_week is [1,7].
>>>>> 
>>>>> The range of minutes_of_the_day is [0, 1440].
>>>>> 
>>>>> 
>>>>> 
>>>>> For example: (1, 0, 2) means if the days_of_week >= 1, and minutes_of_the_day >= 0, then the max_fake_player_per_player now is 2.
>>>>> 
>>>>> 
>>>>> 
>>>>> Besides, you can add multi rules, the rules are checked from up to down.
>>>>> 
>>>>> The first rule that matches current time will be used to decide the max_fake_player_per_player.
>>>>> 
>>>>> 
>>>>> 
>>>>> You can issue `/player who` to see the owner of the fake-player.
>>>>> 
>>>>> Only the owner can operates the fake-player. (Op can bypass this limit)
>>>>>
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "caps_limit_rule": [[1,0,2]]
>>>>> ```
>>>>> 
>>>>> </td></tr></table>
>>>>> 
>>>>> 
>>>>> <table><tr><td>
>>>>> 
>>>>> How long should we renew when a player issue command `/player renew`
>>>>> 
>>>>> 
>>>>> 
>>>>> The command `/player renew` allows the player to manually renew all of his `fake-player`.
>>>>> 
>>>>> 
>>>>> 
>>>>> If a fake-player don't gets renew, then it will expired and get killed.
>>>>> 
>>>>> 
>>>>> 
>>>>> Use-case: to avoid some long-term alive fake-player.
>>>>>
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "renew_duration_ms": 43200000
>>>>> ```
>>>>> 
>>>>> </td></tr></table>
>>>>> 
>>>>> 
>>>>> <table><tr><td>
>>>>> 
>>>>> The rule to transform the name of fake-player.
>>>>> 
>>>>> 
>>>>> 
>>>>> Use-case: add prefix or suffix for fake-player.
>>>>>
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "transform_name": "_fake_%name%"
>>>>> ```
>>>>> 
>>>>> </td></tr></table>
>>>>> 
>>>>> 
>>>>> <table><tr><td>
>>>>> 
>>>>> Should we use local skin for fake-player?
>>>>> 
>>>>> 
>>>>> 
>>>>> Enable this can prevent fetching skins from mojang official server each time the fake-player is spawned.
>>>>> 
>>>>> This is mainly used in some network siatuation if your network to mojang official server is bad.
>>>>>
>>>>> 
>>>>> 
>>>>> ```json
>>>>> "use_local_random_skins_for_fake_player": true
>>>>> ```
>>>>> 
>>>>> </td></tr></table>
>>>>> 
>>>>> 
>>>> 
>>>>> **better_info**
>>>>>  `module`
>>>>> 
>>>>> <table><tr><td>
>>>>> 
>>>>> - Add `nbt query` for `/info block` command.
>>>>> 
>>>>> - Add the command `/info entity`.
>>>>>
>>>>> </td></tr></table>
>>>>> 
>>>>> ```json
>>>>> "enable": true
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>> 
>> 
> 
