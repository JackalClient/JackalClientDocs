# BetterLyrics
更好的歌词
分类：Render
描述：识别歌词并以更好的方式显示。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否，这里面的驱动的含义不是 `Windows 驱动`
- 联网需求：获取第三方歌词以及翻译需要
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
- BetterLyrics（更好的歌词）用于识别歌词并以更好的方式显示。
- Island、Desktop Lyrics、Particle Lyrics 和 Fancy Text 可使用真实字词时间。Word Timing 分组可开关查找、多选网易云 YRC、AMLL TTML、QQ QRC、酷狗 KRC 和波点 AWLRC，并调整匹配门槛与请求超时。查找会核对歌曲 ID 与当前歌名、歌手，兼容副标题和常见空格差异；AMLL 未收录的歌曲会继续尝试其他已选来源。使用 /betterlyrics status 可查看来源错误、匹配候选分数及当前歌词文本未能映射时的详情。
- Hook Render 与 Driver+ 断连回退也可通过播放器标题中的歌名、艺人查找逐字歌词。缺少播放时间轴时自动计时，收到歌词后校准到对应位置；重复歌词结合预期时间与前后句匹配，后续歌词可纠正重复段落的歧义。计时超过歌词末尾后收到开头歌词时自动识别单曲循环。仅靠歌词无法准确感知暂停，恢复收到歌词后继续校时。非 Driver 歌词路径关闭逐字查找或暂无可匹配数据时，四个组件直接完整显示歌词。
- 常规匹配失败时，默认核对最接近版本的歌词，待实际播放的三句不同歌词完全匹配后启用逐字时序，制作信息与标点不参与核对。Island 译文按原句总时长线性推进，挂钩模式下重复歌词按不同播放位置分别显示为桌面歌词行。同歌搜索至少间隔一分钟；收到纯音乐提示后停止该曲逐字查找，切歌后恢复。
- Driver+ 同时使用 Driver 与 Hook Render。驱动歌词缺失、无法读取、误判为纯音乐、当前显示作曲或编曲等制作信息、歌词行数明显少于当前歌曲累计收到的挂钩歌词，或驱动断连时，优先使用有效挂钩歌词；仍无有效歌词时按 Driver Fallback Search 设置回退 API 搜索。挂钩渲染需要网易云音乐开启桌面歌词。
- 驱动歌词仅含制作信息，或缺少桌面歌词正在显示的句子时，当前句优先跟随 Hook Render；开启 Word Timing Enabled 并选好 Word Timing Sources 后，按歌名、艺人搜索完整歌词，供 DesktopLyrics 补齐未来行。制作信息识别兼容空格、中英文标签和合并署名；在线来源仅返回制作信息时继续尝试其他已选来源。
- 客户端启动后首次使用 Hook Render、Driver+，或刚切换到这些模式时，如果没有找到音乐软件的桌面歌词窗口，会提示先开启桌面歌词；窗口放在任意位置即可，无需摆放在特定区域。
- Hook Render 切换到其他模式或关闭模块时，成功通知明确显示“cloudmusic.exe DLL卸载成功”，便于区分 DLL 卸载与播放器退出。
- 使用 `/betterlyrics status` 可查看 Driver Status 中的驱动连接或重启状态、Cloud Music 模块开关；专业版额外显示驱动 DLL 是否已安装。
- 网易云曲名、艺人和专辑优先采用来源为 cloudmusic.exe 的有效 SMTC 会话，与当前主窗口标题核对后使用，再回退播放记录、驱动及在线详情；时间轴和封面沿用原有读取与兜底。网易云声音可从播放记录读取节目标题、封面和节目 ID；信息不足时按节目 ID 查询详情。上传者单独识别，缺少艺人时显示 Unknown Artist。切换到本地音频时按实际资源清除上一首的声音 ID；主窗口标题或可信 SMTC 曲名与已解析曲名不符时，清除旧 ID 和封面，避免继续展示上一首曲目的信息。
- 真实曲目信息仍不可用、播放进度及总时长有效时，默认将网易云主窗口标题作为最终兜底，艺人显示 Unknown Artist。网易云音乐、cloudmusic、桌面歌词等固定标题会被过滤。`/betterlyrics status` 可查看元数据来源、窗口标题核对及兜底状态；`/ncm elog` 额外显示声音节目 ID、资源类型及上传者。
- 切歌时只清除歌名语言缓存，不再在切歌通知路径同步访问语言识别接口；使用默认异步 OCR 时，由 OCR 任务在实际需要时识别并缓存。Driver 歌词获取后的时间轴解析在后台共享锁之外完成，避免切歌清理歌词时等待整首歌词解析。

