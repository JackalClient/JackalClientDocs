# InGame Renderer
游戏内渲染
分类：Render
模块与配置使用完整英文名 `InGame Renderer`；旧档案中的 `InGameRenderer` 会自动兼容迁移，保留原有设置。
描述：使用 Dear ImGui 将客户端状态直接绘制到目标 OpenGL 或 D3D11 游戏中，支持独占全屏下的 ClickGUI 与 HUD。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 版本属性：常规

## 介绍
InGame Renderer，自 `v1.2.2` 版本加入，支持在 OpenGL 或 D3D11 游戏中显示客户端画面。首次启用前需要先下载 `in-game-renderer` 扩展，模块会自动选择与目标进程架构匹配的组件；升级至 1.0.34 后，卸载并重新注入以使用新版。选择 Minecraft Java 版以外的游戏时，先关闭 `Only Inject Minecraft`。

连接的游戏确认为 Minecraft Java 版，且 MinecraftUtils 的日志解析已开启时，会优先将该游戏设为活动 Minecraft 实例，缺少记录时自动注册。即使游戏暂时不在前台，也可恢复对应会话并继续解析日志事件。

专业版支持注入成功后的渐变手写 hello 动画。默认书写 4 秒，按三次方缓动先慢后快再慢，完成后停留 2 秒、淡出 1 秒。动画独立于 HUD 和菜单显示，注入后播放一次，也可在配置中手动重播。

游戏内界面与桌面客户端共用 Dear ImGui ClickGUI 代码，包含 `Modules`、`Config`、`GUI`、`HUD`、`Sound`、`Search`、`IRC`、`Command`、`Profiles` 和 `About` 页签。支持模块启停、配置分组与显示条件、多选、文本、颜色、快捷键和按钮操作；IRC 与 Command 显示客户端聊天历史，并会把命令执行成功、失败或未知命令的提示发送到游戏内通知。Profiles 可直接加载现有配置档案，Command 输入框位于页面左下角。

`Jackal HUD` 使用多选配置，可同步 ArrayList、Chatter、Notification、Live Stream 观众、Music Overlay、Actionbar、Title、Session HUD、Performance HUD、Island、Chat Bar、Time Display、Desktop Lyrics、Audio Visualizer、Keystrokes、Keystrokes2、Watermark、Player List、Karaoke、Custom HUD、Kill Effects 与 Clipboard ESP。HUD 只在对应桌面模块启用时显示，并随游戏 Present 帧更新；启用菜单隐藏选项时，打开游戏菜单或显示游戏内鼠标都会隐藏 HUD。主要 HUD 支持 `Give Way to Mouse` 鼠标避让，HUD 后方的模糊层会同步淡出。游戏内右下角的 `HudEditor` 可拖动已显示 HUD，并同步到对应模块的位置配置；Custom HUD 每个文本或图片元素使用独立编辑矩形，支持缩放的 HUD 可通过右下角手柄实时调整字号或 Scale。Player List 暂不绘制头像，Custom HUD 支持 Text、Timer、Preset 组合、分段文字颜色与字号，以及本地图片与 GIF 动画的 Tint、透明度、翻转和旋转，并跟随客户端 Tint；图片可使用本地路径或相对于 assets 的路径，多张 GIF 可同时按各自帧时长循环播放，并保留透明与局部帧合成；图片和文字按游戏窗口相对定位，HUD Scale 微调尺寸时保持相对位置，修复靠右、靠下的元素移出屏幕的问题，Red-Orange 等双色预设正常显示，Clipboard ESP 不绘制图片预览。Music Overlay 显示音乐封面，Island 支持 idle 内嵌图标、通知图片与进度图标，Session HUD 显示 Windows 或 Minecraft 头像，LiveStream Audience 显示观众头像并跟随圆形设置；选择 Kill Effects 后可在游戏内显示骷髅和 Valorant 皮肤击杀指示器。旧档案自动补齐 Kill Effects 候选项，原先全选 HUD 的档案会自动启用；部分勾选的档案可手动选择。

