# InGame Renderer
游戏内渲染
分类：Render
描述：在 OpenGL 或 D3D11 游戏内显示 ClickGUI 与 HUD，支持独占全屏。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 版本属性：常规

## 介绍

- InGame Renderer 支持在 Windows 的 OpenGL 或 D3D11 游戏中显示客户端菜单和 HUD。
- 首次启用前，请在 Extensions 下载 in-game-renderer 扩展；更新扩展后重新注入。选择 Minecraft Java 版以外的游戏时，先关闭 Only Inject Minecraft。
- 游戏内菜单可启停模块、修改配置、执行命令、使用 IRC 和加载 Profiles。
- 在 Jackal HUD 中选择需要同步的组件，并开启对应桌面模块。支持歌词、音乐、直播观众、聊天栏、击杀效果、自定义 HUD 等显示。
- 主要 HUD 支持鼠标避让、背景、阴影和专业版模糊效果，相关外观沿用对应模块设置。
- 连接 Minecraft Java 版并开启日志解析后，可联动 AutoL、KillEffects 和会话统计等功能。

- Classic 点击右下角 HudEditor，Solstice 点击顶部 HudEditor，可拖动和缩放已显示 HUD；再次点击返回菜单，按菜单键退出编辑。
- 按 Ctrl+Home 可将 Classic 菜单居中，或恢复 Solstice 浮窗布局与滚动位置。
- 游戏内 Profiles 使用当前配置目录中的档案；编辑中的文本会在重新打开菜单时保留。
- Custom HUD 支持文本、预设组合、静态图片与 GIF；Kill Effects 支持骷髅和 Valorant 皮肤指示器。
- Desktop Lyrics 跟随歌词时间轴，支持译文、逐字效果、滚动、暂停和鼠标避让。
- Music Overlay 可显示封面、曲目与有效的播放时间轴；Island 支持歌词、通知及进度显示。
- HUD Blur (PRO) 提供 Blur、Liquid Glass 和 Rain Glass，可调整强度。

- 渲染器就绪且目标游戏窗口处于前台时，客户端菜单快捷键交由游戏内界面处理；切换到其他窗口后，快捷键恢复为桌面客户端菜单开关。开启 `Disallow GUI Open When Cursor Hidden` 后，需先显示游戏鼠标才能打开游戏内菜单。

## 配置项
- ClickGUI Style（ClickGUI 风格）
  - 类型：枚举；免费版使用 Classic，专业版默认 Solstice (PRO)，可切回 Classic。Solstice 使用独立分类浮窗与顶部导航，各面板可分别拖动，单击标题平滑折叠或展开；左键切换模块，右键展开配置。滚轮平滑移动整组分类，Shift+滚轮横向移动；各列保持完整高度。布尔选项使用滑动开关，长键名保持单行循环滚动，数值配置第一行显示键名及当前值、第二行为线形滑轨和圆形滑块。按钮带主题色并执行相应命令，模块配置省略 Enabled；模块配置显示完整列表，区域最多为十项内容的高度，超出部分使用细滚动条。搜索、配置、IRC 等使用独立页面，Config、GUI、HUD、Sound 页保留完整列表，按内容收紧高度，最大高度保持原有设置并适应游戏窗口。

- Solstice Accent Color / Solstice Gradient Color（Solstice 主题色 / 渐变色）
  - 类型：颜色；默认橙色与红色，启用模块行由上至下渐变，支持自定义颜色和动态颜色。仅选择 Solstice 时显示。

- Solstice Background Opacity (0~1)（Solstice 背景不透明度）
  - 类型：数值；默认：0.82，范围：0.1～1.0。仅选择 Solstice 时显示。

- Solstice Column Width（Solstice 列宽）
  - 类型：数值；默认：240，范围：160～520，随 ClickGUI Scale 缩放。仅选择 Solstice 时显示。

- Injection Animation (PRO)（注入动画）
  - 类型：枚举；专业版默认 Hello，免费版固定 Off。可选择 `Off / Hello`。

- Animation Scale (PRO)（动画缩放）
  - 类型：数值；默认：1.0，范围：0.25～2.0。调整居中动画尺寸，画面较小时自动限制在窗口范围内。

- Animation Speed (PRO)（动画速度）
  - 类型：数值；默认：1.0，范围：0.25～4.0。仅调整书写速度，停留与淡出时长保持不变。

