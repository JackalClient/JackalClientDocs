# FancyTexts
花式文字
分类：Render
描述：显示一些带有动画和特效的花哨文字。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 联网需求：否
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
- FancyTexts（花式文字）用于显示一些带有动画和特效的花哨文字。
- 配合 BetterLyrics 输出原文歌词时，按真实字词边界排列，每个词在自己的开始时间入场，保留词间停顿。来源可在 BetterLyrics 中多选网易云 YRC、AMLL TTML、QQ QRC、酷狗 KRC 和波点 AWLRC。Hook Render 与 Driver+ 断连回退可按歌词校准自动计时；非 Driver 歌词路径缺少可匹配的逐字数据或关闭查找时直接完整显示，Driver 与视频来源保留原有后备动画。
- BetterLyrics 的 Lyrics Scene 默认使用 Custom；选择 Fume 后，整首歌词按歌曲内容稳定乱序并错落排入多栏文章，未唱歌词低亮预显，播放镜头跟随当前行、按真实词时间逐词揭示，并在歌曲末段拉远展示全篇。Fume 不使用常规布局；切入时会自动关闭 Background、3D Perspective 和 Decorations，但这些共用配置仍可查看。缺少逐字时间时，按 Fume Untimed Lyrics 选择跳过、整句显示或模拟推进；只有逐句回调时，文章随收到的歌词逐句积累。Sonnet（商籁）、Luminous（流光）、Mindscape（心象）是三个独立文字布局，可在 Custom 场景的 Enabled Layouts 中选择。
- Sonnet 根据文本与出现位置生成稳定的随机海报构图：主字占据强调区，辅字围绕主字自动换行，结合词宽、标点与歌词停顿形成正向阅读顺序；字号层级、块面比例、对齐和留白共同变化，并可调整平均字符间距。各文字单元按自身开始时间，以可配置概率播放成对叠影和对称收拢运动，切句后沿已规划的镜头路径推进。英文单词与缩写保持完整，日英混排保留原文、空格和英文词边界，长词和大字号按可视空间统一适配。镜头沿排布路径平滑推进，结合逐词聚焦、加减速和轻微弧线运动；坐标与缩放共同缓动，放大时保持平稳。连续两句使用 Sonnet 时，上一句退场与下一句入场沿相同方向衔接，并平滑承接缩放；快歌词会自动缩短转场。
- Custom 与 Fume 场景文字跟随全局 Font Engine 配置；选择 MSDF 可改善大字号和镜头放大时的清晰度，并兼容 Flow 配色与文字特效。启用 Dedicated Font 时，MSDF 按语言使用对应的独立字体路径；关闭后使用全局字体。歌词按最终文字单元预热字形，字形加载期间临时使用当前字体的常规绘制；就绪后以约 160 毫秒的过渡恢复 MSDF 清晰度，排布位置与镜头轨迹保持稳定。字体缺少所需字形时继续使用常规字体后备。
- 同一句歌词在显示期间保持已选布局与文字效果；逐字数据迟到时从后续歌词开始使用，原句保留当前播放方式。Custom 歌词保留英文缩写和标点，断行在同一版式内完成，开场叠影与对称运动效果继续保留。
- 模仿 PV 效果。
- 如果你想实现 `实时PV` ，可以参考底部的视频，配合 `BetterLyrics 更好的歌词` 模块使用。
- 配置路径变化仍会触发字体更新。图集仅在存在正在显示、等待入场或退场中的花式文字时按所需语言加载；没有花式文字时不加载，也不重试旧失败请求。
- 需要诊断时，警告会注明字体文件读取失败、图集加载失败或缺少具体 Unicode 字形，并显示最后尝试的字体路径。手动或其他功能产生的花式文字也可使用独立字体。

## 配置项
- Sonnet Camera Zoom Scale (1.0~8.0)（商籁镜头缩放）
  - 类型：数值；默认：4.0；范围：1.0～8.0
  - 说明：在 Custom 场景开启 Camera Movement 后生效，控制 Sonnet 镜头的放大倍率。长词和大字号会按可视空间限制实际倍率，保持焦点文字可读。
