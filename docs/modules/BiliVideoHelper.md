# BiliVideoHelper
B站视频助手
分类：Web 网络
描述：识别当前 B 站视频会话，显示视频信息，并可同步下载和播放弹幕，也可下载并同步展示字幕。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 联网需求：是
- 开发状态：正常
- 版本属性：普通可用

## 介绍
- BiliVideoHelper 用于识别前台 B 站网页端、桌面端或 SMTC 会话中的视频，查询并显示视频数据。
- HUD 封面按当前视频自动加载，支持桌面端 CDP 与恢复的视频会话；同一视频的多个会话共用封面，下载失败或缓存损坏后自动重试，后台解码后再显示。
- HUD Auto Hide 为 Not Focus 时，仅在对应视频窗口获得焦点时显示视频 HUD；聚焦桌面端直播间或其他窗口时，上一视频的 HUD 与歌词图淡出隐藏。CDP 接入后，番剧等视频的片名窗口与分集媒体标题分别匹配，Not Focus 和 Focus 均按对应视频窗口的实际焦点控制显示。
- Live Sync 分组可跟随桌面端直播间窗口同步客户端房间号，并按选择开启 LiveStream、LiveChatter。使用前在 CDP 分组启用桌面端调试连接，并保持端口一致。直播间窗口处于后台或最小化时默认保持同步；隐藏或关闭窗口会结束同步，开启下播终止时也会在主播下播后结束。最小化行为由 Live Stream Keep Sync When Minimized 控制。结束后恢复自动开启模块的原状态，并按设置恢复原房间及平台。
- 同步自动开启 LiveChatter 后会启动弹幕接收。保存配置时保留同步前两个模块的原始开关状态，并按 Live Stream Resume Room When Stop 设置保留待恢复的房间、平台及安全配置；重启后重新同步，关闭桌面直播间时仍按原状态恢复。旧版本已保存为开启状态的模块，可先关闭一次再重新进入直播间同步。
- 首次获取视频数据期间，灵动岛的等待进度随时间先快后慢地逼近完成，请求结束后收尾。
- 未登录 B 站时可查看游客可访问的视频统计、评论和搜索结果；个人互动状态及部分字幕需要登录。
- 开启 Danmaku Sync 后，模块会在 BiliChatter 的 Output Directory for Video Helper 中查找当前视频分P的 BVID_CID.xml；如果文件不存在或无法解析，会自动调用 BiliChatter 下载对应 CID 的弹幕，各分P缓存互不覆盖。
- AutoDanmaku 的 VIP Gradient 开启时，缺少会员样式信息的旧弹幕缓存会自动更新；获取样式后，大会员彩色弹幕使用淡粉色、白色、浅蓝色渐变显示，样式查询失败时继续使用可用弹幕。Like Icon 独立控制播放时的点赞数查询及黄色点赞图标，阈值由 Like Icon Threshold 调节，默认 10。Box For Own Danmaku 默认开启，登录客户端 B 站账号后，本人弹幕带有可调颜色、不透明度与圆角的方框；Highlight Uploader Danmaku 默认 Strict，官方 UP 主弹幕显示粉底白字 UP，仅通过发送者哈希与当前视频 UP 主 UID 比对识别的弹幕显示深红底白字 UP；Normal 仅采用官方标记，Off 关闭高亮。开启 UP 主高亮后，旧缓存会自动补全标记，查询失败时继续播放已有弹幕。
- 字幕输出到 Island 并与通知同时显示时，上下常驻字幕区域与普通歌词共用布局，不依赖 Better Lyrics 是否开启，避免通知顶部空白过多或与字幕挤在一起。
- 下载失败会重试一次；仍失败则取消当前视频的弹幕同步。视频时间轴优先读取可用的 SMTC 数据；SMTC 时间轴故障时，可按 CDP 策略重启桌面端并读取视频进度。切换视频或分 P 时立即停止旧视频弹幕新增，场上旧弹幕在 3 秒内淡出；切换到无弹幕视频同样生效。当前 B 站视频会话消失，或已匹配的前台 B 站视频窗口被隐藏时，会自动关闭由 BiliVideoHelper 启动的 AutoDanmaku，并让场上同步弹幕淡出。