- Animation Color (PRO)（动画颜色）
  - 类型：枚举；默认：Original Gradient。`Original Gradient` 使用彩色渐变，`Follow Theme` 使用客户端主题色。

- Replay Animation (PRO)（重播动画）
  - 类型：按钮。选择 Hello 且游戏已注入成功时，点击可重新播放动画。

- Render Timing（渲染时机）
  - 类型：枚举；默认：After First Exclusive Fullscreen。
- `Exclusive Fullscreen Only` 在目标进入独占全屏时注入，退出全屏后自动卸载；`After First Exclusive Fullscreen` 在首次进入独占全屏后保持到目标进程退出；`Hotkey` 只在按下注入热键时附加。

- Inject Hotkey（注入热键）
  - 类型：快捷键；默认：Ctrl+Alt+I。

- Unload Hotkey（卸载热键）
  - 类型：快捷键；默认：Ctrl+Alt+U。

- Only Inject Minecraft（仅注入 Minecraft）
  - 类型：布尔；默认：开启。开启时忽略进程白名单和黑名单，只接受 Minecraft Java 版。

- Process Whitelist（进程白名单）
  - 类型：字符串集合；默认：空。非空时只允许列表中的进程映像名。

- Process Blacklist（进程黑名单）
  - 类型：字符串集合；默认包含系统关键进程与 `Snipaste.exe`。匹配项始终被拒绝，并优先于白名单。

- Persist Last Target（恢复上次目标）
  - 类型：布尔；默认：开启。Jackal Client 重启后恢复最后一个仍在运行的目标。

- In-Game HUD Enabled（游戏内 HUD）
  - 类型：布尔；默认：开启。控制游戏内 Jackal HUD 总开关。在桌面端打开菜单并启用 HudEditor 时，游戏内 HUD 暂时隐藏，桌面 HUD 临时显示以便编辑；关闭桌面菜单或停用 HudEditor 后恢复原来的显示方式。

- Jackal HUD
  - 类型：多选；专业版默认全选，免费版默认勾选所有免费 HUD。Performance HUD、Session HUD、Chat Bar、Karaoke、Player List、Desktop Lyrics 为专业版独有，选项以 `(PRO)` 标记。

- HUD Scale（HUD 缩放）
  - 类型：数值；默认：1.0，范围：0.25～3.0。游戏内 HUD 按窗口大小自适应，该值用于整体微调文字、面板与效果，拖动时即时预览，HUD 编辑和背景模糊同步适配；ClickGUI 使用独立的 ClickGUI Scale。通知逐条独立模糊，垂直边距按 Notification 配置值的一半计算。

- HUD Scale Mode（HUD 缩放模式）
  - 类型：枚举；默认：Independent。Independent 在调整后自动按进程名保存 HUD Scale，切换游戏或下次加载相同进程名时自动回填该配置项；Fixed 在所有游戏中使用同一个配置值。

- HUD Blur (PRO)
  - 类型：枚举；专业版默认 Sync，免费版固定 Never。`Never` 关闭游戏内模糊；`Sync` 跟随桌面 HUD Blur 模块开关；`Always` 即使关闭 HUD Blur 模块，也会在 HUD 与 InGame ClickGUI 背景后应用模糊。

- HUD Blur Strength（HUD 模糊强度）
  - 类型：数值；默认：30。控制游戏内 HUD 模糊的采样半径，数值越高越模糊，GPU 开销也越高；仅在 `HUD Blur (PRO)` 不是 `Never` 时显示。

- HUD Blur Taps（HUD 模糊采样次数）
  - 类型：整数；默认：6。控制累积的可分离模糊轮数，数值越高画面越柔和，GPU 开销也越高。

- HUD Blur Brightness（HUD 模糊亮度）
  - 类型：数值；默认：0.5。调整捕获背景在 HUD 合成前的亮度，Liquid Glass 的清晰与模糊背景同步变化；仅在 `HUD Blur (PRO)` 不是 `Never` 时显示。

- HUD Blur Mode（HUD 模糊模式）
  - 类型：枚举；默认：Blur。`Blur` 使用标准高斯模糊；`Liquid Glass` 在边缘形成透镜式放大与回卷，沿轮廓产生红蓝色散，并以方向性白色高光表现厚度，中央保留较清透的玻璃质感；`Rain Glass`（雨纹毛玻璃）在高斯模糊上添加大小混合、疏密成簇的水珠和缓慢滑落的拉长雨滴，留下连续弯曲、逐渐收细的清透水痕，结合柔和折射与方向性高光。不同面积面板保持接近的雨滴密度，改善大面板水珠过稀、轨迹断裂及水珠棱角感。