游戏内 Notification 与桌面端共用主要布局和消息类型颜色，Solstice 单行面板支持主题色进度填充及柔和外发光，每条通知独立模糊，垂直边距减半。专业版 HUD Blur (PRO) 支持标准 Blur 与 Liquid Glass；液态玻璃结合边缘透镜式折射、轮廓色散和方向性高光，并保留清透中央区域。Arraylist 背景逐行独立模糊，支持 Background Shadow、Background Shadow Blur (PRO) 及强度设置；文字采用柔和光晕，Text Glow Alpha (0~1) 在桌面与游戏内使用相近强度。Audio Visualizer 支持 Normal、Pixel、Capsule（专业版）及横向透明度、亮度变化。

Island 的文字、间距和背景同步适配游戏窗口，支持 Text Glow 柔和发光；通知标题与正文左对齐，进度条宽度以正文最大宽度为限，进出场淡入淡出并保持文字大小稳定。Keystrokes 整组限制在屏幕内，空间不足时等比缩小；Title 使用简洁居中文字显示，长文本适配窗口，保留标题、副标题、颜色、透明度与显示时长。

## 配置项
- ClickGUI Style（ClickGUI 风格）
  类型：枚举；免费版使用 Classic，专业版默认 Solstice (PRO)，可切回 Classic。Solstice 使用独立分类浮窗与顶部导航，各面板可分别拖动，单击标题平滑折叠或展开；左键切换模块，右键展开配置。滚轮平滑移动整组分类，Shift+滚轮横向移动；各列保持完整高度。布尔选项使用滑动开关，长键名保持单行循环滚动，数值配置第一行显示键名及当前值、第二行为线形滑轨和圆形滑块。按钮带主题色并执行相应命令，模块配置省略 Enabled；模块配置显示完整列表，区域最多为十项内容的高度，超出部分使用细滚动条。搜索、配置、IRC 等使用独立页面，Config、GUI、HUD、Sound 页保留完整列表，按内容收紧高度，最大高度保持原有设置并适应游戏窗口。

- Solstice Accent Color / Solstice Gradient Color（Solstice 主题色 / 渐变色）
  类型：颜色；默认橙色与红色，启用模块行由上至下渐变，支持自定义颜色和动态颜色。仅选择 Solstice 时显示。

- Solstice Background Opacity (0~1)（Solstice 背景不透明度）
  类型：数值；默认：0.82，范围：0.1～1.0。仅选择 Solstice 时显示。

- Solstice Column Width（Solstice 列宽）
  类型：数值；默认：240，范围：160～520，随 ClickGUI Scale 缩放。仅选择 Solstice 时显示。

- Injection Animation (PRO)（注入动画）
  类型：枚举；专业版默认 Hello，免费版固定 Off。可选择 `Off / Hello`。

- Animation Scale (PRO)（动画缩放）
  类型：数值；默认：1.0，范围：0.25～2.0。调整居中动画尺寸，画面较小时自动限制在窗口范围内。

- Animation Speed (PRO)（动画速度）
  类型：数值；默认：1.0，范围：0.25～4.0。仅调整书写速度，停留与淡出时长保持不变。

- Animation Color (PRO)（动画颜色）
  类型：枚举；默认：Original Gradient。`Original Gradient` 使用彩色渐变，`Follow Theme` 使用客户端主题色。

- Replay Animation (PRO)（重播动画）
  类型：按钮。选择 Hello 且游戏已注入成功时，点击可重新播放动画。

- Render Timing（渲染时机）
  类型：枚举；默认：After First Exclusive Fullscreen。
  `Exclusive Fullscreen Only` 在目标进入独占全屏时注入，退出全屏后自动卸载；`After First Exclusive Fullscreen` 在首次进入独占全屏后保持到目标进程退出；`Hotkey` 只在按下注入热键时附加。

- Inject Hotkey（注入热键）
  类型：快捷键；默认：Ctrl+Alt+I。

- Unload Hotkey（卸载热键）
  类型：快捷键；默认：Ctrl+Alt+U。