## 配置项
- 配置界面说明（v1.1.7）：数据区域的属性、在线人数和发布时间差显示开模式已合并为 `Data Fields` 多选项。
- Detect Mode（检测模式）
  - 类型：枚举；默认："Window"
  - 说明：选择视频会话检测来源。SMTC 模式可提供进度信息，是弹幕同步所需的时间来源。
  - 可选：Auto；Window；SMTC
- Live Stream Sync（直播间同步）
  - 类型：枚举；默认：Off
  - 说明：位于 Live Sync 分组，选择桌面端直播间自动同步策略。开启且正在同步时，手动使用 `/bili live switch`（包括 `switch back`）需先将此项设为 Off，命令会按客户端语言提示。
  - 可选：Off（关闭）；Only Streamer Disabled（仅在 Streamer 模块关闭时同步，开启 Streamer 后结束同步）；Always（始终跟随直播间窗口）
- Live Stream Security Config Switch Mode（直播同步安全配置切换模式）
  - 类型：枚举；默认：Auto
  - 说明：Auto 按 `/bili live switch <roomId> auto` 的安全建议，在同步他人直播间前自动关闭 AI 回复、定时发言、触发器、远程执行及进出房发言等风险项；消息流模式保留 Gift Check 并关闭礼物触发器和礼物默认命令，旧版轮询关闭 Gift Check。房间归属尚未确认时先采用安全配置。Force 对应 `/bili live switch <roomId> force`，保留当前配置直接同步。
- 安全调整先于房间切换及自动开启模块生效；返回自己的直播间，或终止同步并恢复原房间时，同时恢复本轮调整的原配置。关闭 Live Stream Resume Room When Stop 时，终止后保留已调整的安全配置。
  - 可选：Auto；Force
- Live Stream Toggle Module（同步时自动开启模块）
  - 类型：多选；默认：LiveStream、LiveChatter
  - 说明：开始同步时开启选中的模块；结束同步时恢复同步前的启停状态。取消某个模块的勾选时，立即恢复该模块的原状态。
- Live Stream Notify（直播同步通知）
  - 类型：枚举；默认：Notify
  - 说明：开始同步、切换直播间及结束同步时，按客户端语言显示主播、房间号或终止原因。
  - 可选：Off；Notify；Title；Chatter；Speak；WinToast
- Live Stream Resume Room When Stop（终止时恢复原房间）
  - 类型：布尔；默认：true
  - 说明：结束同步时恢复同步前的房间号、平台和主播信息查询设置；关闭时保留最后同步的 Bilibili 房间。
- Live Stream Keep Sync When Minimized（最小化时保持直播同步）
  - 类型：布尔；默认：true
  - 说明：开启后最小化桌面端直播间窗口仍保持同步，关闭后最小化会结束同步；窗口隐藏、关闭、失效及下播终止规则仍生效。位于 Live Sync 分组，仅在启用直播间同步时显示。
- Live Stream Stop Sync When Offline（下播时终止同步）
  - 类型：布尔；默认：true
  - 说明：定期检查直播状态，房间处于未开播或轮播状态时结束同步；主播重新开播且窗口仍显示时可继续同步。
- Danmaku Sync（弹幕同步）
  - 类型：枚举；默认："Off"
  - 说明：控制是否自动下载并同步当前视频弹幕。
  - 可选：Off（关闭）；Only Download（只下载缺失弹幕文件，不播放）；Always Sync（下载并按 SMTC 进度同步 AutoDanmaku）；Sync In Background（仅当前前台窗口不是 B 站网页端或桌面端时推送弹幕）
- Load Subtitles（加载字幕）
  - 类型：布尔；默认：false
  - 说明：开启后从 B 站播放器接口下载当前视频字幕，保存到 output/Subtitles 下的 txt 文件。
- Subtitles File Life Time (d)（字幕文件保存期限）
  - 类型：数值；默认：3
  - 说明：字幕缓存超过该天数后自动删除。
- Subtitles Display Components（字幕显示组件）
  - 类型：多选；默认：Island
  - 说明：可同时选择 Off、Notify、Chatter、Title、Fancy、Island、Desktop Lyrics、Actionbar、Console Output 和 Speak。Off 会关闭其他输出。Fancy 按字幕实际语言加载字体；Fancy Text 的 Lyrics Scene 选择 Fume 时，按当前视频分 P 将完整字幕排成文章显示，普通场景则逐句显示。Island 开启 Hide When Idle 时，字幕状态生效前保持隐藏，空闲状态栏在隐藏阶段完成退场，避免字幕入场时携带残影；被进度或通知打断后使用当前字幕，不恢复旧句。Desktop Lyrics 会自动启用桌面歌词模块，按当前视频时间轴显示当前句、历史句和后续句，并使用该模块的动画、逐字进度、位置和暂停设置；字幕空档不显示上一句，跳转后直接定位到对应字幕。字幕原文与译文使用桌面歌词的译文布局，不依赖 Better Lyrics 的翻译组件选择。
