> <table><tr><td>
> 
> **提示: 该文档由机器翻译提供，经由人工润色。若文档中有任何错误，或文档过期，请参阅最新的英文版文档。**
> 
> 
> 
> 
> 
> 
> 
> 
> 
> 欢迎来到 fuji-fabric 的官方文档。
> 
> 
> 
> 提示:
> 
> - 浏览器左侧的`引号栏`=结构嵌套级别。您可以看到您处于哪个级别。
> 
> - 您可以按键盘上的`CTRL + F`键，然后搜索您想知道的任何`配置键`。
> 
> - 如果有任何不清楚的地方，请在 github 中创建issue。
> 
> 
> 
> 说明:
> 
> - 大多数配置文件使用`.json`文件格式，因此您可能需要使用更好的`文本编辑器`来高亮显示该文件。
> 
>   一个很好的 json 编辑器是`Visual Studio Code`:[Visual Studio Code - Web 在线编辑器](https://vscode.dev/)
>
> </td></tr></table>
> 
>> **common**
>> 
>> <table><tr><td>
>> 
>> 该模组的通用选项，将影响`所有模块`。
>>
>> </td></tr></table>
>> 
>>> **quartz**
>>> 
>>> <table><tr><td>
>>> 
>>> Fuji使用`quartz`库作为定时器模块，所有定时器都由quartz管理。
>>> 
>>> 
>>> 
>>> Quartz 库使用一种称为`cron 语言`的语言来定义何时触发作业。
>>> 
>>> 请参阅:[cron 语言生成器](https://www.freeformatter.com/cron-expression-generator-quartz.html)
>>>
>>> </td></tr></table>
>>> 
>>> <table><tr><td>
>>> 
>>> Quartz日志等级。
>>> 
>>> 
>>> 
>>> 日志级别: OFF > FATAL > ERROR > WARN > INFO > DEBUG > TRACE > ALL
>>> 
>>> - 设置为`OFF`以禁止来自fuji的所有消息。
>>> 
>>> - 设置为`ALL`以显示来自fuji的所有消息。
>>> 
>>> 
>>> 
>>> 说明:
>>> 
>>> - 建议至少设置`WARN`，以避免`控制台垃圾信息`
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
>>> Fuji 在加载任何模块之前会自动备份文件夹`config/fuji`。
>>>
>>> </td></tr></table>
>>> 
>>> <table><tr><td>
>>> 
>>> 我们应该保留多少个`备份`？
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
>>> 在备份中要跳过的`路径解析器`列表。
>>> 
>>> 
>>> 
>>> 插入 `head` 意味着跳过文件夹 `config/fuji/head`。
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
>>> 使用的默认语言。
>>> 
>>> 
>>> 
>>> 如果服务器能够的话，fuji还支持基于玩家客户端语言的多语言。
>>> 
>>> 您需要启用`语言模块`，让fuji尊重客户端的语言设置。
>>> 
>>> 另外，如果服务器不支持客户端的语言，它将回退到`default_language`
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "default_language": "zh_cn"
>>> ```
>>> 
>>> 
>> 
> 
>> **modules**
>> 
>> <table><tr><td>
>> 
>> 模块是指提供某种用途的独立单元。
>> 
>> 
>> 
>> 所有模块都可以独立工作，您可以根据需要启用或禁用`任何模块`。
>> 
>> 
>> 
>> 一些模块可以协同工作以实现更多目的。
>> 
>> 例如`placeholder module` 可以提供一些占位符供 `chat module`、`motd module` 等模块使用。
>> 
>> 
>> 
>> 问:我如何知道哪个是`模块`？
>> 
>> 答:所有模块都有一个名为`enable`的选项，或者您可以在字段中看到`module`标签。
>>
>> </td></tr></table>
>> 
>>> **config**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> 该模块提供了`/fuji reload`命令，以便您可以在游戏中重新加载模块。
>>> 
>>> 
>>> 
>>> 说明:
>>> 
>>> - 在`启用`或`禁用`任何`模块`后，必须`重新启动`服务器。
>>> 
>>>   命令`/fuji reload`仅适用于`模块选项`。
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
>>> 该模块为您的玩家提供多语言支持。
>>> 
>>> 
>>> 
>>> 不同之处:
>>> 
>>> - 禁用此模块:所有玩家都使用`default_language`
>>> 
>>> - 启用此模块:如果服务器端支持其语言，将尝试尊重玩家的客户端语言
>>> 
>>> 
>>> 
>>> 特征:
>>> 
>>> - 尊重玩家的客户端语言设置。
>>> 
>>> - 如果不支持播放器的客户端语言设置，则使用默认语言。
>>> 
>>> - 延迟加载支持，这意味着如果不需要某种语言，则不会加载它。
>>> 
>>> - 动态重新加载支持，您需要启用`ConfigModule`才能使用重新加载命令。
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
>>> 该模块提供聊天自定义功能。 （您可能还想启用`占位符模块`）
>>> 
>>> 
>>> 
>>> 命令:/聊天
>>> 
>>> 
>>> 
>>> 特征:
>>> 
>>> - 您可以创建自己的`正则表达式转换器`来替换输入消息。
>>> 
>>> - 您可以在聊天消息中插入任何`占位符`，例如`%world:name%`。 （查看更多占位符:https://placeholders.pb4.eu/user/default-placeholders/）
>>> 
>>> - 您可以插入玩家的前缀和后缀。只需插入`%fuji:player_prefix%`和`%fuji:player_suffix%`。
>>> 
>>>     需要安装`luckperms`。另请参阅:https://luckperms.net/wiki/Prefixes,-Suffixes-&-Meta
>>> 
>>>       安装 `luckperms` mod 后，只需使用指令 `/lp group default meta setprefix <yellow>[awesome]` 来分配前缀。
>>> 
>>>       不要忘记更改`Chat module`的格式，并使用指令`/fuji reload`
>>> 
>>> - 你可以插入`item`、`inv`和`ender`来显示`你手中的物品`、`你的库存`和`你的末影箱`
>>> 
>>> - 您可以插入`Steve`来提及另一位名为`Steve`的玩家。
>>> 
>>> - 您可以插入`pos`来显示位置。
>>> 
>>> - 您可以使用`markdown语言`来定义简单的格式。
>>> 
>>> - 您可以使用`迷你消息语言`来定义复杂的格式。
>>> 
>>>     请参阅:https://docs.advntr.dev/minimessage/format.html
>>> 
>>>     请参阅:https://placeholders.pb4.eu/user/quicktext
>>> 
>>> - 除了`服务器聊天格式`之外，每个玩家还可以使用`/chat format set`命令来设置`每个玩家的聊天格式`
>>> 
>>> - 该模块不会`取消`普通聊天事件，因此它可以与`其他聊天相关模组`一起使用。
>>> 
>>> 
>>> 
>>> 占位符:
>>> 
>>> - ％fuji:item％
>>> 
>>> - ％fuji:inv％
>>> 
>>> - ％fuji:ender％
>>> 
>>> - ％fuji:pos％
>>> 
>>> - ％fuji:date％
>>> 
>>> - ％fuji:player_prefix％
>>> 
>>> - ％fuji:player_suffix％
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
>>> 所有玩家的服务器聊天格式。
>>>
>>> 
>>> 
>>> ```json
>>> "format": "<#B1B2FF>[%fuji:player_playtime%🔥 %fuji:player_mined%⛏ %fuji:player_placed%🔳 %fuji:player_killed%🗡 %fuji:player_moved%🌍]<reset> <<dark_green><click:suggest_command:'/ msg %player:name% '><hover:show_text:'时间:%fuji:date%<newline><italic>点击回复'>%player:displayname_visual%</hover></click></dark_green>> ％message％"
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>>>> **rewrite**
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 用于`重写``玩家聊天消息`的`正则表达式语言`列表。
>>>> 
>>>> 
>>>> 
>>>> 您可以使用`正则表达式语言`来转换玩家的聊天输入（仅聊天消息，命令不会被重写）。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "regex": [{"regex":"^BV(\\w{10})","replacement":"<underline><blue><hover:show_text:'$1'><click:open_url:'https://www.bilibili.com/video/BV$1'>bilibili $1</click></hover></blue></underline>"},{"regex":"(?<=^|\\s)inv(?=\\s|$)","replacement":"％fuji:inv％"},{"regex":"(?<=^|\\s)inv(?=\\s|$)","replacement":"%fuji:inv%"},{"regex":"(?<=^|\\s)ender(?=\\s|$)","replacement":"％fuji:ender％"},{"regex":"(?<=^|\\s)pos(?=\\s|$)","replacement":"％fuji:pos％"},{"regex":"((https?)://[^\\s/$.?#].\\S*)","replacement":"<underline><blue><hover:show_text:'$1'><click:open_url:'$1'>$1</click></hover></blue></underline>"}]
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **mention_player**
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 如果您在聊天消息中插入`Steve`，则名为`Steve`的玩家将获得提醒。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 您可以使用`/playsound ...`命令查询所有`声音标识符`。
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
>>>> "volume": 100
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "pitch": 1
>>>> ```
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 声音重复计数。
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
>>>> 每次重复之间的间隔。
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
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 您可以在消息中插入`item`、`inv`和`ender`以向其他玩家`显示`某些内容。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 对于每个显示数据，我们应该在内存中保存多长时间。
>>>> 
>>>> 请注意，如果玩家共享其库存物品，那么fuji将在内存中保存其库存数据的副本。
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
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 新加入的玩家可以看到历史聊天消息。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 我们应该保存多少条聊天消息，以便我们可以发送给新加入的玩家。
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
>> 
>>> **placeholder**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> 该模块提供了一些额外的`占位符`。
>>> 
>>> 
>>> 
>>> 额外的占位符:
>>> 
>>> - ％fuji:player_mined％
>>> 
>>> - ％fuji:server_mined％
>>> 
>>> - %fuji:player_placed%
>>> 
>>> - ％fuji:server_placed％
>>> 
>>> - ％fuji:player_killed％
>>> 
>>> - ％fuji:server_killed％
>>> 
>>> - ％fuji:player_moved％
>>> 
>>> - ％fuji:server_moved％
>>> 
>>> - ％fuji:player_playtime％
>>> 
>>> - ％fuji:server_playtime％
>>> 
>>> - %fuji:health_bar% -> 显示玩家的生命条
>>> 
>>> - %fuji:rotate hello% -> 每次旋转`hello`字符串。
>>> 
>>> - %fuji:has_permission <permission>% -> 检查 luckyperms 权限
>>> 
>>> - %fuji:get_meta <meta>% -> 获取 luckyperms 元
>>> 
>>> - %fuji:random_player% -> 从在线玩家中随机获取一名玩家
>>> 
>>> - %fuji:random <min> <max>% -> 获取随机数
>>> 
>>> - %fuji:escape <placeholder-name>% -> 转义占位符。
>>> 
>>>   您可以方便地使用多级转义: `%fuji:escape player:name%` = `%fuji:escape player:name 1%`
>>> 
>>> 
>>> 
>>> 提示:
>>> 
>>> - 您还可以使用[默认可用占位符](https://placeholders.pb4.eu/user/default-placeholders/)在任何地方。 （是的，您可以在`en_us.json`语言文件中使用`placeholder`，它可以工作）
>>> 
>>> - 有一些模组还提供额外的占位符，请参阅:[提供额外占位符的其他模组](https://placeholders.pb4.eu/user/mod-placeholders/)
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
>>> 该模块在服务器列表中自定义您的 MOTD。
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
>>> 每次玩家刷新服务器列表时，fuji都会`随机`选择一个MOTD。
>>> 
>>> 
>>> 
>>> 提示:
>>> 
>>> - 您可能需要启用`placeholder`来支持某些占位符。
>>>
>>> 
>>> 
>>> ```json
>>> "list": ["<gradient:#FF66B2:#FFB5CC>纯粹生存 %server:version% / Up %server:uptime% ❤ Discord Group XXX</gradient><newline><gradient:#99CCFF:#BBDFFF>%fuji:server_playtime%🔥 %fuji:server_mined%⛏%fuji:server_placed%🔳%fuji:server_killed%🗡%fuji:server_moved%🌍"]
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
>>> **tab_list**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> 该模块提供选项卡列表自定义。
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>> ```json
>>> "update_cron": "* * * ？ **"
>>> ```
>>> 
>>> 
>>>> **style**
>>>> 
>>>> ```json
>>>> "header": ["<#FFA1F5>玩家列表<newline>-----%server:online%/%server:max_players%------"]
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "body": ["<rainbow>%player:displayname_visual%"]
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "footer": ["<#FFA1F5>-----------------<newline>TPS: %server:tps_colored% PING: %player:ping_colored%<newline><rainbow>内存: %server:used_ram %/%server:max_ram% MB<newline>%fuji:rotate 欢迎使用服务器。 %","<#FFA1F5>-----------------<newline><rainbow>这是另一个"]
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **sort**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 如果启用此模块，`Tab列表`中的`玩家姓名`将按`权重`排序。
>>>> 
>>>> 
>>>> 
>>>> 您可以使用`/lp group default meta set fuji.tab_list.sort.weight 1`为组设置排序`权重`，将权重设置为1。
>>>> 
>>>> 您可以使用`/lp user Steve meta set fuji.tab_list.sort.weight 2`为玩家设置排序`权重`
>>>> 
>>>> 
>>>> 
>>>> 默认权重为0，权重范围为[0, 675]，即最多可以设置676个排序组。
>>>> 
>>>> 
>>>> 
>>>> 问题:
>>>> 
>>>> - `Tab列表`排序方法由客户端决定。因此，解决方法是将虚拟播放器条目发送到客户端，并隐藏客户端Tab列表中的真实条目。
>>>> 
>>>>   在这种情况下，客户端会发现，所有的`命令目标选择器`都会显示虚拟条目。
>>>> 
>>>>   您可以在客户端的`玩家报告`用户界面中看到虚拟条目。
>>>> 
>>>> - 为玩家设置新的`权重`后，`Tab列表`将临时复制该条目。 （重新连接服务器即可解决）
>>>> 
>>>> 
>>>> 
>>>> 说明:
>>>> 
>>>> - 虚拟条目只是`Tab列表`中列出的条目，当客户端询问服务器Tab列表时，服务器会使用虚拟条目列表。
>>>> 
>>>>   服务器端没有真正的玩家实体，因此没有额外的性能问题。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": false
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "sync_cron": "* * * ？ **"
>>>> ```
>>>> 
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
>>> 该模块提供`/tpa`、`/tpahere`、`/tpaacept`和`/tpadeny`命令。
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
>>> Tpa 请求过期时间。单位是秒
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
>>> 该模块提供`/back`命令。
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
>>> 如果玩家的传送目的地足够近，我们会忽略这次传送。
>>>
>>> 
>>> 
>>> ```json
>>> "ignore_distance": 32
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
>>> 该模块提供`/home`命令。
>>> 
>>> 
>>> 
>>> 元:
>>> 
>>> - Integer `fuji.home.home_limit` # 每个玩家的家数量限制。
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
>>> 该模块提供`/pvp`命令。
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
>>> 该模块提供afk检测。
>>> 
>>> 
>>> 
>>> 如果玩家空闲足够长的时间，他就会被标记为afk状态。
>>> 
>>> afk 玩家将显示在`Tab列表`中。
>>> 
>>> 
>>> 
>>> 玩家可以手动向 afk 使用指令`/afk`命令。
>>> 
>>> 
>>> 
>>> 说明:
>>> 
>>> - `afk 玩家`没有保护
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
>>> 玩家afk时的tab名称格式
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
>>>> cron 定义如何触发 afk_checker。
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "cron": "0 0/5 * ? **"
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 如果一个玩家处于挂机状态，我们应该踢他吗？
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "kick_player": false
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
>>> 命令:/rtp
>>> 
>>> 
>>> 
>>> 特征:
>>> 
>>> - 每个维度可配置。
>>> 
>>> - 忽略流体块（水、熔岩......）。
>>> 
>>> - 忽略动力雪
>>> 
>>> 
>>> 
>>> 说明:
>>> 
>>> - 强烈建议预先生成世界块。在rtp过程中生成一个新的块大约需要2~10秒。
>>> 
>>>   如果一个块是预生成的，那么它会很快。
>>> 
>>> - 如果你在the_end中使用rtp，并且没有生成块，那么它会非常非常慢。
>>> 
>>>   如果是这样，您可以将 the_end 的范围调整为一个较小的数字。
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
>>>> 每个维度的传送设置。不在列表中的维度将禁用 rtp。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "dimension": [{"dimension":"minecraft:overworld","centerX":0,"centerZ":0,"circle":false,"minRange":1000,"maxRange":5000,"minY":-64,"maxY":320,"maxTryTimes":16},{"dimension":"minecraft:the_nether","centerX":0,"centerZ":0,"circle":false,"minRange":1000,"maxRange":5000,"minY":0,"maxY":128,"maxTryTimes":16},{"dimension":"minecraft:the_end","centerX":0,"centerZ":0,"circle":false,"minRange":1000,"maxRange":5000,"minY":0,"maxY":256,"maxTryTimes":16},{"dimension":"fuji:主世界","centerX":0,"centerZ":0,"circle":false,"minRange":1000,"maxRange":5000,"minY":-64,"maxY":320,"maxTryTimes":16},{"dimension":"fuji:the_nether","centerX":0,"centerZ":0,"circle":false,"minRange":1000,"maxRange":5000,"minY":0,"maxY":128,"maxTryTimes":16},{"dimension":"fuji:the_end","centerX":0,"centerZ":0,"circle":false,"minRange":0,"maxRange":48,"minY":0,"maxY":256,"maxTryTimes":16}]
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
>>> 该模块提供`/works`命令。
>>> 
>>> 
>>> 
>>> `作品`是指由玩家制作的工程（建筑物、红石装置……）。
>>> 
>>> 
>>> 
>>> `工作`类型:
>>> 
>>> - `非生产工作`:该工程不生产任何资源（例如骨头、绳子、煤炭）。
>>> 
>>> - `生产工作`:工程生产一些资源。
>>> 
>>>      对于生产工作，fuji提供`生产样品`来计算`漏斗`和`矿车漏斗`
>>> 
>>> 
>>> 
>>> 说明:
>>> 
>>> - 您可以使用`生产工作`提供的`生产计数器`对输出进行采样。
>>> 
>>> - 该模块与`carpet-fabric`的`漏斗计数器`配合使用。您可以同时使用它们。
>>> 
>>> - 该模块提供的漏斗计数器不会`销毁该物品`。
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
>>> 对于一个生产作品，我们应该多长时间进行采样？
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
>>> 对于一个生产作品，多大的半径才算是该作品的生产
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
>>> 对于生产工作，我们只显示 topN 输出项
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
>>> 该模块提供`/deathlog`命令。
>>> 
>>> 
>>> 
>>> 当玩家死亡时记录他的库存，以便我们稍后恢复他的库存。
>>> 
>>> 
>>> 
>>> 用法:
>>> 
>>> - 如果你想查询玩家`Steve`的死亡日志:`/deathlog view Steve`
>>> 
>>> - 如果您想为玩家`Steve`恢复`Steve`**索引为 0 的死亡日志:`/deathlog restore Steve 0 Steve`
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
>>> 该模块提供打开`远程功能块`的命令。
>>> 
>>> 
>>> 
>>> 功能块:
>>> 
>>> - /工作台
>>> 
>>> - /结界
>>> 
>>> - /磨石
>>> 
>>> - /切石机
>>> 
>>> - /铁砧
>>> 
>>> - /制图
>>> 
>>> - /末影箱
>>> 
>>> - /锻造
>>> 
>>> - /织机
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
>>>> 该模块提供`/workbench`命令。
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
>>>> 该模块提供`/enchantment`命令。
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
>>>>> 打开的附魔台有多少能量提供者。
>>>>> 
>>>>> 对于最高等级的附魔台，需要 15 个能量提供者。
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
>>>> 该模块提供`/grindstone`命令。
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
>>>> 该模块提供`/stonecutter`命令。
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
>>>> 该模块提供`/anvil`命令。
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
>>>> 该模块提供`/cartography`命令。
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
>>>> 该模块提供`/enderchest`命令。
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
>>>> 该模块提供`/smithing`命令。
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
>>>> 该模块提供`/loom`命令。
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
>>> 该模块允许您自定义 mojang 在 `./assets/minecraft/lang/en_us.json` 中定义的每个系统消息
>>> 
>>> 
>>> 
>>> mojang 官方 en_us.json 文件可能如下所示: [minecraft 1.21 的 en_us.json](https://github.com/sakurawald/fuji-fabric/blob/dev/.github/files/en_us.json)
>>> 
>>> 
>>> 
>>> 系统消息包括:
>>> 
>>> - 玩家加入和离开服务器消息
>>> 
>>> - 玩家加入消息
>>> 
>>> - 玩家死亡消息
>>> 
>>> - 玩家命令反馈
>>> 
>>> - 玩家白名单消息
>>> 
>>> - ...（以及更多其他系统消息）
>>> 
>>> 
>>> 
>>> 说明:
>>> 
>>> - `en_us.json` 中的一些消息仅在客户端使用，因此您可能对以 `multiplayer` 开头的键更感兴趣。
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
>>> 要修改的语言键。
>>>
>>> 
>>> 
>>> ```json
>>> "key2value": {"multiplayer.player.left":"<dark_gray>%s leeeeeeee 退出游戏","multiplayer.disconnect.server_shutdown":"<rainbow>服务器关闭!","multiplayer.player.joined":"<rainbow>+ %s","multiplayer.disconnect.not_whitelisted":"<rainbow>请先申请白名单！","death.attack.explosion.player":"<rainbow>%1$s booooooom 因为 %2$s","commands.seed.success":"<rainbow> seeeeeeeeeeeed:%s"}
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>> 
>>> **command_scheduler**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> 该模块提供自动运行作业的定时器模块。
>>> 
>>> 
>>> 
>>> 您可以通过`cron表达式`添加计划作业，设置要执行的随机命令列表。
>>> 
>>> 
>>> 
>>> 命令:
>>> 
>>> - /定时器模块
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
>>> 背景:
>>> 
>>>   原版minecraft使用名为`brigadier`的命令系统。
>>> 
>>>   所有命令均由`brigadier`进行`注册`、`解析`和`执行`。
>>> 
>>> 
>>> 
>>>   在这个系统中，所有命令都构建成树结构。
>>> 
>>> 
>>> 
>>>   例如，像命令`/gamemodecreativeSteve`由3个`命令节点`组成:
>>> 
>>>   - `文字命令节点` -> `游戏模式`
>>> 
>>>   - `参数命令节点` -> 有效的游戏模式
>>> 
>>>   - `参数命令节点` -> 有效玩家
>>> 
>>> 
>>> 
>>>   而`命令节点路径`代表`树节点路径`。
>>> 
>>>   对于`/gamemode Creative Steve`，路径是[`gamemode`，`gamemode`，`target`]。
>>> 
>>> 
>>> 
>>>   您可以使用`/lp group defaultpermission set fuji.permission...`方式查询命令路径。
>>> 
>>> 
>>> 
>>>   另外，每个`命令节点`都有其`使用条件`，这是检查`命令用户`是否可以使用`命令节点`的条件。
>>> 
>>> 
>>> 
>>> 该模块可以将`命令节点`的`使用条件`进行`覆盖`为前缀为`fuji.permission.<command_node_path>`的`权限`。
>>> 
>>> 
>>> 
>>> 请参阅[权限](https://github.com/sakurawald/fuji-fabric/wiki/Permission)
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
>>> 该模块提供了命令重写功能，您可以使用`正则表达式语言`来重写玩家使用指令的`命令行`。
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
>>> 该模块提供命令别名。
>>> 
>>> 
>>> 
>>> 别名意味着我们将一个命令节点重定向到另一个命令节点。
>>> 
>>> 扩展了命令节点的使用条件。
>>> 
>>> 
>>> 
>>> 格式为:`源命令节点路径`和`目标命令节点路径`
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
>>> **command_interactive**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> 该模块允许您在`告示牌`中编写命令。
>>> 
>>> 
>>> 
>>> 例子1
>>> 
>>> ```
>>> 
>>> /say %player:name%
>>> 
>>> line 2 empty
>>> 
>>> line 3 empty
>>> 
>>> line 4 empty
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> 例子2
>>> 
>>> ```
>>> 
>>> prefix/say the first
>>> 
>>> /say the second
>>> 
>>> /say %player:name%
>>> 
>>> /say the last
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> 例子3
>>> 
>>> ```
>>> 
>>> prefix/say this is the
>>> 
>>> first/say and
>>> 
>>> the second
>>> 
>>> line 4 empty
>>> 
>>> ```
>>> 
>>> 
>>> 
>>> 说明:
>>> 
>>> - 您需要按`shift + 右键单击`来编辑`交互式告示牌`
>>> 
>>> - 该命令作为`控制台中的玩家`执行。 （不作为控制台执行）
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
>>> 该模块为`命令使用`提供`预热`。
>>> 
>>> 
>>> 
>>> 说明:
>>> 
>>> - `命令预热`在`命令使用`之前，而`命令冷却`在`命令使用`之后。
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
>>> 请参阅`command_cooldown 模块`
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
>>> 该模块提供命令使用的冷却时间。
>>> 
>>> 
>>> 
>>> 用例:使用此模块可以避免一些成本高昂的命令。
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
>>> 使用`正则表达式语言`定义使用指令的命令冷却时间。
>>> 
>>> 
>>> 
>>> 说明:
>>> 
>>> - 对于每个玩家来说，每个命令都有其冷却时间。
>>> 
>>> - 您可能想使用一些`正则表达式语言`编辑器。
>>> 
>>>     请参阅正则表达式编辑器 https://regexr.com/
>>> 
>>>     请参阅正则表达式编辑器 https://regex101.com/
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
>>> 该模块提供了一些`简单`命令。
>>> 
>>> 我们说`命令`是`简单`，因为它的用途还不足以成为一个独立的`设施`。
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
>>>> 该模块提供`/bed`命令，将玩家传送到他的床上。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **extinguish**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/Extreme`命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **feed**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/feed`命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **fly**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/fly`命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **god**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/god`命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **hat**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/hat`命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **sit**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/sit`命令，以及通过右键单击任何椅子来坐下的功能。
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
>>>> "max_distance_to_sit": -1
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "must_be_stairs": true
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "required_empty_hand": false
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "allow_sneaking": false
>>>> ```
>>>> 
>>>> 
>>>> ```json
>>>> "no_opaque_block_above": false
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **heal**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/heal`命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **lore**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 允许您在手中自定义lore。
>>>> 
>>>> 
>>>> 
>>>> 命令:/lore
>>>> 
>>>> 
>>>> 
>>>> 示例 1:`/lore set <rainbow>第一行<newline><bold><green>第二行`
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **more**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/more`命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **ping**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/ping`命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **realname**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/realname`命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **nickname**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/nickname`命令。
>>>> 
>>>> 
>>>> 
>>>> 提示:
>>>> 
>>>> - 您可以使用`realname module`查询真实姓名
>>>> 
>>>> - 要显示`昵称`，您需要使用`%player:displayname%`或`%player:displayname_visual%`占位符。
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
>>>> 该模块提供`/repair`命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **reply**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供了`/reply`命令，该命令回复最近给您发送`/msg`的玩家
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **seen**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/seen`命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **suicide**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/suicide`命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **top**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/top`命令。
>>>> 
>>>> 
>>>> 
>>>> 方便地上地！
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **send_message**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/sendmessage`命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **send_broadcast**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供`/sendbroadcast`命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **send_actionbar**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 该模块提供 `/sendactionbar` 命令。
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable": true
>>>> ```
>>>> 
>>>> 
>>> 
>>>> **trashcan**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 命令:/垃圾桶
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
>>> 将命令使用记录到控制台中。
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
>>> 该模块允许`服务器`在`事件`发生后执行命令。
>>> 
>>> 
>>> 
>>> 示例1:
>>> 
>>> 假设您想要发送公告并设置新手玩家的随机生成点。
>>> 
>>> 您可以在玩家首次加入事件中编写命令列表
>>> 
>>> ```
>>> 
>>> "on_player_first_joined":{
>>> 
>>>   "command_list":[
>>> 
>>>     "sendbroadcast <light_purple>欢迎新玩家%player:name%加入我们！",
>>> 
>>>     "execute as ％player:name％ run rtp"，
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
>>> 说明:
>>> 
>>> - 您可以使用`占位符模块`提供的占位符。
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
>>>>> "command_list": ["sendmessage %player:name% 你死了。"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **after_player_break_block**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["sendmessage %player:name% 你刚刚打破了一个方块。","experience add %player:name% %fuji:random 2 8%"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **after_player_place_block**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["sendmessage %player:name% 你刚刚放置了一个方块。"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **after_player_respawn**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["give ％player:name％ minecraft:apple 8"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **after_player_change_world**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["sendmessage %player:name% 您现在位于 %world:id%！"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **on_player_first_joined**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["sendbroadcast <rainbow>欢迎新玩家%player:name%加入我们！"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **on_player_joined**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["sendmessage %player:name% 欢迎来到服务器。"]
>>>>> ```
>>>>> 
>>>>> 
>>>> 
>>>>> **on_player_left**
>>>>> 
>>>>> ```json
>>>>> "command_list": ["sendbroadcast %player:name% 离开了服务器。"]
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
>>> 该模块允许您创建特定`维度类型`的额外`维度`。
>>> 
>>> 
>>> 
>>> 命令:/世界
>>> 
>>> 
>>> 
>>> 例子1
>>> 
>>> 要创建另一个 the_nether 世界:`/world create my_nether minecraft:the_nether`
>>> 
>>>   - 这将创建另一个名为`fuji:my_nether`的`维度`，其`维度类型`为`minecraft:the_nether`
>>> 
>>> 
>>> 
>>> 例子2
>>> 
>>> 删除额外维度:`/world delete fuji:my_nether`
>>> 
>>> 
>>> 
>>> 例子3
>>> 
>>> 使用随机种子重置额外维度:`/world reset fuji:my_nether`
>>> 
>>> 
>>> 
>>> 提示:
>>> 
>>> - `/world tp` 命令使用 `rtp module` 定义的 `setup` 列表。
>>> 
>>> - 如果你想自动运行`/world reset ...`命令，只需使用`命令定时器模块模块`
>>> 
>>> 
>>> 
>>> 说明:
>>> 
>>> - 在原版minecraft中，1 个世界包含 3 个维度（minecraft:overworld、minecraft:the_nether、minecraft:the_end）
>>> 
>>>   您可以在`world/level.dat`文件中查看`world`的`dimension`。
>>> 
>>> - `dimension type` 用于创建 `dimension`，原版 Minecraft 中有 4 个 `dimension type`:`minecraft:overworld`、`minecraft:overworld_caves`、`minecraft:the_nether` 和 `minecraft:the_end`
>>> 
>>> - 为了创建`维度类型`的额外维度，您需要至少存在该维度类型的一个维度。
>>> 
>>> - fuji 不会将数据写入文件`world/level.dat`，而是动态加载游戏中的额外维度。
>>> 
>>> - 文件`server.properties`用于额外维度的默认`世界属性`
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
>>>> `黑名单`中的维度不会被该模块操作。
>>>> 
>>>> 
>>>> 
>>>> 使用`黑名单`避免误操作。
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
>>> 该模块在玩家远程传送之前添加了预热冷却时间。
>>> 
>>> 
>>> 
>>> 如果发生以下情况，传送将被取消:
>>> 
>>> 1. 玩家跑得太远。
>>> 
>>> 2.玩家受到伤害。
>>> 
>>> 3.玩家处于战斗状态。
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
>>> 传送前等待的秒数。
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
>>> 我们应该取消传送多远。
>>>
>>> 
>>> 
>>> ```json
>>> "interrupt_distance": 1
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> 
>>>> **dimension**
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 只允许采用以下维度。
>>>> 
>>>> 
>>>> 
>>>> 说明:
>>>> 
>>>>   - 其他一些模组会添加额外的`维度`（例如模组`the-bumblezone-fabric`）。他们的维度传送门将以不同的方式工作，因此`传送预热模块`可能与这些模组不兼容。
>>>> 
>>>> 
>>>> 
>>>>     在默认选项中，我们只允许在`vanilla miencraft`维度中进行传送预热。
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
>>> 该模块提供了`/chunks`命令，该命令显示服务器中的`top laggy chunks`。
>>> 
>>> 
>>> 
>>> 输出是一个分数列表，每个分数代表一个块，以及该块的滞后程度。 （分数越大意味着越滞后）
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
>>>> 在`/chunks`命令中显示的`top chunks`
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
>>> 对于一个块，用于搜索该块周围`最近的玩家`的半径是多少。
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
>>> 我们应该隐藏滞后块的块位置吗？
>>> 
>>> 
>>> 
>>> 隐藏块位置以避免悲伤或隐私目的。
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
>>> 定义类型（实体/实体块）应该有多滞后的字典。
>>> 
>>> 
>>> 
>>> 例如:
>>> 
>>> `this.put("entity.minecraft.zombie", 4);` 表示一个块中有 15 个僵尸，
>>> 
>>> 那么该块的得分为 15 * 4 = 60
>>> 
>>> 
>>> 
>>> 字典之外的任何其他类型都使用为`default`类型定义的分数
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
>>> 该模块提供玩家皮肤管理。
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
>>> `默认皮肤`用于没有设置皮肤的玩家。
>>>
>>> 
>>> 
>>> ```json
>>> "default_skin": {"name":"textures","value":"eyJ0aW1lc3RhbXAiOjE1ODYzMjc4ODA1NjYsInByb2ZpbGVJZCI6ImI3MzY3YzA2MjYxYzRlYjBiN2Y3OGY3YzUxNzBiNzQ4IiwicHJvZmlsZU5hbWUiOiJFbXB0eUlyb255Iiwic2lnbmF0dXJlUmVxdWlyZWQiOnRydWUsInRleHR1cmVzIjp7IlNLSU4iOnsidXJsIjoiaHR0cDovL3RleHR1cmVzLm1pbmVjcmFmdC5uZXQvdGV4dHVyZS84NWZmZjI1ZDY2NzIwNmYyZTQ2ZDQ0MmNmMzU4YjNmMWVjMzYxMz​​gzOTE3NTFiYTZlZGY5NjVmZmM4M2I4NjAzIiwibWV0YWRhdGEiOnsibW9kZWwiOiJzbGltIn19fX0=","signature":"PoUf4TsNx6SVHTWZJ6Iwk3acWyiDk84VeKBVcOeqimaSBAGYKfeuXRTFV8c9IBE9cjsRAVaTGC/mwRfHlcD/rmxeDDOkhsFVidr8UL+91afIO8d+EnyoBghmnbZonqpcjCv+nkxQ5SP93qTDelD3jd8xF1F AU97BBvrx0yK+QNn5rPg2RUGGoUZUg75KlEJds1dNftpHc8IyAHz/FQIywlkohu26ghOqFStjok4WPHD3ok0z7Kwcjk7u58PYf67TkEGnGbmxTUDlNbLmxUqjxCr4NshS+e3y3jRfJN0nP82 dbYh/NP2Fx8m7pSMsQtm/Ta2M​​N7JC0Pm2yvZB/APNoNHVSZZ2SOITbPF/yAkIdHrk+ieCKqDbeuc8TFs2n+6FktYdwPXcqrK266CzlSTPycVZQeyrgrOI+fqU1HwCz+MgdlcsAdAoyuFlFPaVqDesI 46YPsSJzA3C3CNhjvuebOn357U9Po82eSFAPYbtBPVNjiNgiqn5l+1x8ZVHImwpGv/toa5/fuyf MmlxijwG/C9gQ4mE+buutMn9nfE1y/AisU/2DWeFBESw3eRAICcmVVi875N8kT+Wja8WsbpDCw+ pV2wZC3x3nEdOceAdXtDEb0oy3bQPW3TSZ+Wnp68qwSxjI/aDosqVuyyqqlm+w/irUmNHGL+t7g/kD932g0Q="}
>>> ```
>>> 
>>> </td></tr></table>
>>> 
>>> <table><tr><td>
>>> 
>>> 假人玩家的随机皮肤，如果您启用了假人玩家的本地皮肤。请参阅:FakePlayerManagerModule
>>>
>>> 
>>> 
>>> ```json
>>> "random_skins": [{"name":"textures","value":"eyJ0aW1lc3RhbXAiOjE1ODYzMjc4ODA1NjYsInByb2ZpbGVJZCI6ImI3MzY3YzA2MjYxYzRlYjBiN2Y3OGY3YzUxNzBiNzQ4IiwicHJvZmlsZU5hbWUiOiJFbXB0eUlyb255Iiwic2lnbmF0dXJlUmVxdWlyZWQiOnRydWUsInRleHR1cmVzIjp7IlNLSU4iOnsidXJsIjoiaHR0cDovL3RleHR1cmVzLm1pbmVjcmFmdC5uZXQvdGV4dHVyZS84NWZmZjI1ZDY2NzIwNmYyZTQ2ZDQ0MmNmMzU4YjNmMWVjMzYxMz​​gzOTE3NTFiYTZlZGY5NjVmZmM4M2I4NjAzIiwibWV0YWRhdGEiOnsibW9kZWwiOiJzbGltIn19fX0=","signature":"PoUf4TsNx6SVHTWZJ6Iwk3acWyiDk84VeKBVcOeqimaSBAGYKfeuXRTFV8c9IBE9cjsRAVaTGC/mwRfHlcD/rmxeDDOkhsFVidr8UL+91afIO8d+EnyoBghmnbZonqpcjCv+nkxQ5SP93qTDelD3jd8xF1F AU97BBvrx0yK+QNn5rPg2RUGGoUZUg75KlEJds1dNftpHc8IyAHz/FQIywlkohu26ghOqFStjok4WPHD3ok0z7Kwcjk7u58PYf67TkEGnGbmxTUDlNbLmxUqjxCr4NshS+e3y3jRfJN0nP82 dbYh/NP2Fx8m7pSMsQtm/Ta2M​​N7JC0Pm2yvZB/APNoNHVSZZ2SOITbPF/yAkIdHrk+ieCKqDbeuc8TFs2n+6FktYdwPXcqrK266CzlSTPycVZQeyrgrOI+fqU1HwCz+MgdlcsAdAoyuFlFPaVqDesI 46YPsSJzA3C3CNhjvuebOn357U9Po82eSFAPYbtBPVNjiNgiqn5l+1x8ZVHImwpGv/toa5/fuyf MmlxijwG/C9gQ4mE+buutMn9nfE1y/AisU/2DWeFBESw3eRAICcmVVi875N8kT+Wja8WsbpDCw+ pV2wZC3x3nEdOceAdXtDEb0oy3bQPW3TSZ+Wnp68qwSxjI/aDosqVuyyqqlm+w/irUmNHGL+t7g/kD932g0Q="},{"name":"textures","value":"ewogICJ0aW1lc3RhbXAIDogMTYyMDIyMDc4MTQyNCwKICAicHJvZmlsZUlkIiA6ICJiYjdjY2E3MTA0MzQ0NDEyOGQzMDg5ZTEzYmRmYWI1OSISCiAgInByb2ZpbGVOYW1liiA6ICJsYXVyZW5jaW8zMD MiLAOGICJzaWduYXR1cmVSZXF1aXJlZCIGOiB0cnVLLAGICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJT iIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5ly3JhZnQubmV0L3RleHR1cmUv ZjVmMTcyMGM3ODBhNzk1OGI0MWYxNTNlNTA2OWRiNjg2MWJkMjgxYmU0MzJlN2JjNzk0MTE0YTdmN GVjNTJmZCIsCiAgICAgICJtZXRhZGF0YSIgOiB7CiAgICAgICAgIm1vZGVsIia6ICJzbGltigogica gICB9CiAgICB9CiAgfQp9","signature":"olnQih89nZxKFe0UzWiXU8+wlndGBClUqXxAabwEm6j15SZH9ue7Xd2OM2kRKBiHoqbT+2TSg4xG7cBeAeapVN4vpRP5NPujERl/JI41jYNhMb+DmskreS59fh0QfZPAxOpj/rmmAJVfNN1QblxRM3wlMG aEGS5TH9HfeehgLrBaaDM8/JAgnas4Yh6L0uRoNebjXHrhqgguVBMF3xsWpvpAPCzQCYX2vjCCF3WtOEy7EEUF4u5Lo4teQhr9yfnYGBc/ktE4I0MByqTaKrLqvF45n4jOShPP0RcmLh9JpOXyrScRuaUD hQ8bd8xhkWEb94HMzwznvDLNh1/nbNybCMb5GydYf51hJVfqjU5TMWID71F8FTTBJrCZDBRESFIP+QZ3czYP+urgzmfLgDmcoPIukMaHWLU6qFpTF0QazAgF4u5Fe4J6QEZSyZz0B2kqQG3vN1d XxLgHItjQbEeceChNYNjuZFOTleXzpYkg5/4Zqy6Oek3bMSCTYY7IPBV56WiO8eGw5JYMfyDeM3iyh4ZxLEC3HDRtOTBHo7WxWPR/AUOU9HP9CdmKQbGThGAUuqlqRJzbg5XNRvKIcnngI329VZV5RMA nt+G5Vfy6uqBagpMQZ3720PXPG6H5q4SBuXmHt1ccKgJvQv9lTh20EymuIALTnCodr8qDbnRfdrI="},{"name":"textures","value":"ewogICJ0aW1lc3RhbXAiIDogMTYzODY4MjMwMjQ3MSwKICAicHJvZmlsZUlkIiA6ICI0ZjU2ZTg2ODk2OGU0ZWEwYmNjM2M2NzRlNzQ3ODdjOCisCiAgInByb2ZpbGVOYW1LIIA6ICJDVUNGTDE1Iiw KICAic2lnbmF0dXJlUmVxdWlyZWQiIDogdHJ1ZSwKICAidGV4dHVyZXMiIDogewogICAgIlNLSU4iIDogewogICAgICAidXJsIiA6ICJodHRwOi8vdGV4dHVyZXMubWluZWNyYWZ0Lm5ldC90ZXh0dXJlLzE0 YjRLODI2OTJiOWRjYmY2YzEyOTJkNjJiNzMxN2MxMjRjNGMzOTQ2Y2FiMjFly2E4NDJinNDJlNzBmMGMwMjiIiLAogICAgICAibWV0YWRhdGEiIDogewogICAgICAgICJtb2RlbCigOiAic2xpbSIKICAgICAgfQog ICAgfQogIH0KfQ==","signature":"renIrkVFQUor3+5AedYocGtUnUpdk9/i5ANWFGCBTSVZjeKQ/t5xDEe9kqwsWawR/55N2+1Db2c7lIpHpJ4cGqtG7BzTm+TZNUgSOu0rG27DwxheiuGbYSMm/lQSiNi7FvRlhLXuxsYZ0nHhXKoe G4xW5PXaE/zjXeXR1hffnfR/ROanmK/m2nIbkfPo59wjc+ZTF3nxhX+tGay+7dy/Y6xqhyZ4ZnM1a9+z8hC8ERgXzUUczfhRaDPQcv9dEdpyQhlfJyEV6r6NBSpBVVNaZ2bGs+VyxrRVtr/ nXigps1KtFXH3j+gBiNYJWu7LpDS+1DTezlP9qkbDUPSKuO1O913GDRdJxdcVn7HGYD3W6yGB0r6sDBvb7RYESMzafRIFbBjhJrJFi3/aQjxTuFSc66bUkDqNBGYQcXyUXP1wEuB22mwQABv2OZ iFdXMMRDniSZvPsxoriDdAS+umHcrAgTApu13xLyJJa8tFBD9rpGxDDoUbnNJdzZSpjrgfu38Kgpa3pW45HY21eSOubQNdz7qBTBmQwVViuVoAqH9mM/HqeIrGzwdRJaOH3GsZRofr4zh9HVc+5o0 2W72d39BskA56ae8zjGza9sF1jhkgiaW1NH/zuu7LnfujjvvMcczrddv8P1r7yqsIwUrP0ObB+ ylsCsrb6mAV5uqXuklS7e4="},{"name":"textures","value":"ewogICJ0aW1lc3RhbXAIDogMTY0Nzg5MjUwMzUyMywKICAicHJvZmlsZUlkIiA6ICIxN2Q0ODA1ZDRmMTA0YTA5OWRiYzJmNzYzMDNjYmRkZiIsCiAgInByb2ZpbGVOYW1LIIA6ICJnaWZ0bWV0b2 5uZXMiLAOGICJzaWduYXR1cmVSZXF1aXJlZCIgOiB0cnVlLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAi U0tJTIGOiB7CAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5ly3JhZnQubmV0L3RleHR 1cmUvNmQ4MDU0OWEYNTJjYzI4ODJhNDUxMDc4NTUxMTNhMTg0NzJlNmI1YTVjNjE2YjI4NTc2Yj k4MjVjNDUzZGMzZSIsCiAgICAgICJtZXRhZGF0YSIIGOiB7CiAgICAgICAgIm1vZGVsIia6ICJzb GltIgogICAgICB9CiAgICB9CiAgfQp9","signature":"ltrvg/oteephxnjksqffrdfbduwuhog1p4l2piit1e7kf0uv/5bjgzfqut+mxrrmjtgqvojczzht+vfht9ul1kkmgbbwmg7rpo1kkkmmai+dpfhhhthht+vfht9ul1 6H90IT2VRK43/IBMZDSYTNMIH92WLB93BVENYX00YRCJY/M48TYECIBH6FTX6VGQK6VGQK6UGOGENVQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWQWX2Z4PI0XU0XU0XU0XU0XU0XU0XU0XUN6I9GCAYPRWSG6YPRWSG6Y7CVSSSTSSTSSSSSTSS 349TYM49TYM49TFENFENFENFENFENENFNER MP/8SFUBQXKAZYPATK5DMBOHZAO9WROX9NI9SADZPCGF3XACHXACHXZJRR2QK6Y0ASUKUALXMPLDWFGXNVK+ VS/FUP3MPHQJJKRTMQWOFDFJ6YXNZKSUI+QWEICRC3YSOFL6PHMN5N2MRV6616L6DTSSH6Y7VDSSH6Y7VDSSH6TSH6TSH6TSH6TSH6S6USFWLFWLFUWC0GDAPRU0CSX96AFBEBBEBBEBBEBBEBBEBBEBBEBBBEN1BBSNYBBESNYBYBERXBYBENGIJNYBIJNIJBIJNUDBIJNUDBIJWABIJNUDBIJWABIJNUDBIJWABIJNUDBIJYBIJNUDBIJIJNUDBIj G0L8JZPNY7SGE6YBWHUXPMANIIILQVNHO2NDSGSNHVLLYHZH0JUMS5AP4U​​+9FAEYYR0OPKQGZ7L6AQEV4ME9ME9ME96RRGQZMEKXJPJAS ="},{"name":"textures","value":"eyJ0aW1lc3RhbXAiOjE1ODc4MDcxMTkyNzEsInByb2ZpbGVJZCI6IjIzZjFhNTlmNDY5YjQzZGRiZGI1MzdiZmVjMTA0NzFmIiwicHJvZmlsZU5hbWUIOiIyODA3Iiwic2lnbmF0dXJlumV xdWlyZWQiOnRydWUsInRleHR1cmVzIjp7IlNLSU4iOnsidXJsIjoiaHR0cDovL3RleHR1cmVzLm1pbmVjcmFmdC5uZXQvdGV4dHVyZS9iMjI4MTk0OWZlZDc2M2Q3OWYwODZiNGU4MjE0ZGVj NTdiZDM4NzgzODhkOTJmYWQ4NmRjMzQxNzE2MWNkYjJkIiwibWV0YWRhdGEiOnsibW9kZWwiOiJzbGltIn19fX0=","signature":"N/b/lSK6Y3Wqm4lTj47YHbec9yVAj7XmDjfWhVAa033UNA30U8o+2pTY0aVDAzFut624iC3xjqMzBlXt7SczsT0w8EV+MnW51V6aPlanj5SQ6zVwB20TdhhAzBNvIQbvo4x4BL99ZpyBJMBRc CVEehjaD3rgshBxH6t2z7WzzYM1cij/5egedjhm8ek8DMdYYakN6DWIOWDv05VQSiWRMhitSI2sqJMTYKaJcLph7/56Ke5zRNtA2mwEcdB+GnDPkeEINzx3A0WG/vOS3iYL8L4T5Dv1GzBlq9s10R1 K4Ks5TQLhVJ4Rp2S4COLvvWsgREHQVf6NEIOG2ww4wqTi/xmHni2d6TM9K+vtLSBE7umEvLeOzp8oqbQvtD1ipa0iatR8lEXU1bcGITtwZi+i+zLeOIfx2592XevcOGwTuvhBBM53rN5suLnpcGFIT5 TuOQrFinT1+vXoE2D/UkDll8nvtGzJyqFgSSFDrvf0e6ZkbFliIQRoJGkfhnDLON2aEycOe9EcD+NiLDXQc9++j+3Kl5QFyze3xd21+ConIZRGDXKqvoEhfp1ovR7ND76IVOAoGMcDT4N+n+NWdXIilip ux3gQ5UZkALw1ocFzhEZY9pCYw9e7XGQRh27N/RYns+sSI1qXbtBbl0FCl7X5efvsJLWId0JuEag5f5RAYYYo="}]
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
>>> 该模块提供`/download`命令。
>>> 
>>> 
>>> 
>>> 此命令允许下载玩家周围的附近块。
>>> 
>>> 
>>> 
>>> 用例:如果玩家想要下载他的建筑物，或者只是想下载红石结构
>>> 
>>> 这样他就可以在他的单人游戏世界中进行调试。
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
>>> 用于公告的url格式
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
>>> 每个连接的最大下载速度限制。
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
>>> 内存中同时允许的最大下载请求。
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
>>> **multi_obsidian_platform**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> 在原版minecraft中，每个`末影传送门`都链接到`唯一一个黑曜石平台`。
>>> 
>>> 该模块使每个`ender-portal`链接到自己的`黑曜石平台`。
>>> 
>>> 
>>> 
>>> 使每个 EnderPortal 生成自己的黑曜石平台（生存模式下最多 128 个。
>>> 
>>> 您甚至可以使用创意模式来构建更多末影传送门和更多黑曜石平台。
>>> 
>>> 
>>> 
>>> 请注意:所有黑曜石平台都是普通的，这意味着它们与位于 (100,50,0)) 的普通黑曜石平台具有相同的块布局和相同的行为
>>> 
>>> 
>>> 
>>> 用例:您想要为您的红石结构提供更多`黑曜石平台`。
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
>>> 主世界和末地之间的转换因子。
>>> 
>>> 在原版minecraft中，overworld 和 the_nether 之间的系数是 8。
>>>
>>> 
>>> 
>>> ```json
>>> "factor": 4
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
>>> 对于`离线模式`白名单，这使得白名单`仅`比较用户名和`忽略`UUID！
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
>>> 该模块提供了`/head`命令，方便玩家购买自定义头。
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
>>> 启用此模块需要安装`spark` mod。
>>> 
>>> 
>>> 
>>> 该模块提供`/profiler`命令来显示服务器健康状态（包括os、vm、cpu、ram、tps、mspt和gc）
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
>>> 该模块提供了一些用于开发的测试命令。
>>> 
>>> 该模块仅适用于开发环境。
>>> 
>>> 如果您在生产环境中启用此模块，则不会发生任何事情。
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
>>> 该模块提供了一些`数值乘法器`。
>>> 
>>> 
>>> 
>>> 支持的`数字类型`:
>>> 
>>> - `damage`:对玩家造成的伤害
>>> 
>>> - `experience`:玩家获得的经验
>>> 
>>> 
>>> 
>>> 例子1
>>> 
>>> 如果你想将僵尸对玩家的伤害`加倍`。
>>> 
>>> 您可以通过以下方式设置meta:`/lp group default meta set fuji.multiplier.damage.minecraft:zombie 2`
>>> 
>>> 
>>> 
>>> 例子2
>>> 
>>> 如果你想取消所有玩家的坠落伤害。您可以使用`伤害倍增器`。
>>> 
>>> 您可以通过以下方式设置meta:`/lp group default meta set fuji.multiplier.damage.minecraft:fall 0`
>>> 
>>> 
>>> 
>>> 例子3
>>> 
>>> 如果你想将玩家的所有伤害`加倍`。
>>> 
>>> 您可以通过以下方式设置meta:`/lp group default meta set fuji.multiplier.damage.all 2`
>>> 
>>> 
>>> 
>>> 例子4
>>> 
>>> 如果你想将玩家获得的所有经验`加倍`。
>>> 
>>> 您可以通过以下方式设置meta:`/lp group default meta set fuji.multiplier.experience.all 2`
>>> 
>>> 
>>> 
>>> 例子5
>>> 
>>> 如果你想将玩家的所有伤害`减半`。
>>> 
>>> 您可以通过以下方式设置meta:`/lp group default meta set fuji.multiplier.damage.all 0.5`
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
>>> 该模块提供`disabler`来禁用`vanilla minecraft`中的检查器。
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
>>>> 禁用`因聊天刷屏而被踢`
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
>>>> 禁用`移动太快`和`载具太快`检查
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
>>>> 禁用服务器的最大玩家限制。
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
>>> 该模块提供反构建目的。
>>> 
>>> 
>>> 
>>> 用例:禁止某些物品/方块/实体
>>> 
>>> 
>>> 
>>> 禁止类型:
>>> 
>>> - 破坏方块
>>> 
>>> - 放置方块
>>> 
>>> - 交互物品
>>> 
>>> - 交互方块
>>> 
>>> - 交互实体
>>> 
>>> 
>>> 
>>> 例如，假设您想禁止 TNT:
>>> 
>>> 1. 将 `minecraft:tnt` 添加到 `place_block` 列表中
>>> 
>>> 
>>> 
>>> 一切都完成了。
>>> 
>>> 
>>> 
>>> 使用 `/lp user <player> 权限集 fuji.anti_build.place_block.bypass.minecraft:tnt` 来
>>> 
>>> 允许玩家放置 tnt。
>>> 
>>> 
>>> 
>>> 提示:
>>> 
>>> - 要查询`方块标识符`，请使用`/setblock ~ ~ ~ ...`命令。
>>> 
>>> - 要查询`实体标识符`，请使用`/summon ...`命令。
>>> 
>>> - 要查询`物品标识符`，请使用`/give ...`命令。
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
>>>>> "id": ["minecraft:TNT"]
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
>>> 该模块为:告示牌、铁铁砧提供着色
>>> 
>>> 
>>> 
>>> 提示:
>>> 
>>> - 您可以使用`迷你消息语言`来定义复杂的消息格式。 （更多内容请参见`聊天模块`）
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
>>>> 为所有告示牌块启用`颜色`。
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
>>>> 为铁砧启用`颜色`。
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
>>> 命令:/kit
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>> 
>>> **carpet**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> 该模块提供了有关`carpet-fabric`模组的一些用途。
>>>
>>> </td></tr></table>
>>> 
>>> ```json
>>> "enable": false
>>> ```
>>> 
>>> 
>>>> **fake_player_manager**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> 启用此模块需要安装`carpet-fabric`模组。
>>>> 
>>>> 
>>>> 
>>>> 该模块为`fake-player`提供了一些管理。
>>>> 
>>>> 
>>>> 
>>>> 命令:
>>>> 
>>>> - /player who -> 查询假人玩家的所有者。
>>>> 
>>>> - /player renew -> 续约所有假人玩家。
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
>>>> 每个玩家可以生成多少个假人玩家（在不同的时间）？
>>>> 
>>>> 
>>>> 
>>>> 元组的意思是(day_of_week, minute_of_the_day, max_fake_player_per_player)。
>>>> 
>>>> day_of_week 的范围是 [1,7]。
>>>> 
>>>> minute_of_the_day 的范围是 [0, 1440]。
>>>> 
>>>> 
>>>> 
>>>> 例如:(1, 0, 2) 表示如果 days_of_week >= 1，并且 minute_of_the_day >= 0，则 max_fake_player_per_player 现在为 2。
>>>> 
>>>> 
>>>> 
>>>> 另外，您可以添加多条规则，规则是从上到下检查的。
>>>> 
>>>> 匹配当前时间的第一条规则将用于决定 max_fake_player_per_player。
>>>> 
>>>> 
>>>> 
>>>> 您可以使用指令`/player who`来查看假人玩家的所有者。
>>>> 
>>>> 只有所有者才能操作假人玩家。 （op可以绕过这个限制）
>>>>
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
>>>> 
>>>> 当玩家使用指令命令`/player renew`时，我们应该续约多长时间
>>>> 
>>>> 
>>>> 
>>>> 命令`/player renew`允许玩家手动续约他的所有`fake-player`。
>>>> 
>>>> 
>>>> 
>>>> 如果假人玩家不续约，那么它就会过期并被杀死。
>>>> 
>>>> 
>>>> 
>>>> 用例:避免一些长期活着的假人玩家。
>>>>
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
>>>> 
>>>> 假人玩家姓名变换规则。
>>>> 
>>>> 
>>>> 
>>>> 用例:为假人玩家添加前缀或后缀。
>>>>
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
>>>> 
>>>> 假人玩家应该使用本地皮肤吗？
>>>> 
>>>> 
>>>> 
>>>> 启用此功能可以防止每次生成假人玩家时从 mojang 官方服务器获取皮肤。
>>>> 
>>>> 这主要用于一些网络情况，如果你的mojang官方服务器的网络不好。
>>>>
>>>> 
>>>> 
>>>> ```json
>>>> "use_local_random_skins_for_fake_player": true
>>>> ```
>>>> 
>>>> </td></tr></table>
>>>> 
>>>> 
>>> 
>>>> **better_info**
>>>>  `module`
>>>> 
>>>> <table><tr><td>
>>>> 
>>>> - 为`/info block`命令添加`nbt query`。
>>>> 
>>>> - 添加命令`/info entity`。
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
>>> **command_meta**
>>>  `module`
>>> 
>>> <table><tr><td>
>>> 
>>> 该模块提供命令来运行命令来运行命令来运行命令...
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
>>>> 该模块提供了`/run`命令，可以运行带有`context`的`command`。
>>>> 
>>>> 
>>>> 
>>>> 例子1
>>>> 
>>>> 向所有在线玩家提供随机钻石:`/run as console Give @a minecraft:diamond %fuji:random 8 32%`
>>>> 
>>>> 
>>>> 
>>>> 例子2
>>>> 
>>>> 为所有在线玩家提供随机钻石: `/run as console foreach Give %fuji:escape player:name% minecraft:diamond %fuji:escape fuji:random 8 32%`
>>>> 
>>>> 
>>>> 
>>>> 例子3
>>>> 
>>>> 以玩家身份执行，以运行其他命令。 （类似于`/execute as ...`）:`/run as Steve ...`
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
>>>> 该模块提供`/foreach`命令。
>>>> 
>>>> 
>>>> 
>>>> 如果命令仅针对`单个玩家`，则可以使用`foreach`将其应用于`所有玩家`
>>>> 
>>>> 
>>>> 
>>>> 示例 1:`/foreach say hello %player:name%`
>>>> 
>>>> 
>>>> 
>>>> 说明:
>>>> 
>>>> - 如果你在`scheduler module`中使用`foreach`，那么你应该`escape`（用`双引号`写`%fuji:escape player:name%`而不是`%player:name%`）`placeholder` 。
>>>> 
>>>>     这是因为定时器模块模块会尝试解析占位符，而你需要对占位符进行转义，以便 foreach commnad 可以解析占位符。
>>>> 
>>>>     以下是定时器模块命令列表中关于`escape`用于`foreach 命令`的示例:`foreach give %fuji:escape player:name% minecraft:diamond 16`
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
>>>> 链命令允许您运行另外 2 个命令，第一个是任意命令，第二个是链命令。
>>>> 
>>>> 
>>>> 
>>>> 示例1:
>>>> 
>>>> 该命令将被一一执行。
>>>> 
>>>> `/chain say 1 chain say 2 chain say 3`
>>>> 
>>>> 
>>>> 
>>>> 示例2:
>>>> 
>>>> 如果前一个命令`失败`，该链将`断裂`。
>>>> 
>>>> `/chain here is bad command chain say 2`
>>>> 
>>>> 
>>>> 
>>>> 说明:
>>>> 
>>>> - 在原版minecraft中，命令的`返回值`为`失败`、`通过`和`成功`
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
>>>> delay命令允许您..............................执行命令。
>>>> 
>>>> 
>>>> 
>>>> 示例 1:`/delay 3 表示已过三秒`
>>>> 
>>>> 
>>>> 
>>>> 示例 2:`/delay 1 delay 2 delay 3 表示 6 秒过去了。`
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
>>>> 该模块提供`/shell`命令，该命令在`host shell`中执行`命令行`。
>>>> 
>>>> 
>>>> 
>>>> 该模块是一个强大且非常危险的模块，**不建议启用它**。
>>>> 
>>>> 
>>>> 
>>>> 示例 1:`/shell touch %player:name%.dangerous` （使用占位符创建文件）
>>>> 
>>>> 
>>>> 
>>>> 示例 2:`/shell emacs` （在host操作系统中执行程序）
>>>> 
>>>> 
>>>> 
>>>> 示例3:`/shell ...`（可以从互联网下载病毒并执行它！）
>>>>
>>>> </td></tr></table>
>>>> 
>>>> ```json
>>>> "enable_warning": "启用此模块可能会损害您的计算机！您需要将此字段更改为`CONFIRM`才能启用此模块"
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
> 