- Only Inject Minecraft（仅注入 Minecraft）
  类型：布尔；默认：开启。开启时忽略进程白名单和黑名单，只接受 Minecraft Java 版。

- Process Whitelist（进程白名单）
  类型：字符串集合；默认：空。非空时只允许列表中的进程映像名。

- Process Blacklist（进程黑名单）
  类型：字符串集合；默认包含系统关键进程与 `Snipaste.exe`。匹配项始终被拒绝，并优先于白名单。

- Persist Last Target（恢复上次目标）
  类型：布尔；默认：开启。Jackal Client 重启后恢复最后一个仍在运行的目标。

- In-Game HUD Enabled（游戏内 HUD）
  类型：布尔；默认：开启。控制游戏内 Jackal HUD 总开关。在桌面端打开菜单并启用 HudEditor 时，游戏内 HUD 暂时隐藏，桌面 HUD 临时显示以便编辑；关闭桌面菜单或停用 HudEditor 后恢复原来的显示方式。

- Jackal HUD
  类型：多选；专业版默认全选，免费版默认勾选所有免费 HUD。Performance HUD、Session HUD、Chat Bar、Karaoke、Player List、Desktop Lyrics 为专业版独有，选项以 `(PRO)` 标记。

- HUD Scale（HUD 缩放）
  类型：数值；默认：1.0，范围：0.25～3.0。游戏内 HUD 按窗口大小自适应，该值用于整体微调文字、面板与效果，拖动时即时预览，HUD 编辑和背景模糊同步适配；ClickGUI 使用独立的 ClickGUI Scale。通知逐条独立模糊，垂直边距按 Notification 配置值的一半计算。

- HUD Scale Mode（HUD 缩放模式）
  类型：枚举；默认：Independent。Independent 在调整后自动按进程名保存 HUD Scale，切换游戏或下次加载相同进程名时自动回填该配置项；Fixed 在所有游戏中使用同一个配置值。

- HUD Blur (PRO)
  类型：枚举；专业版默认 Sync，免费版固定 Never。`Never` 关闭游戏内模糊；`Sync` 跟随桌面 HUD Blur 模块开关；`Always` 即使关闭 HUD Blur 模块，也会在 HUD 与 InGame ClickGUI 背景后应用模糊。

- HUD Blur Strength（HUD 模糊强度）
  类型：数值；默认：30。控制游戏内 HUD 模糊的采样半径，数值越高越模糊，GPU 开销也越高；仅在 `HUD Blur (PRO)` 不是 `Never` 时显示。

- HUD Blur Taps（HUD 模糊采样次数）
  类型：整数；默认：6。控制累积的可分离模糊轮数，数值越高画面越柔和，GPU 开销也越高。

- HUD Blur Brightness（HUD 模糊亮度）
  类型：数值；默认：0.5。调整捕获背景在 HUD 合成前的亮度，Liquid Glass 的清晰与模糊背景同步变化；仅在 `HUD Blur (PRO)` 不是 `Never` 时显示。

- HUD Blur Mode（HUD 模糊模式）
  类型：枚举；默认：Blur。`Blur` 使用标准高斯模糊；`Liquid Glass` 在边缘形成透镜式放大与回卷，沿轮廓产生红蓝色散，并以方向性白色高光表现厚度，中央保留较清透的玻璃质感；`Rain Glass`（雨纹毛玻璃）在高斯模糊上添加大小混合、疏密成簇的水珠和缓慢滑落的拉长雨滴，留下连续弯曲、逐渐收细的清透水痕，结合柔和折射与方向性高光。不同面积面板保持接近的雨滴密度，改善大面板水珠过稀、轨迹断裂及水珠棱角感。

- HUD Glass Refraction / Edge Highlight / Chromatic Aberration / Saturation
  类型：数值。分别控制边缘透镜的放大与回卷强度、方向性高光、沿轮廓法线的红蓝色散和整体饱和度，仅在 `HUD Blur Mode` 为 `Liquid Glass` 时显示。