- Subtitles Lyrics Priority（字幕歌词优先级）
  - 类型：枚举；默认：Lyrics First
  - 说明：控制提供歌词时字幕与歌词的显示关系。Default 同时显示，Lyrics First 歌词优先，Subtitles First 字幕优先。Default 下 Island / Desktop Lyrics 的字幕优先占用对应组件，其他歌词组件仍可正常输出。
- Subtitles Language Preference（字幕语言偏好）
  - 类型：枚举；默认：Follow Global
  - 说明：选择字幕语言，支持跟随全局、中文、English 和 日本語。
- Subtitles Translation Strict（字幕严格翻译）
  - 类型：布尔；默认：false
  - 说明：严格模式会逐句判断字幕语言后决定是否翻译。
- Subtitles Translation（字幕翻译）
  - 类型：枚举；默认：Off
  - 说明：当字幕语言与偏好不一致时选择译文语言；Island 模式会使用歌词翻译位置显示译文。
- Monitor Web Client（监视网页端）
  - 类型：布尔；默认：true
  - 说明：开启后识别浏览器中的 B 站视频页。
- Monitor Desktop Client（监视桌面端）
  - 类型：布尔；默认：true
  - 说明：开启后识别哔哩哔哩桌面端视频窗口。
- CDP Debug Port（CDP 调试端口）
  - 类型：数值；默认：9223
  - 说明：设置读取桌面端视频数据的本机端口，可设为 1024 至 65535。
- CDP Debug Preference（CDP 调试策略）
  - 类型：枚举；默认：Fallback Confirm
  - 说明：Never 不使用后备方案；Fallback 在前台桌面端视频的 SMTC 时间轴不可用时自动重启并通知；Fallback Confirm 会先请求确认；Always 在模块开启且桌面端未启用 CDP 时自动重启并通知。使用后三种策略时，已开启配置端口的桌面端可直接接入，客户端重启后自动重新获取当前视频（含番剧）的实时进度与直播间信息。首次启用 CDP 所需的桌面端重启会中断播放，需重新打开视频。
  - 可选：Never；Fallback；Fallback Confirm；Always
- Restart with CDP（使用 CDP 重启）
  - 类型：按钮
  - 说明：手动以配置端口启用 CDP 并重启桌面端；重启后重新打开视频。
- Async（异步）
  - 类型：布尔；默认：true
  - 说明：在后台处理任务，等待期间可继续操作界面。
- Update Cooldown (ms)（更新冷却（毫秒））
  - 类型：数值；默认：100L
  - 说明：用于控制检测、刷新和同步节奏。默认值 100L 以稳定为主。
- HUD（是否显示HUD。）
  - 类型：布尔；默认：true
  - 说明：开启后显示当前视频信息 HUD。
- Hide When Menu On（菜单打开时不显示）
  - 类型：布尔；默认：true
  - 说明：菜单打开时隐藏 HUD。
- Max Web Sessions（最大网页会话数）
  - 类型：数值；默认：5U
  - 说明：限制缓存的网页视频会话数量。
- HUD Opacity (0~1)（HUD 不透明度）
  - 类型：数值；默认：0.75f
  - 说明：用于控制 HUD 透明度。

- Video Rate：默认 `1.0`，当播放器未提供实时倍速时，用于字幕、歌词与弹幕的同步。
- `/bvh setrate [value=1.0] [mode=set]`：自动修改 Video Rate；value 必须是可表示为浮点数的正有限数。`set` 保持设定，`temp` 仅当前视频分P生效，切换视频、分P或关闭模块后恢复原设定。连续临时设置仍恢复到最初的设定；再次使用 `set` 则取消临时模式。
- `/bvh setpart [p=1]`：设置正在跟踪的分P，通过视频详情的 pages 列表取得对应 CID，切换字幕和弹幕缓存；不操作播放器跳转。分P序号从 1 开始，超出范围不改变当前状态。
- Next Part Hotkey / Prev Part Hotkey：默认未绑定，分别将跟踪分P加一或减一，成功后通知当前 P 序号；到达首尾分 P 时停止切换。
- Reset Video Rate Hotkey：默认未绑定，将 Video Rate 重置为 `1.0` 并取消临时模式。
- 上述配置统一放在 Playback 分组；`/bvh status` 显示当前分P与倍速，`/bvh subtitles ...` 默认处理所选分P。
- `/bvh`

