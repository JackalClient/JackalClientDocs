# MinecraftUtils
MC功能
分类：Control
描述：一些MC上的实用功能。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 联网需求：否
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
- MinecraftUtils 提供 Minecraft 键位读取、日志解析、游戏事件识别和模块联动功能。
- 支持识别 Exhibobo、Novia 等启动器的游戏实例及自定义窗口标题；用户名未识别时，可用 /mclog setname 指定。
- 开启日志解析后会识别当前前台的 Minecraft；连接 InGame Renderer 时，优先使用已连接的 Minecraft Java 版实例。
- PlayerList、KillEffects 和 SessionHUD 的 Minecraft 模式会自动启用本模块及日志解析。
- 初次使用可优先调整 Key Input Method、Log Parser Notify 和 Log Parser Update Cooldown (ms)。
- SessionHUD 按玩家或共享范围累计进服时长、击杀、胜利、失败和连胜。胜利增加连胜，失败重置连胜；战绩自动保存，超过 30 天未登录的玩家记录会清理。

- 支持 `<Player> text`、`Player: text`、`Player › text` 等常见格式，以及带等级的 `Akyedgamer <1> › text`。
- 聊天中的等级、频道、头衔和 IRC 昵称后缀会在玩家识别时分离，供发言检测和名称过滤使用。

- 玩家名称过滤用于排除系统提示等误识别项，名称比较忽略英文大小写。
- PlayerList 的 Filter Player Names 默认开启；可在对应模块中调整过滤开关和自定义名单。

- 根据结算中的 Winner 或获胜队伍玩家名单判断本人是否获胜，比较时忽略头衔、颜色格式和 IRC 昵称后缀。
- 击杀榜第一名仅表示击杀排名。无法确定获胜名单或本人用户名时，结果记为未知。
- SessionHUD 战绩、音乐盒和 AutoGG 共用胜负判定。

- 自动识别进入世界、离开世界、断线及当前游戏场景。切换世界或断线时清空 PlayerList，并暂停进服计时。
- PlayerList 默认在 Skywars、LuckyIslands、PillarOfFortune 显示表格，未识别的场景显示 Unknown。可在 PlayerList 调整场景筛选。
- 可通过 `/mclog list` 查看当前 Scene，通过 `/mclog setname <name>` 手动指定最近实例的用户名。
- 断线通知可显示临时或永久封禁原因。检测到封禁后，SessionHUD 可显示红色 BANNED 标记。
- Clear Username On Ban 默认开启，检测到封禁后清空该实例的玩家名；关闭后保留原名。封禁标记仅记录本次客户端运行中检测到的状态。

## 配置项
- Clear Username On Ban（封禁后清空用户名）
  - 类型：布尔；默认：true；位于 Username Detection 分组，仅在 Log Parser Utilities 开启时显示，免费版和专业版均支持。
  - 说明：检测到封禁后记录该玩家的封禁状态，并将当前实例的用户名恢复为未识别；可重新检测用户名或通过 /mclog setname 手动设置。
- Get Username By IRC Name（通过 IRC 名称获取玩家名）
  - 类型：布尔；默认：false；仅在 Log Parser Utilities 开启时显示。
  - 说明：每行 GameChat 都检查 `name(IRCName)` 格式。当括号内内容与 Client IRC Name 完整相符时，将括号前的玩家名作为当前实例用户名；每个实例仅在首次识别成功时通知。免费版和专业版均支持，不需要开启 IRC 模块或聊天输出。
- Client IRC Name（客户端 IRC 名称）
  - 类型：文本；默认：空；仅在日志解析和 Get Username By IRC Name 都开启时显示。
  - 说明：填写括号内的 IRC 名称，不包括括号；填写后启用检测。检测会清理玩家名装饰，并验证名称格式。
- Auto Sprint (Forward)（自动疾跑 (前进)）
  - 类型：布尔；默认：true
  - 说明：这是行为开关项。建议先按默认值使用，确认行为符合预期后再逐项启停，避免多个开关同时改动造成排查困难。
- Auto Sprint (Attack)（自动疾跑 (攻击)）
  - 类型：布尔；默认：true
  - 说明：这是行为开关项。建议先按默认值使用，确认行为符合预期后再逐项启停，避免多个开关同时改动造成排查困难。