- Driver (PRO) 模式会按当前歌曲 ID 与歌曲标题维护独立歌词时间轴；当切歌、Hook 曲目变化或当前歌曲没有可用歌词时，会清空旧时间轴和 Island/Karaoke 运行态，避免上一首歌的歌词继续按时间轴重播。
- 从 OCR、Hook Render 或 SMTC 切换到 Driver (PRO) 时，会主动刷新当前歌曲信息；如果暂时没有歌曲 ID，会后台解析当前歌名并在解析完成后继续拉取歌词。歌曲信息查询异常时会跳过无效结果，已有有效匹配仍可用于获取歌词。

- SMTC 歌曲匹配兼容逗号、斜杠、顿号等艺人分隔方式、艺人顺序、全角字符和特殊空格。匹配分数达到设置门槛即可通过，艺人门槛设为 0 时不限制艺人分数；组合搜索未找到合格歌曲时，自动尝试主艺人及仅歌名搜索，最终仍按原歌曲信息筛选。
- QQ 音乐等播放器低频更新 SMTC 进度时，歌词仍连续推进；暂停时冻结进度，恢复后立即续播，拖动进度条或单曲循环时跟随新位置。Island 的 Lyric Per-Char State (PRO) 也可用于 SMTC、Hook Render 等非 Driver 模式。
- Manual 或 Driver+ 译文来源会自动获取缺失译文。Components Translation 选择使用译文的组件，Translation Language 设置目标语言。
- Display Mixed Mode 开启且 Island 模块开启时，BetterLyrics 会同时维护灵动岛的正常歌词显示，并使用原有随机混合输出；此时 Display Components 与 Components Translation 被隐藏且不参与输出。选择 Bar Graph、Island 或 Karaoke (PRO) 时会自动启用对应模块。Karaoke 在 BetterLyrics 的 SMTC 模式下依据 BetterLyrics 当前选中的 SMTC 会话状态判断是否暂停。
- Desktop Lyrics 显示组件的详细设置已移至独立的 [Desktop Lyrics（桌面歌词）模块](./DesktopLyrics.md)。手动启用该模块会自动勾选 Display Components 中的 Desktop Lyrics，并保留其他已选组件，不再因此前未勾选而立即关闭；取消勾选时仍会关闭不被视频字幕使用的桌面歌词。在 Render 栏中，Desktop Lyrics 位于 Karaoke 上方。

- Bili Video Helper 在 Island 显示字幕时，歌曲歌词可继续使用其他显示组件。视频助手提供的歌词也支持 Desktop Lyrics 的前后句时间轴显示。视频助手直接选择 Desktop Lyrics 字幕时不依赖本模块，视频来源结束后恢复歌曲桌面歌词。

- Display Components 的勾选会在重启与重新加载配置后保留。恢复模块开关状态时，保留原先选择的显示组件；手动启用模块时仍会选择对应组件。