## 历史更新
- 改善视频信息后台更新期间恢复 HUD 显示时的界面响应。
- 修复开启 Async 后视频同步弹幕显示异常或客户端卡死的问题，改善先打开视频再启动客户端时的稳定性。
- 修复从有弹幕视频切换到无弹幕视频后旧弹幕仍持续播放的问题；切换时停止旧弹幕新增，已显示弹幕平滑淡出。
- v1.2.1：新增 `/bvh setrate [value=1.0] [mode=set]`、`/bvh setpart [p=1]`，支持倍速同步及同标题多分P字幕、弹幕跟踪，并提供上/下分P及重置倍速快捷键。
- v1.1.6：修复字幕使用 Fancy 展示时长文本重建布局后丢失专用字体与展示时长、暂停或播放结束后背景不淡出，以及字体字符过多时显示异常的问题；同时修复 Island 模式不显示或反复回缩，并让字体自动适配导入尺寸及在缺字时使用内置字体。
- v1.1.2：Danmaku Sync 会监控已匹配的前台 B 站窗口，窗口隐藏时自动关闭由 BiliVideoHelper 启动的 AutoDanmaku 并清空同步弹幕。
- v1.1.2：Danmaku Sync 在当前视频会话消失时会自动关闭由 BiliVideoHelper 启动的 AutoDanmaku。
- v1.1.2：视频助手会话缓存迁移到 output/Cache/BiliVideoHelperSessions.json，进一步减少 Records.json 保存压力。
- v1.1.2：优化视频会话记录，减少保存时的卡顿。
- v1.1.2：新增 Danmaku Sync，可自动下载当前视频弹幕文件并按 SMTC 进度联动 AutoDanmaku。

## 备注
- Danmaku Sync 使用 BiliChatter.Output Directory for Video Helper 作为缓存目录，并定期清理其中超过 3 天的 BV*.xml 文件。
- 字幕缓存位于 output/Subtitles，文件名按 aid、cid 和字幕语言生成；切换视频后字幕会话数据自动释放。
- 字幕加载异常时，可在 Developer 的 Bili Video Helper Subtitles 分组开启 Debug Output，并分别控制下载事件和错误详情输出。日志包含播放器接口请求、字幕轨选择、响应结构、解析行数和文件写入结果；字幕 URL 的授权参数会被隐藏。使用 Island 显示字幕时，该开关还会输出字幕决策与灵动岛状态，且仅在当前 SMTC 会话提供播放进度时输出；状态未变化时最多每秒记录一次。
- Island 显示视频字幕期间，其他组件可继续显示歌曲歌词。退出视频后清除字幕，暂停后最多保留五秒，恢复播放后继续同步。
- 提供视频歌词时，在 Better Lyrics 的 Display Components 中选择 Desktop Lyrics，即可按视频时间轴显示歌词及前后句。字幕选择 Desktop Lyrics 时无需开启 Better Lyrics；两类视频时间轴均跟随视频暂停和跳转。视频来源结束后恢复 Better Lyrics 的桌面歌词输出。
- Always Sync 会在当前视频会话可用且 SMTC 正在播放时推送弹幕，前台与后台均生效；番剧等视频的窗口标题与媒体标题不同时，结合节目名称、播放来源及视频信息匹配当前会话。Sync In Background 只在前台不是 B 站相关窗口时推送。
- 视频暂停后停止推送新弹幕，当前同步弹幕立即开始 3 秒淡出，滚动及反向弹幕继续移动；期间恢复播放会恢复尚未消失弹幕的不透明度，完全淡出后移除。
- 当当前视频时间轴后续没有弹幕时，Danmaku Sync 会静默结束本轮 AutoDanmaku，不再发送模块关闭提示。

## 相关命令
- `/bilivideohelper`

## 相关模块
- [BiliChatter](BiliChatter.md)
- [AutoDanmaku](AutoDanmaku.md)
- [BiliVideo](BiliVideo.md)

## 相关资料
无