- HUD Glass Refraction / Edge Highlight / Chromatic Aberration / Saturation
  - 类型：数值。分别控制边缘透镜的放大与回卷强度、方向性高光、沿轮廓法线的红蓝色散和整体饱和度，仅在 `HUD Blur Mode` 为 `Liquid Glass` 时显示。

- ClickGUI Simplified Modules（ClickGUI 简化模块列表）
  - 类型：枚举；默认：Fold。Never 显示完整模块；Fold 默认只显示游戏适用模块，Classic 点击 Display Complete GUI 临时展开，Solstice 按 Ctrl+E 切换，关闭菜单后恢复简化。Solstice 左下角显示下一次操作：[Ctrl+E] Display Complete GUI 使用主题色，[Ctrl+E] Display Simplified GUI 使用深灰色。Always 始终显示精简列表。模块按原类别排列，空类别自动隐藏，搜索也使用相同名单；名单尚未获取时会显示提示并临时保留完整模块，重启客户端尝试刷新。

- ClickGUI Scale（ClickGUI 缩放）
  - 类型：数值；默认：2.0。只影响游戏内 ClickGUI，可使用 Ctrl+滚轮调整并持久化。Solstice 平滑缩放分类浮窗的位置、列距、文字与控件，单独拖动后的列也保持相对布局；基础字号增至原来的 120%。箭头键移动分类浮窗，按住 Shift 加速，编辑文本或数值时优先操作当前控件。顶部导航固定在屏幕上方，独立于浮窗缩放和开关动画，窗口较窄时自动换行。

- Font（字体）
  - 类型：枚举；默认：Client。`Client` 使用桌面客户端当前字体文件，包括资源市场字体；`Legacy` 使用内置系统字体回退；`Custom` 使用 `Custom Font Path`。

- Custom Font Path（自定义字体路径）
  - 类型：字符串；默认：空。仅 `Font` 为 `Custom` 时显示，支持 UTF-8 路径下的 TTF/OTF；无效路径回退到 Legacy。

- Prefer In-Game Overlay（优先游戏内覆盖层）
  - 类型：布尔；默认：关闭，仅在开启 `Prevent Duplicate Overlay` 时显示。启用后，已加载组件的游戏窗口可见且未最小化时，自动关闭托盘菜单中的桌面 HUD（包括 Glow）；窗口隐藏、最小化或组件卸载后自动开启桌面 HUD。

- Prevent Duplicate Overlay（避免桌面与游戏内重复显示）
  - 类型：布尔；默认：开启。非独占全屏且桌面 HUD 已显示时，不再同时绘制游戏内 HUD。

- Release Mouse Cursor（释放鼠标）
  - 类型：布尔；默认：开启。游戏内菜单打开时释放系统鼠标限制。

- Disallow GUI Open When Cursor Hidden（光标隐藏时禁止打开 GUI）
  - 类型：布尔；默认：开启。需要先显示游戏鼠标，再使用菜单键打开 ClickGUI。

## 历史更新
太多了，略

## 备注
- 客户端断开后，游戏内 HUD 会停止显示，并提示连接已断开。
- 只支持部分 Jackal HUD，没有提及的 HUD 不会在游戏中绘制。
- 大型 Java 或整合包游戏可能需要最多 20 秒完成加载。窗口大小或渲染分辨率变化后，覆盖层会自动调整。

- 支持 Windows 的 OpenGL 2.1 兼容上下文与 D3D11；D3D9、D3D12、Vulkan 及其他平台暂未支持。Minecraft 基岩版 未测试。
- 独占全屏下使用外部输入框、文件选择器等操作时，请先退出独占全屏。
- Player List 暂不显示头像，Clipboard ESP 暂不显示图片预览；桌面自定义 Shader 暂未接入。
- 尽量不要在具有本地反作弊的游戏中使用，如果该反作弊不讲理，您的账号可能会被封禁。

## 相关命令
无

## 相关模块
- [MinecraftUtils](MinecraftUtils.md)

## 相关资料
- [简单的演示宣传片：Jackal Injection - Imgui × Solstice](https://www.bilibili.com/video/BV14aygzTE7R/)