- Display Components 新增 **Particle Lyrics (PRO)**，选择后自动开启位于 DesktopLyrics 之后的 [ParticleLyrics（粒子歌词）](./ParticleLyrics.md)。也可直接启用该模块，自动勾选组件并保留其他展示方式；Components Translation 也可单独选择此组件，按 Translation Language 与 Components Translation Source 展示译文。支持 HUD Editor 拖动中心、换行对齐、整句及按词或逐字旋转，提供重叠淡入、上下交错、阻尼闪烁和整句锚点错时放大。各字符同步入场与汇聚，可跟随歌词时间轴并微调偏移，保留各自设定的入场时长；连续短句可短暂同屏并各自完成退场。短句可自动加快粒子转场，同屏歌词按字符共享粒子预算；标点与括号内容过滤、粒子闪烁、按词或逐字晃动、鼠标避让、菜单隐藏及暂停动作均在 ParticleLyrics 调节。

## 配置项
- Word Timing Enabled（逐字时序查找）
  - 类型：布尔；默认：true
  - 说明：联网查找当前歌曲的原生逐字歌词，成功后用于 Island、Desktop Lyrics、Particle Lyrics 和 Fancy Text；同时复用完整歌词进行纠错、补齐 Driver 缺失的逐行歌词，并在无驱动时及时提供 Desktop Lyrics 后续句。
- Word Timing Sources（逐字时序来源）
  - 类型：多选；默认：全部
  - 可选：NetEase YRC、AMLL TTML、QQ QRC、Kugou KRC、Bodian AWLRC。只请求已选来源。
- Word Timing Verify Closest Lyrics（核验最接近版本歌词）
  - 类型：布尔；默认：true
  - 说明：常规匹配失败时获取最接近的版本，待实际播放的三句不同歌词完全匹配后启用；忽略制作信息与标点，可在状态命令中查看核验进度。
- Word Timing Title Match / Artist Match / Total Match (0~100)
  - 类型：数值；默认：90 / 0 / 85
  - 说明：跨平台歌曲匹配的标题、歌手和总分门槛。同歌副标题及协作歌手译名差异会参与归一化；版本与时长仍单独检查，降低分数门槛后仍可能被过滤。
- Word Timing Duration Tolerance (ms)
  - 类型：数值；默认：5000
  - 说明：当前歌曲与候选均有时长时，允许相差的毫秒数；歌曲 ID 错配时先核对歌名与歌手，再使用已确认歌曲的时长。不同演唱版本仍会过滤。
- Word Timing Connect Timeout / Request Timeout (ms)
  - 类型：数值；默认：8000 / 15000
  - 说明：连接和单次请求的等待上限，请求超时后继续尝试其他已选来源。
- Async（异步）
  - 类型：布尔；默认：true
  - 说明：在后台处理任务，等待期间可继续操作界面。

- Basic Mode（基本模式）
  - 类型：枚举；默认："Hook Render"
  - 说明：基本模式，决定歌词获取方式。
  - 可选：Driver（驱动）；Driver+（增强驱动）；Hook Render（挂钩渲染）；SMTC；OCR

- GDStudio Lyrics Fallback Enabled（启用 GD 音乐台歌词后备）
  - 类型：布尔；默认：false
  - 说明：SMTC 歌词查找及 MusicOverlay 的 SMTC 来源在网易云未找到合格歌词后，允许请求 GD 音乐台（music.gdstudio.xyz）作为最后后备。接口仅供非商业用途；自动请求至少间隔 7 秒，滚动 5 分钟最多 45 次。

- Unload DLL When Quit（退出时自动卸载DLL）
  - 类型：布尔；默认：false
  - 说明：`Hook Render 挂钩渲染` 模式下，是否在客户端退出时自动卸载 DLL。
- Line Index（行号）
  - 类型：数值；默认：0
  - 说明：OCR 模式识别的结果，歌词取哪一行。0 表示第一行。
- Exclude Non-lyrics Content（排除非歌词内容）
  - 类型：布尔；默认：true
  - 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Skip If Includes Enabled（是否启用如果包含则跳过）
  - 类型：布尔；默认：true
  - 说明：这是行为开关项。建议先按默认值使用，确认行为符合预期后再逐项启停，避免多个开关同时改动造成排查困难。