- ClickGUI Simplified Modules（ClickGUI 简化模块列表）
  类型：枚举；默认：Fold。Never 显示完整模块；Fold 默认只显示游戏适用模块，Classic 点击 Display Complete GUI 临时展开，Solstice 按 Ctrl+E 切换，关闭菜单后恢复简化。Solstice 左下角显示下一次操作：[Ctrl+E] Display Complete GUI 使用主题色，[Ctrl+E] Display Simplified GUI 使用深灰色。Always 始终显示精简列表。模块按原类别排列，空类别自动隐藏，搜索也使用相同名单；名单尚未获取时会显示提示并临时保留完整模块，重启客户端尝试刷新。

- ClickGUI Scale（ClickGUI 缩放）
  类型：数值；默认：2.0。只影响游戏内 ClickGUI，可使用 Ctrl+滚轮调整并持久化。Solstice 平滑缩放分类浮窗的位置、列距、文字与控件，单独拖动后的列也保持相对布局；基础字号增至原来的 120%。箭头键移动分类浮窗，按住 Shift 加速，编辑文本或数值时优先操作当前控件。顶部导航固定在屏幕上方，独立于浮窗缩放和开关动画，窗口较窄时自动换行。

- Font（字体）
  类型：枚举；默认：Client。`Client` 使用桌面客户端当前字体文件，包括资源市场字体；`Legacy` 使用内置系统字体回退；`Custom` 使用 `Custom Font Path`。

- Custom Font Path（自定义字体路径）
  类型：字符串；默认：空。仅 `Font` 为 `Custom` 时显示，支持 UTF-8 路径下的 TTF/OTF；无效路径回退到 Legacy。

- Prefer In-Game Overlay（优先游戏内覆盖层）
  类型：布尔；默认：关闭，仅在开启 `Prevent Duplicate Overlay` 时显示。启用后，已加载组件的游戏窗口可见且未最小化时，自动关闭托盘菜单中的桌面 HUD（包括 Glow）；窗口隐藏、最小化或组件卸载后自动开启桌面 HUD。

- Prevent Duplicate Overlay（避免桌面与游戏内重复显示）
  类型：布尔；默认：开启。非独占全屏且桌面 HUD 已显示时，不再同时绘制游戏内 HUD。

- Release Mouse Cursor（释放鼠标）
  类型：布尔；默认：开启。游戏内菜单打开时释放系统鼠标限制。

- Disallow GUI Open When Cursor Hidden（光标隐藏时禁止打开 GUI）
  类型：布尔；默认：开启。游戏鼠标隐藏时菜单键不会打开 ClickGUI，并显示警告通知。