- Sonnet Camera Easing Speed (0~1)（商籁镜头缓动速率）
  - 类型：数值；默认：0.08；范围：0～1
  - 说明：控制 Sonnet 镜头坐标和缩放的跟随速率、逐词聚焦的平滑程度与连续切句的转场时长。调小更柔和、转场更慢，调大更紧凑；设为 0 使用最柔和的跟随，歌词仍正常推进。
- Sonnet Entrance Effect Probability (0~1)（商籁入场效果概率）
  - 类型：数值；默认：0.5；范围：0～1
  - 说明：开启 Text Effects 后，按文字单元独立决定是否使用成对叠影与对称收拢入场。0 关闭此项入场效果，1 让全部单元使用，0.5 表示每个单元有 50% 概率使用；基础淡入及其他已选文字效果沿用原有设置。概率在生成排布时确定，每个被选中的单元到自身开始时间时播放，后续单元同样适用。调整后应用于新生成的文字。
- Sonnet Transition Blur（商籁转场模糊）
  - 类型：布尔；默认：true
  - 说明：相邻 Sonnet 歌词衔接时为退场文字添加渐强模糊；关闭后仅使用原有的镜头与淡出转场。短时长相邻歌词可延续镜头运动方向与缩放，连贯呈现。
- Sonnet Character Spacing Scale (0.1~4.0)（商籁字符间距倍率）
  - 类型：数值；默认：1.0；范围：0.1～4.0
  - 说明：控制 Sonnet 排布中文字元素之间的平均留白，调小更紧凑，调大更疏朗；词级分词时调整词块间距。Camera Movement 关闭时同样生效，新生成的文字使用当前值。整体排布会自动适配窗口，实际像素间距随缩放变化。
- Dedicated Font（独立字体）
  - 类型：布尔；默认：true
  - 说明：为 FancyText 使用按语言配置的独立字体；Custom 与 Fume 的 MSDF 与常规字体绘制均遵循对应语言的 Dedicated Font Mode、Dedicated Select Font 与 Dedicated Custom Font。关闭后使用全局字体；常规高分辨率图集也作为 MSDF 字形暂不可用时的后备。
- Dedicated Font Import Size（独立字体导入大小）
  - 类型：数值；默认：128
  - 说明：控制 FancyText 专用字体图集的导入尺寸。调大可减少大字号文字的模糊，但会增加该专用图集的显存占用。
- Dedicated Font Max Codepoints（独立字体最大码点数）
  - 类型：数值；默认：400
  - 说明：限制 FancyText 专用图集缓存的动态码点数量。超过上限时会淘汰最久未使用的字符；正在入场、显示、退场或等待预布局播放的文字会保留到动画结束，弹跳物理退场也会继续使用对应语言字体。
- Dedicated Font Strict Character Language（独立字体严格字符语言判定）
  - 类型：布尔；默认：true
  - 说明：开启时按字符编码分别使用中文、英文或日文字体；关闭时按整句中占比最高的语言选择字体，并保持每句歌词在显示期间使用同一字体。
- Japanese Song Detection（日语歌曲判定）
  - 类型：布尔；默认：true
  - 说明：开启后，整首歌的假名占比大于 30% 时视为日语歌；单句假名占比大于 50% 时也视为日语歌词。日语歌或日语歌词中的汉字优先使用日文字体。歌曲判定只用于歌词自动生成的 FancyText，手动触发的文字始终按自身内容判定。
- Dedicated Font Mode (Default)（默认独立字体模式）
  - 类型：枚举；默认：Client；开启 Dedicated Font 后显示。
  - 说明：Client 使用客户端主字体文件并保留独立字符池；Select 从字体名称列表选择；Custom 使用自定义路径。
- Dedicated Select Font (Default)（默认独立字体选择）
  - 类型：枚举；默认：Google Sans；仅在对应语言的 Select 模式下显示。
  - 说明：名称来自字体文件内部信息；本地 assets 与资源市场已下载字体在前，系统字体在后，同名时优先本地。初始化时读取一次，之后使用 `/font updatelist` 手动更新。
- Dedicated Custom Font (Default)（默认独立字体自定义路径）
  - 类型：文本；默认：空字符串；仅在对应语言的 Custom 模式下显示。
  - 说明：填写字体文件路径，也可通过文件选择器指定；留空或文件不存在时使用客户端主字体。
