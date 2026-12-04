# Developer
开发者
分类：Misc
描述：开发者模式。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 联网需求：否
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
Developer（开发者）用于开发者调试使用。普通用户不用动它，反正你也开不起来 :(
适合在日常管理与自动化场景中按需启用。
初次使用可优先调整：Level System Profiles HUD。

## 配置项
- Live Stream Performance Log（直播间性能日志）
 类型：布尔；默认：false；分组：Live Telemetry。
 说明：开发者模式启用时，记录 LiveStream 在线观众 HUD 的慢帧性能统计到 `CLIENT.LOG`。仅出现至少 50 毫秒的慢帧时输出，每 5 秒最多一条；关闭后立即停止并清空统计，重新开启后重新累计。适用于消息流和旧版接收方式，不依赖 Live Telemetry HUD 开关。
- AI Context（人工智能 Context）
 类型：布尔；默认：false
 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Speak（讲述）
 类型：布尔；默认：true
 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Web Request（网络 Request）
 类型：布尔；默认：false
 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Fancy Text（优美 文本）
 类型：布尔；默认：false
 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Query IP Location（询问 IP Location）
 类型：布尔；默认：true
 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- IP Address Location（IP 地址位置）
 类型：布尔；默认：false
 说明：开启后，当 IPAddress 的 IP Location Query Source 使用 Chain 模式时，会通过 DebugInfo 输出本次查询实际成功使用的接口。
- Quake Warning（Quake 警告）
 类型：布尔；默认：true
 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Execute OCR（执行 OCR）
 类型：布尔；默认：false
 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Better Lyrics Lines（Better Lyrics 行数）
 类型：布尔；默认：false
 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Better Lyrics AI Decision（Better Lyrics 人工智能 Decision）
 类型：布尔；默认：true
 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Better Lyrics AI Decide Prompt（Better Lyrics 人工智能 Decide Prompt）
 类型：布尔；默认：false
 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Better Lyrics Result（Better Lyrics 结果）
 类型：布尔；默认：false
 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- RunWormwakeCommand（未收录）
 类型：布尔；默认：true
 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Chinese Translation（中文 翻译）
 类型：布尔；默认：false
 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- system2（未收录）
 类型：布尔；默认：true
 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Level System（等级系统）
 类型：布尔；默认：false
 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Level System Profiles HUD（等级 系统 档案 是否显示HUD。）
 类型：布尔；默认：false
 说明：用于指定文件/目录路径。建议使用稳定的绝对路径并确认权限可访问，避免因路径变化导致功能失效。
- Live Gift Check（直播中 Gift Check）
 类型：布尔；默认：false
 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Live Chatter Time Diff（直播中 弹幕 Time Diff）
 类型：布尔；默认：false
 说明：用于选择结果反馈方式。默认值 false 适合大多数场景；若你不想打扰可改为更安静的输出方式。
- Live Chatter Fullwidth Spaces（直播弹幕全角空格）
 类型：布尔；默认：false
 说明：控制直播弹幕发送时是否把半角空格转换为全角空格；关闭后，/blc、/bili live chatter、直播弹幕队列等命令路径会保留半角空格。
- MC Log Lines（MC Log 行数）
 类型：布尔；默认：false
 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- MC AI Speak Detect Result（MC 人工智能 讲述 Detect 结果）
 类型：布尔；默认：true
 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Verification（未收录）
 类型：布尔；默认：false
 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。Pro 模块在启动恢复时会先尝试离线宽限验证，网络暂不可用时会保留待验证状态而不是直接清掉配置。
- Neverlose GUI（未收录）
 类型：布尔；默认：false
 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Music Overlay Ratio（Music 覆盖膜 Ratio）
 类型：布尔；默认：false
 说明：在 Music Overlay 调试日志开启后，额外记录播放进度、时长及时间轴来源；需同时开启 Developer 模块。
- Music Overlay（Music 覆盖膜）
 类型：布尔；默认：true
 说明：开启音乐信息相关调试日志；需同时开启 Developer 模块。时间轴日志另受 Music Overlay Ratio 控制。
- Cloud Music（未收录）
 类型：布尔；默认：true
 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Disable MC Check（禁用 MC Check）
 类型：布尔；默认：false
 说明：这是行为开关项。建议先按默认值使用，确认行为符合预期后再逐项启停，避免多个开关同时改动造成排查困难。
- Force Live Stream AI (Context) Prompt（强制 直播中 Stream 人工智能 (Context) Prompt）
 类型：布尔；默认：false
 说明：这是行为开关项。建议先按默认值使用，确认行为符合预期后再逐项启停，避免多个开关同时改动造成排查困难。
- Not Responding Fix（Not Responding 修复）
 类型：布尔；默认：true
 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Download Manager（未收录）
 类型：布尔；默认：false
 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Better Topmost Enable Experimental Features（更好的置顶 启用实验性功能）
 类型：布尔；默认：false
 说明：控制 Better Topmost 的实验性高级策略总开关，关闭后会隐藏并停用相关 PassThrough 选项。
- Better Topmost Detect WorkerW（更好的置顶 扩展检测弹出式桌面窗口 (WorkerW)）
 类型：布尔；默认：true
 说明：允许 Better Topmost 将 WorkerW 桌面窗口识别为桌面覆盖状态。
- Better Topmost Detect Progman（更好的置顶 扩展检测桌面主窗口 (Progman)）
 类型：布尔；默认：false
 说明：允许 Better Topmost 将 Progman 桌面窗口识别为桌面覆盖状态。
- Better Topmost Detect ShellDLL_DefView（更好的置顶 扩展检测桌面图标网格窗口 (ShellDLL_DefView)）
 类型：布尔；默认：false
 说明：允许 Better Topmost 将 ShellDLL_DefView 桌面图标窗口识别为桌面覆盖状态。
- Better Topmost LivePreview PassThrough（更好的置顶 让行任务栏实时预览窗口）
 类型：布尔；默认：false
 说明：实验性选项，遇到任务栏实时预览窗口时临时让行，减少菜单遮挡预览的问题。
- Better Topmost ExplorerWinUI PassThrough（更好的置顶 让行资源管理器 WinUI 弹出窗口）
 类型：布尔；默认：false
 说明：实验性选项，遇到资源管理器 WinUI 弹出窗口时临时让行。
- Better Topmost ExplorerWinUI Auto Close Menu（更好的置顶 资源管理器弹出 WinUI 窗口时自动关闭菜单）
 类型：布尔；默认：false
 说明：遇到资源管理器 WinUI 弹出窗口时自动关闭菜单；开启后会优先于 PassThrough 策略。
- Better Topmost Same Monitor Only（更好的置顶 仅检测当前显示器）
 类型：布尔；默认：true
 说明：仅在客户端所在显示器范围内判断桌面覆盖状态，降低多屏场景误判。
- Better Topmost Debug Output（更好的置顶 调试输出）
 类型：布尔；默认：false
 说明：输出 Better Topmost 诊断日志，主要供开发排查窗口层级问题使用。
- Bili User Spider（B站用户爬虫）
 类型：布尔；默认：false
 说明：输出 Bili User Spider 的 aicu 排队、查询和 Audience Tracker 联动诊断日志，主要供排查第三方接口与自动合并目标时使用。
- Force LivePreview Topmost（强制让客户端菜单打开时使用实时预览独占置顶）
 类型：布尔；默认：false
 说明：菜单打开时强制使用实时预览方式维持置顶；开启后会临时禁用与其冲突的让行策略。
- Debug Break Hotkey（Debug Break 快捷键）
 类型：按键/复合；默认：`{ { "Keybind", {VK_LCONTROL, VK_LMENU, VK_SUBTRACT } }`}
 说明：用于设置快捷键触发。建议避免与系统或常用软件冲突，优先使用组合键提高可控性。
## 历史更新
无（HISTORY 中暂无明确记录）

## 备注
该模块可能受系统版本、权限级别、目标进程状态或安全软件策略影响；若功能未生效，优先检查管理员权限、驱动依赖、联网状态与系统兼容性。

## 相关命令
无

## 相关模块
- [Active (活动)](./Active.md)
- [AutoSpeak (自动讲述)](./AutoSpeak.md)
- [AntiMicrophone (反麦克风)](./AntiMicrophone.md)
- [Console (控制台)](./Console.md)
- [Shell (命令行)](./Shell.md)
- [QuickCommand (快速命令)](./QuickCommand.md)
- [ForceTopmost (强制置顶)](./ForceTopmost.md)
- [MemeTrigger (梗触发)](./MemeTrigger.md)

## 相关资料
无