## 输入与显示行为
- Classic 点击右下角 HudEditor，Solstice 点击顶部 HudEditor，即可进入 HUD 拖动和缩放；再次点击返回菜单，按菜单键可退出编辑。
- Classic 菜单平滑淡入，Solstice 使用约 0.6 秒的 Enlarge II 放大与回缩，连续开关时平滑衔接，关闭时背景同步淡出。拖动时标题栏保持在游戏窗口内；按 `Ctrl+Home` 可将 Classic 菜单居中或恢复 Solstice 浮窗布局与整组滚动。HUD Blur 分别跟随各个浮窗，HUD 编辑移除顶部提示横幅。两种菜单的模块启停遵循客户端通知设置，调整配置使用相应选项音效。游戏窗口收到的鼠标、滚轮和键盘消息由游戏内界面处理。
- `Jackal HUD` 新增 Volume、Opacity Changer 与 IP Tracker（PRO），专业版默认全选。Volume 同步系统和进程音量，IP Tracker 遵循隐私保护与地址隐藏设置；关闭桌面 HUD 后，Title 及 Island 的音量、不透明度进度仍可显示。Arraylist 支持按距离向边缘避让鼠标。
- 多选下拉显示配置键名、已选数量和独立复选项；右侧配置页支持横向滚动。
- Classic 与 Solstice 的 Profiles 页面同步当前配置目录中的档案，新增或移除档案后自动刷新。Custom HUD 支持多个文本元素、分段文字、Preset 组合及静态图片，支持 Tint、透明度、翻转和旋转；多张 GIF 可同时按各自帧时长循环播放，并保留透明与局部帧合成；图片和文字按游戏窗口相对定位，HUD Scale 微调尺寸时保持相对位置，修复靠右、靠下的元素移出屏幕的问题，Red-Orange 等双色预设正常显示。
- Music Overlay 的长标题循环滚动，卡片宽度随文字内容变化，时间轴与时间只在数据有效时显示；SMTC 艺人未知时显示播放来源，网易云音乐使用自己的有效时间轴。状态、标题、艺人和时间轴分别占独立行，时间轴不会与艺人文字重叠。`Auto Hide` 支持 `Off`、`Paused` 和 `Idle`，隐藏时沿最近屏幕边缘滑出，并在播放状态或歌曲变化后恢复。
- Notification 使用黑色卡片、消息类型色底部进度条、自动换行和自适应高度，并采用桌面端的 EaseInExpo 位移与淡出节奏。启动、错误和交互提示统一进入该通道，不再使用旧的右下角消息卡。
- Chat Bar 的新消息按桌面的 `appearLerp` 从左侧进入；动态背景按当前可见内容计算高度，过期消息由背景裁剪，不再保留长时间淡出的空白行。Desktop Lyrics 使用稳定的歌词序号隔离相同歌词的动画状态，当前行滚动和换行按配置缓动，修复重复歌词塌缩和行距异常，并支持逐字状态、高级高亮和暂停显示策略。
- Island 普通状态宽度使用桌面端按 Smooth/Elastic 曲线计算的结果，文字适配当前矩形。通知保持固定字号，标题与正文左对齐，按实际多行文本计算面板宽高，长文本自动换行；进度条对齐正文最大宽度并完整显示，圆角与模糊保持一致，进出场使用淡入淡出。Island 支持多通知堆叠、歌词居中滚动、主歌词关键词高亮与逐句入场，译文保持统一颜色；Converge 按字符汇聚，并按完整配置时长播放，入场节奏更接近桌面端；Garble、Sine、Stagger、Cascade、Converge、Soft Reveal、Tilt、Float 和 Flip 等 PRO 入场效果按配置与持续时间分别执行。按住隐藏快捷键时岛体会持续移出屏幕。Audio Visualizer 支持 Bar Graph 与 Line Wave 的平滑频谱。
- Live Stream 的标题与顶部信息使用桌面字号的 70% 和更紧凑行距。观众 HUD 第二行显示 `[V 财富等级]`、用户等级和带纯色背景的粉丝牌；财富文字使用桌面端财富颜色，用户等级使用深红色，在线人数标签显示为 `Online`。Title HUD 使用主 ImGui 字体绘制，不使用多重偏移文字模拟模糊。
- OpenGL 与 D3D11 均支持 HUD Blur、Liquid Glass 和 Rain Glass，修复部分 OpenGL 游戏中切换 Liquid Glass 后没有效果的问题。模糊背景与覆盖层按最终呈现画面映射，适配画面上下留边、DPI 缩放和不同渲染分辨率，改善部分游戏中的偏移与覆盖层过大问题。游戏内同步 Glow 模块开关及透明度，叠加全屏柔化效果。每个 HUD 使用与实际面板一致的模糊区域及背景圆角，Keystrokes 与 Keystrokes2 的每个按键单独模糊。`HUD Blur Strength` 调整强度，`HUD Blur Taps` 增加模糊层次。
- Desktop Lyrics 的当前行与历史行使用稳定的歌词序号进行缓动，不再因列表重排突然跳到新位置；`X Rate` 使用桌面端锚点语义，Left 从该点向右、Right 从该点向左、Center 以该点居中，主歌词和译文均裁剪在对应文本区域内。`Translation Position=Override` 直接以译文替换当前歌词。`Give Way to Mouse Mode` 支持逐行淡出和整块淡出。Tint、Fade、Karaoke 和 Animation 模式优先使用真实歌词时间轴，没有时间轴时才使用逐字计时。ArrayList 条目带缓动入场、退场与 `Text Glow` 发光，Music Overlay 始终限制在游戏窗口边界内。
- Keystrokes 与 Keystrokes2 采用与 Arraylist 一致的自适应基准，按键文字按矩形尺寸自适应缩小，改善部分游戏中面板过大的问题。Session HUD、Island、Music Overlay、Performance HUD、Chat Bar、Time Display、Player List、Clipboard ESP、IP Tracker、LiveStream Audience 与按键面板支持对应模块的背景阴影开关、颜色、厚度及透明度，阴影同步圆角、HUD 缩放和淡出。Audio Visualizer 的 Bar Graph 支持 Normal、Pixel 和 Capsule (PRO)，并同步四侧反向、像素间距、渐变色与横向 Opacity / Brightness 调制；Wave、Flicker、Periodic 使用桌面端对应设置。跳过直流频段并避免低频重复采样，改善左侧多根柱子始终等高、异常偏高的问题。
- Notification 的 Metro Style 选择 Solstice (PRO) 后，显示单行深色面板、彩色进度填充和柔和外发光；背景与填充透明度沿用桌面端配置。使用 Solstice ClickGUI 时，通知颜色跟随 Solstice Accent Color。
- HUD 使用独立高分辨率字体图集改善大字号清晰度。Give Way to Mouse 使用游戏客户区实时鼠标坐标。Island idle 宽度扣除未绘制的图标槽；Live Stream 的 Host 和 Mod 标识分别使用粉色和黄色；Karaoke 长英文按窗口宽度缩放。ClickGUI 会保留正在编辑的文本草稿，避免再次打开菜单后输入框立即失焦。
- 字体根据模块、HUD、IRC 和命令内容按需补充字形，改善 Island 切换歌词时游戏画面短暂停顿的问题；修复补充字形后打开菜单导致部分游戏崩溃的问题。
- Kill Effects 击杀指示器的位置按游戏窗口比例定位，`X Rate=0.5`、`Y Rate=0.75` 对应水平居中、距顶部四分之三处；调整 HUD Scale 时保留该位置，并同步缩放图像、圆弧与粒子。