- Skip If Includes（如果包含则跳过）
  - 类型：文本；默认："<>[]{}%@#\\`"
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Skip If Similarity Greater Than（相似度大于多少则跳过）
  - 类型：数值；默认：0.7f
  - 说明：这是数值型配置。默认值 0.7f 通常在稳定性与效果之间做了平衡，建议小步调整并观察实际变化。
- Remove Extra Characters（移除的额外字符）
  - 类型：文本；默认："=."
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Pause When Menu On（打开菜单时暂停）
  - 类型：布尔；默认：true
  - 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Notify Music Change（通知音乐变化）
  - 类型：枚举；默认："Actionbar"
  - 说明：切歌时的通知。
  - 可选：Off（关闭）；Actionbar（行为栏）；Notify（通知）；Chatter（弹幕）；Title（标题）；WinToast（系统通知）
- Music Player Preset（音乐播放器预设）
  - 类型：枚举；默认："Netease Music"
  - 说明：`OCR 模式`的播放器预设。
  - 可选：Netease Music（网易云音乐）；Kugou Music（酷狗音乐）；QQ Music（QQ音乐）；Custom（自定义）
- Netease Trust Window Title As Fallback（网易云信任窗口标题作为兜底）
  - 类型：布尔；默认：true
  - 说明：选择网易云音乐时可见。在可信网易云 SMTC、ELOG Parser、Driver 及在线曲目信息均不可用，但进度和总时长有效时，采用主窗口标题并将艺人标为 Unknown Artist。固定应用标题会被过滤。优先采用来源为 cloudmusic.exe 的有效 SMTC 信息，再回退真实播放记录及节目详情；关闭此项后仍保留真实元数据读取和旧 ID 核对。
- Kugou Use Taskbar Lyrics（酷狗使用任务栏歌词）
  - 类型：布尔；默认：true
  - 说明：`OCR 模式` 如果选择酷狗音乐，是否是任务栏歌词。
- Window Title（窗口标题）
  - 类型：文本；默认："桌面歌词"
  - 说明：桌面歌词窗口标题。
- Window Class Name（窗口类名）
  - 类型：文本；默认："DesktopLyrics"
  - 说明：桌面歌词窗口类名。
- Lyrics Auto Correct（歌词自动纠正）
  - 类型：布尔；默认：true
  - 说明：`OCR 模式` 下是否自动利用第三方歌词校正识别的歌词。不是很好用。
- Lyrics Fetch Attempt Cooldown (s)（歌词抓取尝试冷却 (秒)）
  - 类型：数值；默认：10
  - 说明：给 `Lyrics Auto Correct（歌词自动纠正）` 用的。
- Lyrics Correction Min Similarity (0~1)（歌词纠正最小相似度 (0~1)）
  - 类型：数值；默认：0.8f
  - 说明：给 `Lyrics Auto Correct（歌词自动纠正）` 用的。
- X Offset（横坐标偏移）
  - 类型：数值；默认：0
  - 说明：`OCR 模式` 下开始识别的区域距离左上角的横坐标起始点。
- Y Offset（纵坐标偏移）
  - 类型：数值；默认：70
  - 说明：`OCR 模式` 下开始识别的区域距离左上角的纵坐标起始点。70 是因为跳过网易云音乐的第一排按钮。如果异常，请改为 0
- Display Components（显示组件）
  - 类型：多选；默认：Island
  - 说明：歌词获取后可同时发送到多个显示组件。旧配置中的 Display Mode 会自动迁移为对应单个组件；旧 Mixed 值会迁移为 Display Mixed Mode。
  - 可选：Title（标题）；Chatter（弹幕）；Notify（通知）；Actionbar（行为栏）；WinToast（系统通知）；Fancy（优美）；Speak（讲述）；MessageBox（消息框）；Island（岛）；Bar Graph（柱状图）；Desktop Lyrics（桌面歌词）；Karaoke (PRO)（卡拉OK（专业版））