- Dedicated Font Mode (Chinese)（中文独立字体模式）
  - 类型：枚举；默认：Client；开启 Dedicated Font 后显示。
  - 说明：Client 使用客户端主字体文件并保留独立字符池；Select 从字体名称列表选择；Custom 使用自定义路径。
- Dedicated Select Font (Chinese)（中文独立字体选择）
  - 类型：枚举；默认：Google Sans；仅在对应语言的 Select 模式下显示。
  - 说明：名称来自字体文件内部信息；本地 assets 与资源市场已下载字体在前，系统字体在后，同名时优先本地。初始化时读取一次，之后使用 `/font updatelist` 手动更新。
- Dedicated Custom Font (Chinese)（中文独立字体自定义路径）
  - 类型：文本；默认：空字符串；仅在对应语言的 Custom 模式下显示。
  - 说明：填写字体文件路径，也可通过文件选择器指定；留空或文件不存在时使用客户端主字体。
- Dedicated Font Mode (English)（英文独立字体模式）
  - 类型：枚举；默认：Client；开启 Dedicated Font 后显示。
  - 说明：Client 使用客户端主字体文件并保留独立字符池；Select 从字体名称列表选择；Custom 使用自定义路径。
- Dedicated Select Font (English)（英文独立字体选择）
  - 类型：枚举；默认：Google Sans；仅在对应语言的 Select 模式下显示。
  - 说明：名称来自字体文件内部信息；本地 assets 与资源市场已下载字体在前，系统字体在后，同名时优先本地。初始化时读取一次，之后使用 `/font updatelist` 手动更新。
- Dedicated Custom Font (English)（英文独立字体自定义路径）
  - 类型：文本；默认：空字符串；仅在对应语言的 Custom 模式下显示。
  - 说明：填写字体文件路径，也可通过文件选择器指定；留空或文件不存在时使用客户端主字体。
- Dedicated Font Mode (Japanese)（日文独立字体模式）
  - 类型：枚举；默认：Client；开启 Dedicated Font 后显示。
  - 说明：Client 使用客户端主字体文件并保留独立字符池；Select 从字体名称列表选择；Custom 使用自定义路径。
- Dedicated Select Font (Japanese)（日文独立字体选择）
  - 类型：枚举；默认：Google Sans；仅在对应语言的 Select 模式下显示。
  - 说明：名称来自字体文件内部信息；本地 assets 与资源市场已下载字体在前，系统字体在后，同名时优先本地。初始化时读取一次，之后使用 `/font updatelist` 手动更新。
- Dedicated Custom Font (Japanese)（日文独立字体自定义路径）
  - 类型：文本；默认：空字符串；仅在对应语言的 Custom 模式下显示。
  - 说明：填写字体文件路径，也可通过文件选择器指定；留空或文件不存在时使用客户端主字体。
- 旧 Dedicated Font Path 配置自动迁移到对应语言的 Custom 模式，保留原字体；无法明确判断语言时使用 Default 槽。系统字体集合使用文件中与当前渲染器一致的首个字体。
- 手动触发的 FancyText 按自身动画时长显示。

- FancyText 还会随机使用短句收拢/展开、左对齐镜像竖排运镜，以及逐字不同速度的横向字符雨入场与下坠退场效果。

- 文字可低概率叠加纵向翻转倒影或缓慢漂移的虚影。方块遮罩只覆盖部分字符，并以 EaseOutCubic 展开后从另一侧收缩。中文或日文内容有 5% 概率附带小字号英文单词装饰，其中 20% 使用大字距，宽度会自动限制在屏幕范围内。

- English Decoration Chance (0~1)（英文装饰概率（0~1））
  - 类型：小数；默认：0.05
  - 说明：控制中文或日文内容生成英文单词装饰的概率。
- English Decoration Scale（英文装饰缩放）
  - 类型：小数；默认：1.0
  - 说明：控制英文单词装饰的字号缩放，运行时限制在 0.1 到 3.0。
- Async（异步）
  - 类型：布尔；默认：true
  - 说明：在后台处理任务，等待期间可继续操作界面。
- Hide When Menu On（菜单打开时不显示）
  - 类型：布尔；默认：false
  - 说明：这是行为开关项。建议先按默认值使用，确认行为符合预期后再逐项启停，避免多个开关同时改动造成排查困难。