- In Game Detection（游戏中检测方式）
  - 类型：枚举；默认："Auto"
  - 说明：这是选项型配置。默认值 Auto 一般更稳妥；建议按使用场景逐个试用，而不是一次性切换多项。
  - 可选：Auto（自动）；Cursor Visibility（光标可见性）；Mouse Capture（鼠标捕获）；Window Center（窗口中心）
- Window Center Radius（窗口中心半径）
  - 类型：数值；默认：100.0f
  - 说明：用于细调显示样式和间距。默认值 100.0f 通常是平衡视觉效果与紧凑度的设置，建议小步调整并实时观察。
- Key Input Method（按键输入方式）
  - 类型：枚举；默认："SendInput"
  - 说明：这是该模块的核心行为开关，不同选项对应不同执行策略。建议先保持默认 SendInput ，确认稳定后再逐项切换比较效果。
  - 可选：SendInput（未收录）；WMessage（窗口消息）；Simulation（模拟）
- Save Move Keys (PRO)（保存移动按键 （专业版））
  - 类型：布尔；默认：true
  - 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Save Move Keys Release Interval (ms)（保存移动按键释放间隔（毫秒））
  - 类型：数值；默认：10L
  - 说明：用于控制检测/刷新/动画节奏。默认值 10L 以稳定为主；调小会更灵敏但可能增加资源占用，调大则更省资源但响应更慢。
- Log Parser Utilities（日志解析功能）
  - 类型：布尔；默认：true
  - 说明：控制日志解析相关功能；关闭后，解析参数、游戏聊天输出与相关通知配置会一并隐藏。
- Log Parser UTF-8（日志解析使用UTF-8编码）
  - 类型：布尔；默认：true
  - 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Log Parser Notify（日志解析通知）
  - 类型：布尔；默认：false
  - 说明：用于选择结果反馈方式。默认值 false 适合大多数场景；若你不想打扰可改为更安静的输出方式。
- Log Parser Save Data（保存日志解析数据）
  - 类型：布尔；默认：true
  - 说明：开启后把实例数据保存到 Records.json，包括玩家名、服务器地址、世界、场景、连接状态、活动实例及已处理日志进度。重启时校验 PID、进程创建时间和日志路径，自动恢复仍在运行的实例与上次活动会话，无需重新切回游戏前台，并从保存位置继续解析后续日志和触发事件。关闭模块或日志解析再开启时也会恢复保存的实例。已退出或 PID 被复用的实例不恢复。首次需要使用更新后的客户端正常保存一次，旧记录没有完整恢复信息。
- Music Box Enabled (PRO)（启用音乐盒，专业版）
  - 类型：布尔；默认：false。依赖 Log Parser Utilities，独立于 Notify Game Results 的通知方式；免费版不执行音乐播放。
- Music Box Stop Mode（音乐停止模式）
  - 类型：单选；默认：Fade。Instant 立即停止，Fade 只对当前音乐盒音轨淡出，不改变系统、其他程序或其他客户端音频的音量。
- Music Box Fade Duration (ms)（淡出时长）
  - 类型：整数；默认：3000。仅在停止模式为 Fade 时显示，单位为毫秒，0 表示立即停止。
- Music Box Stop Conditions（停止条件）
  - 类型：多选。默认选择 Scene Changed（场景变化）、Leave World（退出世界）、Join World（加入世界）、Disconnect（断开连接或封禁）；Game Start（游戏开始）、Respawn（重生）、Not Foreground Window（前台窗口不再是 Minecraft）和 Press ESC（按下 ESC）默认不选。任一选中条件触发时按 Instant / Fade 停止音乐。关闭音乐盒、解析器、MinecraftUtils 或退出游戏时立即停止。
- Music Box Max Duration Enabled（启用最长播放时限）
  - 类型：布尔；默认：true。只在音乐盒开启时显示，关闭后不按时长停止，其他停止条件仍生效。
- Music Box Max Duration (s)（最长播放时长）
  - 类型：整数；默认：20。只在最长播放时限开启时显示，从实际开始播放计时，到期立即执行 Instant / Fade，不依赖停止条件多选列表。淡出时长另算，例如 20 秒上限与 3000 毫秒淡出表示播放到第 20 秒开始淡出，第 23 秒左右结束；零或负数在开始播放后立即执行停止。