- Display Mixed Mode（混合显示模式）
  - 类型：布尔；默认：false
  - 说明：开启原有随机混合输出，并在 Island 模块开启时同步维护灵动岛歌词；开启后隐藏 Display Components。
- Components Translation（翻译组件）
  - 类型：多选；默认：无
  - 说明：选择哪些显示组件使用译文。翻译语言开启后，未选组件仍显示原文。旧配置中的全局翻译会迁移到旧行为对应的组件范围。
  - 可选：Title；Chatter；Notify；Actionbar；WinToast；Fancy；Speak；MessageBox；Island；Bar Graph；Desktop Lyrics；Karaoke (PRO)
- Translation Language（翻译语言）
  - 类型：枚举；默认：Off
  - 说明：选择翻译目标语言。Island 或 Karaoke 的 Translation Source 设为 Manual 且语言为 Off 时，会自动切换为 Chinese 并将对应组件加入 Components Translation。
  - 可选：Off（关闭）；Chinese（中文）；English（英语）；Japanese（日语）
- 桌面歌词的位置、动画、逐字效果、颜色、译文布局和 SMTC 进度倍率请见 [Desktop Lyrics（桌面歌词）模块](./DesktopLyrics.md)。
- Chatter Color（弹幕颜色）
  - 类型：枚举；默认："Rainbow"
  - 说明：选择弹幕时，弹幕颜色。
  - 可选：见 [NAMED_COLOR_BASE_LIST](./NAMED_COLOR_BASE_LIST.md)
- Chatter Type（弹幕类型）
  - 类型：枚举；默认："Top"
  - 说明：选择弹幕时，弹幕的类型。
  - 可选：Scroll（滚动）；Top（顶端）；Bottom（底部）；Reverse（颠倒）；Horizontal（横向）；Vertical（纵向）；Random（随机）
- Actionbar Color（行为栏颜色）
  - 类型：枚举；默认："Colorful"
  - 说明：选择行为栏的时候，行为栏文本的颜色。
  - 可选：见 [NAMED_COLOR_BASE_LIST](./NAMED_COLOR_BASE_LIST.md)
- Language（语言）
  - 类型：枚举；默认："Infer From Music Name"
  - 说明：`OCR 模式` 下的语言选择。
  - 可选：AI Decide（人工智能决定）；Infer From Music Name（从歌名推断）；chi_sim（未收录）；eng（未收录）；jpn（未收录）；osd（未收录）；Custom（自定义）
- Language Candidates (Sep With Semicolon)（语言候选（用分号分隔））
  - 类型：文本；默认："chi_sim;jpn;eng"
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Custom Language（自定义语言）
  - 类型：文本；默认："chi_sim"
  - 说明：语言选择自定义时，采用的语言。chi_sim 表示简体中文。前提是你需要有相应的 Tesseract OCR 模型文件。
- Capture Cooldown (ms)（捕获冷却（毫秒））
  - 类型：数值；默认：700
  - 说明：`OCR 模式` 下的截图冷却，单位毫秒。
- Capture Mode（捕获模式）
  - 类型：枚举；默认：PrintWindow
  - 说明：`OCR 模式` 下的截图方式。`PrintWindow` 表示获取窗口图片，即使窗口有一部分离开屏幕也可以获取完整图像，建议使用。`BitBlt` 是全屏截图并截取，如果窗口离开屏幕就会出问题。
- Translation Cache Entry Limit（翻译缓存条目上限）
  - 类型：数值；默认：500L
  - 说明：控制 BetterLyrics 歌词翻译持久缓存的最大条目数。译文会保存到 output/Cache/lyricsTranslation.txt，重启后可复用；设为 0 时关闭持久缓存。切换 Translation Language 目标语言时，会自动清空内存和文件中的旧译文缓存。