- Module Status Auto Switch（模块状态自动切换）
  - 类型：布尔；默认：true
  - 说明：这是行为开关项。建议先按默认值使用，确认行为符合预期后再逐项启停，避免多个开关同时改动造成排查困难。
- Show Duration (ms)（显示时长（毫秒））
  - 类型：数值；默认：3000L
  - 说明：用于控制检测/刷新/动画节奏。默认值 3000L 以稳定为主；调小会更灵敏但可能增加资源占用，调大则更省资源但响应更慢。
- Lyrics Scene（歌词场景）
  - 类型：枚举；默认："Custom"
  - 说明：Custom 保留 Fancy Text 常规行为；Fume 将歌词错落分栏并随播放揭示，同时以全篇构图聚焦当前行；已有逐字数据时使用真实字词时间。
  - 可选：Custom（自定义）、Fume（浮名）
- Fume Untimed Lyrics（浮名无逐字歌词策略）
  - 类型：枚举；默认：Sine
  - 说明：控制缺少逐字数据的歌词行。Skip 直接跳过；Full 在该句开始时完整呈现；Linear 按句时长线性推进；Sine 按 EaseInOutSine 先慢后快再慢推进。真实逐字数据始终优先。Driver、SMTC 与视频字幕可按整段行时间轴排布；仅收到当前句时按已收到的歌词逐句积累，推进时长使用该句已知时长或 Show Duration。
  - 可选：Skip（跳过）、Full（整句）、Linear（线性）、Sine（正弦缓动）
- Fume Hide When Paused（暂停时隐藏浮名）
  - 类型：布尔值，默认：true
  - 说明：音乐暂停后在 300 毫秒内淡出 Fume 歌词；手动关闭 Fancy Text 时会立即清除歌词。
- Text Effects（文字效果）
  - 类型：布尔；默认：true
  - 说明：仅在 Custom 场景启用所选文字效果。
- Fume Highlight Square Color（浮名高亮方块颜色）
  - 类型：Color，默认：Blue
  - 说明：设置 Square Background 与 Square Hat 高亮矩形的颜色。
- Fume Highlight Target（浮名高亮目标）
  - 类型：枚举，默认：Word
  - 说明：Word 在空格分隔的歌词中按词高亮，在其他语言中按字符高亮；Character 始终按字符高亮。
- Fume Outro Fade（浮名结尾淡出）
  - 类型：布尔值，默认：true
  - 说明：在歌曲 Outro 时长内逐渐淡出全部歌词。
- Fume Camera Rotation (PRO)（浮名镜头旋转）
  - 类型：布尔值，默认：true（专业版）
  - 说明：切换当前歌词行时随机改变镜头角度，角度按正态分布生成。
- Fume Camera Rotation Amplitude（浮名镜头旋转幅度）
  - 类型：数值，默认：12 度
  - 说明：设置镜头随机旋转的最大幅度；镜头摇晃开启时也会扰动旋转角。
- Fume Zoom Scale (1.0~8.0)（浮名镜头缩放）
  - 类型：数值；默认：4.0
  - 说明：设置播放镜头缩放，4.0 表示 400%。
- Fume Camera Easing（浮名镜头缓动）
  - 类型：布尔；默认：true
  - 说明：启用镜头平滑跟随；关闭后镜头立即跟随目标。
- Fume Camera Easing Speed (0~1)（浮名镜头缓动速率）
  - 类型：数值；默认：0.14
  - 说明：调整镜头跟随目标的速度。
- Fume Camera Shake Enabled (PRO)（浮名镜头摇晃）
  - 类型：布尔；默认：true；专业版
  - 说明：启用自然镜头摇晃。
- Fume Camera Shake Speed（浮名镜头摇晃速率）
  - 类型：数值；默认：0.8
- Fume Camera Shake Intensity（浮名镜头摇晃强度）
  - 类型：数值；默认：0.7
- Fume Highlight Mode (PRO)（浮名高亮模式）
  - 类型：枚举；免费版固定为 Off，专业版默认 Bright
  - 说明：可选 Off、Bright、Square Background、Square Hat。
- Fume Highlight Square Opacity (0~1)（浮名高亮方块不透明度）
  - 类型：数值；默认：0.8
- Fume Read Character Opacity (0~1)（浮名已读字符不透明度）
  - 类型：数值；默认：1.0