- Treat Death In Certain Minigames As Loss（指定小游戏死亡判负）
- 已识别自身用户名时，若通用死亡检测确认死亡玩家为本人，或收到明确的自身死亡提示，且同一行含 `FINAL KILL`、`Final Kill` 或“最终击杀”，会直接判定失败；此规则独立于小游戏选择，仅在已识别用户名且确认本人被最终击杀时生效。沿用现有失败统计、连胜重置、音乐和重复结果保护；普通死亡后紧接到达的最终击杀日志也可补充判负，不重复播放死亡音乐。
  - 类型：多选；候选和默认选择均为 Skywars、LuckyIslands、PillarOfFortune。依据当前已识别场景，在所选小游戏中自己死亡视为失败，使用与普通失败相同的统计和重复结果保护，更新 SessionHUD 的 losses 并清零 streak。无需开启音乐盒或结果通知，取消所有选择即可关闭。死亡识别复用通用死亡模板与自身死亡提示，支持 Wormwaker(wormWaker) fell into the void. 这类带 IRC 后缀的名称，按括号前的真实玩家名核对本人。
- 检测到新一局开始时，重新接受本局胜负与死亡结果；音乐是否停止由 Game Start 停止条件控制。
- 排查音乐未播放时，可开启开发者模式及 Developer → MC Log Lines，日志中的 [MCUtils/Death] 显示原始和归一化玩家名，[MCUtils/SelfDeath] 显示当前场景与是否判负，[MCUtils/GameResult] 和 [MCUtils/MusicBox] 显示结果冷却、空音频路径、已有音乐播放等跳过原因，[MCUtils/GameStart] 表示已识别新对局并清除旧冷却。
- Music Box (Win Phase 1) ～ Music Box (Win Phase 5)（连胜阶段音乐）
  - 类型：字符串；默认均为空。阶段使用 SessionHUD 的 streak 连胜数，记录本次胜利后再选曲，不使用累计 wins；失败后的下一次胜利重新从阶段1开始，五连胜及以上均使用阶段5。空阶段沿用之前最近的非空音频路径，例如仅填写1和3时，两连胜使用1，五连胜使用3；此前全为空则不播放。阶段1非空才显示阶段2～5，旧 Music Box (Win) 配置自动迁移为阶段1。
- Music Box (Lose) / Music Box (Over)（失败 / 游戏结束音乐）
  - 类型：字符串；默认均为空。所有音乐路径均支持 WAV、MP3 文件或随机选曲文件夹。Lose 对应明确失败；仅检测到对局结束时短暂等待 1.5 秒，仍无法判断输赢才播放 Over，不增加胜负统计。同一结束事件只播放一次，音乐盒正在播放或淡出时不叠加或排队新曲目。
- Music Box (Death)（死亡音乐）
  - 类型：字符串；默认为空，支持 WAV、MP3 或随机选曲文件夹。仅自己死亡时播放；前一秒内已触发其他音乐盒音轨则跳过，同次死亡先处理明确胜负或所选小游戏的死亡判负，再尝试死亡音乐，因此优先播放已配置的胜负音乐。仍遵循不叠加、不排队和最长播放时限规则。
- Log Parser Update Cooldown (ms)（日志解析更新冷却（毫秒））
  - 类型：数值；默认：300L
  - 说明：用于控制检测/刷新/动画节奏。默认值 300L 以稳定为主；调小会更灵敏但可能增加资源占用，调大则更省资源但响应更慢。
- Log Cache Max Lines（日志缓存最大行数）
  - 类型：数值；默认：32L
  - 说明：这是数值型配置。默认值 32L 通常在稳定性与效果之间做了平衡，建议小步调整并观察实际变化。