## 菜单快捷键
渲染器就绪且目标游戏窗口处于前台时，客户端菜单快捷键交由游戏内界面处理；切换到其他窗口后，快捷键恢复为桌面客户端菜单开关。开启 `Disallow GUI Open When Cursor Hidden` 后，需先显示游戏鼠标才能打开游戏内菜单。

## 生命周期与故障处理
DLL 持续检查 Owner PID 与心跳。客户端崩溃或长时间失联后，DLL 会停止绘制并尝试移除 Hook、自行卸载；如果卸载失败，会隐藏全部 HUD，只保留右下角英文断开提示，不会继续显示最后一份旧快照。

大型 Java/Modpack 进程最多等待 20 秒完成加载；D3D11 游戏支持窗口大小和渲染分辨率变化，切换后自动调整覆盖层。

## 当前限制
- 支持 Windows 上的 OpenGL 2.1 兼容上下文与 D3D11 游戏；D3D9、D3D12、Vulkan 及非 Windows 平台暂未支持。Minecraft Bedrock 需以实际使用的图形后端为准。
- 独占全屏下暂不支持外部输入框、文件选择器和 MessageBox，相关操作会提示先退出独占全屏。
- 当前游戏内覆盖层不具备纹理资源通道，实际图片渲染尚未支持：直播头像、音乐封面、聊天图片和 Island 图片会隐藏占位符，不会显示成 `{wolf.png}` 等文字。Dear ImGui 本身支持纹理，后续需要由客户端解码并通过共享内存传输像素，或在注入端增加受控的纹理资源协议。
- HUD Blur (PRO) 已提供按区域裁切、圆角、亮度、强度和 Liquid Glass，但仍需针对 sRGB、MSAA 和多 FBO 模组继续验证。ArrayList 的 Text Glow 使用柔和光晕，名称与附加信息均可发光；任意桌面自定义 Shader 尚未接入。