- Fume Unread Character Opacity (0~1)（浮名未读字符不透明度）
  - 类型：数值；默认：0.2
- Fume Ready Character Opacity (0~1)（浮名当前句待唱字符不透明度）
  - 类型：数值；默认：0.5
- Scale（比例）
  - 类型：数值；默认：100
  - 说明：这是数值型配置。默认值 100 通常在稳定性与效果之间做了平衡，建议小步调整并观察实际变化。
- Fixed Text（固定文本）
  - 类型：文本；默认："阿诺头顶怎么尖尖的"
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Cut Words（分词）
  - 类型：枚举；默认："Jieba"
  - 说明：Jieba 使用 `assets/jieba` 中的本地词典和模型，按中文词语切分，无需联网，与 TextInjector 共用。资源缺失时回退到本地双字切分。Single 和 Double 按字符数切分；在线模式会将文本发送至对应服务。
  - 可选：Jieba（结巴分词）；Single（单个）；Double（两个）；API；API 2；Bili Suggestion（哔哩建议）
- Color（颜色）
  - 类型：枚举；默认："Colorful"
  - 说明：用于控制视觉配色。建议先选对比度高的配色保证可读性；若是动态颜色，注意在复杂背景下的辨识度。
  - 可选：Flow（流动）；其余颜色见 [NAMED_COLOR_BASE_LIST](./NAMED_COLOR_BASE_LIST.md)
- Flow（流动）
  - 类型：通用；默认：NAMED_COLOR_BASE_LIST
  - 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
- Random Rotation（随机旋转）
  - 类型：布尔；默认：true
  - 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Random Rotation Start Coefficient（随机旋转起始系数）
  - 类型：数值；默认：1.0f
  - 说明：这是数值型配置。默认值 1.0f 通常在稳定性与效果之间做了平衡，建议小步调整并观察实际变化。
- Random Rotation End Coefficient（随机旋转结束系数）
  - 类型：数值；默认：1.0f
  - 说明：这是数值型配置。默认值 1.0f 通常在稳定性与效果之间做了平衡，建议小步调整并观察实际变化。
- Fog Enabled（启用雾效果）
  - 类型：布尔；默认：false
  - 说明：这是行为开关项。建议先按默认值使用，确认行为符合预期后再逐项启停，避免多个开关同时改动造成排查困难。
- Fog Opacity (0~1)（雾不透明度 (0~1)）
  - 类型：数值；默认：0.6f
  - 说明：用于控制透明度。默认值 0.6f 兼顾可见性和遮挡；如果你觉得挡视线可小幅下调，若看不清可小幅上调。
- Fog Color（雾颜色）
  - 类型：枚举；默认："Black"
  - 说明：用于控制视觉配色。建议先选对比度高的配色保证可读性；若是动态颜色，注意在复杂背景下的辨识度。
  - 可选：Transparent（透明）；其余颜色见 [NAMED_COLOR_BASE_LIST](./NAMED_COLOR_BASE_LIST.md)
- Parallax Intensity（视差强度）
  - 类型：数值；默认：0.8f
  - 说明：这是数值型配置。默认值 0.8f 通常在稳定性与效果之间做了平衡，建议小步调整并观察实际变化。
- Fade In Duration (ms)（淡入时长（毫秒））
  - 类型：数值；默认：500L
  - 说明：用于控制检测/刷新/动画节奏。默认值 500L 以稳定为主；调小会更灵敏但可能增加资源占用，调大则更省资源但响应更慢。
- Fade Out Duration (ms)（淡出时长（毫秒））
  - 类型：数值；默认：800L
  - 说明：用于控制检测/刷新/动画节奏。默认值 800L 以稳定为主；调小会更灵敏但可能增加资源占用，调大则更省资源但响应更慢。
- Opacity Min (0~1)（不透明度最小值 (0~1)）
  - 类型：数值；默认：0.7f
  - 说明：用于控制透明度。默认值 0.7f 兼顾可见性和遮挡；如果你觉得挡视线可小幅下调，若看不清可小幅上调。
- Opacity Max (0~1)（不透明度最大值 (0~1)）
  - 类型：数值；默认：0.9f
  - 说明：用于控制透明度。默认值 0.9f 兼顾可见性和遮挡；如果你觉得挡视线可小幅下调，若看不清可小幅上调。