- Log Game Chat Output Mode (PRO)（日志游戏聊天输出模式（专业版））
  - 类型：枚举；默认："Island"
  - 说明：这是该模块的核心行为开关，不同选项对应不同执行策略。选择 Chat Bar 时会按社交媒体格式自动染色，并对内置关键词使用特殊颜色；如果多个 Minecraft 会话连续输出完全相同的最后一条消息，会自动合并对应 PID 组以避免重复刷屏，并最多每分钟提示一次警告通知。
  - 可选：Off（关闭）；Notify（通知）；Chatter（弹幕）；Title（标题）；Speak（讲述）；Island（岛）；Real Chatter（真弹幕）；Console Output（控制台输出）；Log（日志）；Chat Bar（聊天栏）；Actionbar（行为栏）
- Sync Chat Module Toggle Notification (PRO)（同步聊天模块启停通知（专业版））
  - 类型：枚举；默认："Off"
  - 说明：专业版功能。开启后会识别聊天栏中的模块启停格式，例如 `[Myau] Scaffold Enabled`、`Scaffold Disabled` 或 `Enabled Scaffold`，并按客户端当前通知样式同步显示模块启停消息；Notification 输出为 Minecraft 标题的通知，Island 输出为灵动岛临时消息。
  - 可选：Off（关闭）；Notification（通知）；Island（岛）
- Log Game Chat Chatter Type（日志游戏聊天弹幕类型）
  - 类型：枚举；默认："Top"
  - 说明：用于选择结果反馈方式。默认值 Top 适合大多数场景；若你不想打扰可改为更安静的输出方式。
  - 可选：Scroll（滚动）；Top（顶端）；Bottom（底部）；Reverse（颠倒）；Horizontal（横向）；Vertical（纵向）；Random（随机）
- Log Game Chat Chatter Color（日志游戏聊天弹幕颜色）
  - 类型：枚举；默认："Colorful"
  - 说明：用于选择结果反馈方式。默认值 Colorful 适合大多数场景；若你不想打扰可改为更安静的输出方式。
  - 可选：见 [NAMED_COLOR_BASE_LIST](./NAMED_COLOR_BASE_LIST.md)
- Log Game Chat Speak Translator（日志游戏聊天讲述翻译）
  - 类型：布尔；默认：false
  - 说明：仅在 Log Game Chat Output Mode (PRO) 选择 Speak 时显示，用于控制讲述前是否翻译聊天内容。
- Log Game Chat Output Filter（日志游戏聊天输出过滤）
  - 类型：布尔；默认：true
  - 说明：用于限定作用范围，避免误触发。建议先用小样本验证规则，再逐步扩展；涉及正则时优先从简单规则开始。
- Log Game Chat Output Filter Types（日志游戏聊天输出过滤类型）
  - 类型：多选 combobox；默认全选。
  - 可选：Insult（辱骂）、Politics（政治）、Porn（色情）、Advertisement（广告）、Other（其他，保留类型，当前没有独立规则）。只扫描选中的类别，同时适用于 Block、Replace、Warn、Warn & Block。清空选择表示不匹配任何类别。仅在启用 Log Parser Utilities 与 Log Game Chat Output Filter 时显示。
- Log Game Chat Output Filter Mode（日志游戏聊天输出过滤模式）
  - 类型：枚举；默认："Warn & Block"
  - 说明：用于限定作用范围，避免误触发。建议先用小样本验证规则，再逐步扩展；涉及正则时优先从简单规则开始。
  - 可选：Block（格挡）；Replace（替换）；Warn（警告）；Warn & Block（警告并阻止）
- Input Method (Game)（输入法（游戏时））
  - 类型：枚举；默认："Ignore"
  - 说明：这是该模块的核心行为开关，不同选项对应不同执行策略。建议先保持默认 Ignore ，确认稳定后再逐项切换比较效果。
  - 可选：Ignore（忽略）；Off（关闭）
- Input Method (Chat)（输入法（聊天栏））
  - 类型：枚举；默认："Ignore"
  - 说明：这是该模块的核心行为开关，不同选项对应不同执行策略。建议先保持默认 Ignore ，确认稳定后再逐项切换比较效果。
  - 可选：Ignore（忽略）；Off（关闭）；On（开启）
- Auto Read Keybinds（自动读取按键绑定）
  - 类型：布尔；默认：true
  - 说明：用于设置快捷键触发。建议避免与系统或常用软件冲突，优先使用组合键提高可控性。