- Off（关闭）
  - 类型：文本；默认："Chinese", "English", "Japanese"
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- MessageBox Mode（对话框模式）
  - 类型：枚举；默认："Background"
  - 说明：对话框模式下，对话框的风格。`Foreground` 会抢占焦点，不建议在使用计算机的时候使用。`Background` 在后台显示，可能被当前窗口遮挡。
  - 可选：Background（背景）；Foreground（前端）
- MessageBox Duration Coefficient（对话框时长系数）
  - 类型：数值；默认：1.0f
  - 说明：这个系数值越大，对话框显示的时间越长。每个对话框显示的基准值和歌词长度有关。如果是驱动模式，则是这一句歌词的实际时长。
- MessageBox Set As Tool Window（将对话框设为工具窗口）
  - 类型：布尔；默认：false
  - 说明：对话框是否设为工具窗口。工具窗口不具有任务栏图标，你无法通过任务栏关闭。好处是不占任务栏位置。
- Bar Graph Lyrics Color（柱状图歌词颜色）
  - 类型：枚举；默认："Blue"
  - 说明：柱状图模式下歌词的颜色。
  - 可选：见 [NAMED_COLOR_BASE_LIST](./NAMED_COLOR_BASE_LIST.md)
- Bar Graph Lyrics Color Jitter（柱形图歌词颜色抖动）
  - 类型：数值；默认：0.05f
  - 说明：柱状图模式下歌词颜色的抖动值，值越大颜色差异越大。
- Bar Graph Lyrics Font Size（柱状图歌词字号）
  - 类型：数值；默认：80
  - 说明：柱状图模式下歌词的字号。
- Bar Graph Lyrics Char Extra Gap（柱状图歌词字符额外间距）
  - 类型：数值；默认：5
  - 说明：柱状图模式下歌词字距额外值。
- Bar Graph Lyrics Opacity (0~1)（柱状图歌词不透明度 (0~1)）
  - 类型：数值；默认：0.9f
  - 说明：柱状图模式下歌词的不透明度。越小越透明。

## 历史更新
- v1.2.3：移除 Remove Letters 配置，旧档案自动清理该选项；歌词保留英文字母，修复英文句首被符号替换、日英混排缺字的问题。
- 36. 为 BetterLyrics 的 Display Mode 显示模式添加一个 Island 灵动岛上显示。带动画。没有歌词时会采用歌名。
- 37. 为 BetterLyrics 的 Exclude Non-lyrics Content 排除非歌词内容添加对特定前缀的检查（例如“作曲：”）
- 38. 修复 Mixed 显示模式下灵动岛歌词可能短暂消失并回到 Idle 信息的问题。
- 29. 添加模块： BetterLyrics，更好的桌面歌词。目前只支持网易云音乐。

## 备注
- 使用 Jieba 分词时，首次分词会自动下载 CppJieba 扩展；下载期间暂用双字切分，安装后可离线使用。

- 该模块可能受系统版本、权限级别、目标进程状态或安全软件策略影响；若功能未生效，优先检查管理员权限、驱动依赖、联网状态与系统兼容性。

## 相关命令
- `/betterlyrics status`（别名 `/betterlyrics stat`、`/betterlyrics st`）：查看歌词模式、显示组件和当前歌词状态。

## 相关模块
- [MusicOverlay (音乐信息)](./MusicOverlay.md)
- [Island (灵动岛)](./Island.md)
- [LyricsPhysics (物理歌词)](./LyricsPhysics.md)
- [AudioVisualizer (音频可视化)](./AudioVisualizer.md)

## 相关资料
- 这里面有教程：[BetterLyrics 更好的歌词专题](/betterlyrics)

- 视频：[实时显示B站视频歌词的 Windows 灵动岛？ Jackal v1.1迎来神秘更新！](https://www.bilibili.com/video/BV1pmLk6NEJK/)
- 历史视频：[能显示歌词的 Windows 灵动岛？ Jackal 0.7a 更新](https://www.bilibili.com/video/BV1Xxx9zsEC4)