- Opacity Period (ms)（不透明度周期（毫秒））
  - 类型：数值；默认：6000L
  - 说明：用于控制透明度。默认值 6000L 兼顾可见性和遮挡；如果你觉得挡视线可小幅下调，若看不清可小幅上调。

- `Fume Camera Preference` 默认 Stable，四种偏好均沿用镜头缓动开关与速率：

| 选项 | 效果 |
| --- | --- |
| Stable | 始终以当前歌词中心为目标，保持配置缩放 |
| Natural | 在当前歌词中心和当前词中心的中点懒跟随，按目标构图自适应缩放；切句时优先平移保持当前词可见，不因镜头尚未跟上而突然缩小 |
| Focus | 跟随当前词中心，适合很长的歌词 |
| Zoom | 居中当前行，长句自动缩小以容纳整行，短句恢复配置缩放 |

- Word 高亮按空格划分完整单词，中文、日文等无空格分词文本按字符处理；Character 始终按字符。Square Background 为每个当前单元绘制一个完整矩形。

- Fume Highlight Square Background Easing (PRO)：默认关闭，仅专业版 Square Background 模式可用；矩形平滑移动和缩放到当前单元，中途切换会从当前位置转向新目标。
- Fume Highlight Square Background Easing Speed (0~1)：默认 0.22，仅开启上述缓动后显示，控制背景矩形跟随速度。

- `Fume Outro Fade` 从最后一句歌词结束开始，按播放器的歌曲总时长持续淡出至歌曲结束；未获取有效总时长时不提前淡出。Camera Shake 在尾奏期间仍然生效，但仅在 Camera Rotation 开启时改变旋转角。混合语言和标点字符会在实际绘制字体中预加载。

## 历史更新
- 修复 Select 模式的字体下拉列表只显示原有字体、执行 `/font updatelist` 后仍未更新的问题；可用 `/font parse <path...>` 查看字体内部名称及详细信息。
- v1.2.3：Sonnet 改为主字占区、辅字绕排的随机海报构图，支持自动断行、平均字符间距、镜头缩放与缓动；各单元独立播放叠影与对称收拢入场，新增默认 0.5 的效果概率，移除 BetterLyrics 的 Remove Letters 配置，修复英文句首符号前移及日英混排缺字，改善可见文字字体覆盖异常；Custom 与 Fume 的 MSDF 遵循按语言配置的独立字体，关闭独立字体时使用全局字体，改善放大清晰度；字形就绪后平滑恢复 MSDF，修复部分歌词整句模糊；Sonnet 新增默认开启的转场模糊；Fog 根据字号远近影响文字，Parallax Intensity 产生近大远小的位移；短时长相邻歌词延续镜头衔接；Fume 新增无逐字歌词的 Skip、Full、Linear、Sine 策略，默认正弦缓动推进。
- v1.2.0：增加并默认使用 Jieba 本地分词，与文本注入器共用词典和模型。
- v1.1.6：独立字体默认最大码点数调整为 400，降低大字号字体图集因字符过多而显示异常的风险；BiliVideoHelper 字幕使用 Fancy 时，视频暂停或结束后文字与背景会正常淡出。
- 35. 改良 Fancy Text 的渲染，添加了三种新布局: 阻止元素超出屏幕范围
- 36. 为 Fancy Text 添加配置：
- 32. 添加新模块：FancyTexts，显示花哨的文字。

## 备注
- 配合更好的歌词模块使用更佳。

## 相关命令
- `/fancytext [content...]`
- 显示花式文字。

## 相关模块
- [BetterLyrics (更好的歌词)](./BetterLyrics.md)
- [AudioVisualizer (音频可视化)](./AudioVisualizer.md)
- [LyricsPhysics (物理歌词)](./LyricsPhysics.md)

## 相关资料
- 视频演示：[C++根据音乐实时生成文字PV (?)](https://www.bilibili.com/video/BV15b9GB8EX5)
- 视频演示：[【实时PV】Credits EX - Frums](https://www.bilibili.com/video/BV1Rw9uBnEdQ)
- 视频演示：[【C++实时PV】サイエンス (科学) /MIMI feat.重音テトSV](https://www.bilibili.com/video/BV1MY536nEFp)