- Auto Read Cooldown (ms)（自动读取冷却（毫秒））
  - 类型：数值；默认：60000L
  - 说明：用于控制检测/刷新/动画节奏。默认值 60000L 以稳定为主；调小会更灵敏但可能增加资源占用，调大则更省资源但响应更慢。
- Attack Key（攻击键）
  - 类型：按键/复合；默认：`{ { "Keybind", {VK_LBUTTON } }`}
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Use Key（使用键）
  - 类型：按键/复合；默认：`{ { "Keybind", {VK_RBUTTON } }`}
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Forward Key（前进键）
  - 类型：按键/复合；默认：`{ { "Keybind", {'W' } }`}
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Left Key（向左键）
  - 类型：按键/复合；默认：`{ { "Keybind", {'A' } }`}
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Backward Key（后退键）
  - 类型：按键/复合；默认：`{ { "Keybind", {'S' } }`}
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Right Key（向右键）
  - 类型：按键/复合；默认：`{ { "Keybind", {'D' } }`}
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Jump Key（跳跃键）
  - 类型：按键/复合；默认：`{ { "Keybind", {VK_SPACE } }`}
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Sneak Key（潜行键）
  - 类型：按键/复合；默认：`{ { "Keybind", {VK_LSHIFT } }`}
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Sprint Key（疾跑键）
  - 类型：按键/复合；默认：`{ { "Keybind", {VK_LCONTROL } }`}
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Inventory Key（背包键）
  - 类型：按键/复合；默认：`{ { "Keybind", {'E' } }`}
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Chat Key（聊天键）
  - 类型：按键/复合；默认：`{ { "Keybind", {'T' } }`}
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Command Key（命令键）
  - 类型：按键/复合；默认：`{ { "Keybind", {VK_OEM_2 } }`}
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- **通过 AutoL 推断玩家名**

- `Infer Username By AutoL` 位于 Username Detection 分组，仅在 Log Parser Utilities 开启时显示，默认 `Only Unknown`：

- `Off`：不启用这项推断，其他已有用户名识别与纠正逻辑保持不变。
- `Only Unknown`：仅当前实例的玩家名尚未识别时启用。
- `Always`：允许覆盖已经识别的玩家名。

- 用户名推断独立使用本地聊天格式解析，不受 AutoL 的 Detect Speak（Pattern / AI / Mixed）、联网状态或其他聊天事件拦截影响。消息与当前 Minecraft 实例上一句 AutoL 生成的语录逐字完全匹配，不使用包含或忽略大小写匹配。比较前清理 Minecraft 颜色代码和首尾空白；`/title`、`/tellraw`、`/shout`、`/pc`、actionbar 等命令包装不计入语录，`@` 和 Custom 直接添加的非命令前缀则保留，与实际显示的消息一致。Custom 若以 `/` 开头，仍按命令包装处理，匹配时去除该前缀。

- 发送语录后，模块可根据日志中匹配的玩家发言识别用户名；名称发生变化时显示成功通知。

## 历史更新
- v1.1.7：配置项按输入、检测、日志解析、聊天输出、通知和移动按键分组，并根据主开关与输出模式隐藏无关选项。
- 52. 为 Minecraft Utils 添加配置：
- 13. 修复 MinecraftUtils 的 Log Parser Utilities 尝试对基岩版启动解析的问题。
- 8. 添加模块：MinecraftUtils，关于MC的合法功能

## 备注
- 该模块可能受系统版本、权限级别、目标进程状态或安全软件策略影响；若功能未生效，优先检查管理员权限、驱动依赖、联网状态与系统兼容性。

## 相关命令
无

## 相关模块
- [AntiAFK (反挂机)](./AntiAFK.md)
- [AutoClicker (连点器)](./AutoClicker.md)
- [MouseWatcher (鼠标监视)](./MouseWatcher.md)
- [MouseSwap (鼠标交换)](./MouseSwap.md)
- [MouseDisabler (禁用鼠标)](./MouseDisabler.md)
- [MouseTeleport (鼠标传送)](./MouseTeleport.md)
- [MouseTrails (鼠标轨迹)](./MouseTrails.md)
- [MouseESP (鼠标透视)](./MouseESP.md)

## 相关资料
无
