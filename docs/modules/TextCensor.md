# Text Censor
文本审查
分类：Window
描述：通过 OCR 或界面元素接口识别前台窗口、客户端窗口与已连接游戏中的文字，对命中关键词的区域进行颜色、模糊或窗口遮挡。

## 需求
- 版本属性：专业版（PRO）
- 权限需求：普通识别无需管理员权限，游戏连接及进程暂停取决于目标权限
- 驱动依赖：否
- 配合模块：使用 OCR 时需要 Tesseract OCR；游戏来源需要已成功连接的 InGame Renderer

## 介绍
- 位于 Window 分类的 Keyword ESP 下方。默认同时使用 OCR 和 UI Element，两种方法分别每 500 毫秒扫描一次。使用 OCR 前设置 Tesseract OCR 的程序路径、识别语言及对应语言数据，最低置信度默认为 85；仅选择 UI Element 时可直接使用。模块列表额外信息仅在当前命中区域数量大于零时显示数量。

- UI Element 读取应用提供的控件文本，优先按命中文字的文本范围定位，控件仅提供名称或值时按控件边界遮挡。应用自绘或未提供可访问文本的区域可交给 OCR 识别。同一区域被两种方法命中时合并遮挡与标签。

- 扫描间隔、OCR 误差和录屏软件兼容性都可能造成内容漏出。直播前请在实际游戏和录屏软件中验证，重要隐私应在内容源直接隐藏。

- 前台窗口与客户端内容分别识别，客户端以遮挡前的内容为准。识别失败时保留已有遮挡，成功识别后连续两次未命中且经过至少一秒才撤销；默认保留已识别窗口的遮挡并随窗口移动，窗口再次聚焦后更新识别结果；覆盖在上方的其他窗口会裁掉相应遮挡。隐藏或最小化时暂时淡出，恢复显示后重新呈现，窗口销毁时清理。

## 配置项
- Method：多选，默认 OCR、UI Element 全选。两种方法独立扫描；Client 和 InGame Renderer Target 仅支持 OCR，取消 OCR 时自动取消这两个来源。
- Source：多选，默认 Client、Foreground Window、InGame Renderer Target 全选。Foreground Window 按所选方法识别当前前台窗口，客户端自身使用 OCR；同时选择 Client 时分别识别两个窗口，前台窗口为客户端时复用一次结果。游戏来源仅在成功注入并挂钩后生效，当前支持至 4096 × 2160 的游戏帧。旧配置的 Screen 自动改为 Foreground Window。
- Scan Cooldown (ms)：默认 500，控制 OCR 扫描间隔，仅在选择 OCR 时显示。
- UI Element Scan Cooldown (ms)：默认 500，控制界面元素扫描间隔，在选择 UI Element 和 Foreground Window 时显示。
- Keyword Sources：多选，默认 Streamer；Streamer 使用直播过滤词，Normal 使用常规敏感词过滤，Custom (PRO) 使用自定义词表。
- Keyword Custom List：字符串列表，默认空，匹配时忽略大小写。
- Keyword Streamer Filter Types：默认 Insult、Politics、Porn、Other，Advertisement 可选。
- Strict Match：默认开启，全字匹配。英语等空格分词语言要求词语两侧为非字母或文本首尾，例如 `bad` 匹配 `bad!`，不匹配 `badge`；中文、日文和韩文等字符可在连续文本中匹配。
- Label Enabled：默认开启，在命中区域中心显示类别标签，适用于桌面与游戏遮挡。
- Label Type：Text（默认）、Abbr、Icon。英文缩写为 Ins、Por、Pol、Ad、Misc，中文为辱、黄、政、广、杂；自定义与普通词表有独立标签与图标。图标从云端获取，加载时使用文字标签。
- Label Color / Label Opacity (0~1)：默认 Colorful / 1，控制文字与图标颜色、不透明度。Window 模式直接在遮挡窗口绘制标签，适用于客户端窗口隐藏或 HUD 关闭的情况。
- Keep When Menu On：默认开启；Foreground Window 来源在客户端菜单打开时保持已有遮挡，关闭菜单后恢复识别。
- Track Foreground Windows：默认开启；切换前台窗口后保留原窗口遮挡，并跟随其位置。按当前窗口层级即时裁剪，只在原窗口露出的区域显示；完全被覆盖时隐藏遮盖层，重新露出后恢复。隐藏、最小化或切换到其他虚拟桌面时暂时淡出，淡出期间也避开上层窗口；窗口销毁时清理，再次聚焦后更新识别结果。
- Fade Out / Fade Out Duration (ms)：默认开启 / 3000；确认未命中、切换未跟踪窗口或窗口隐藏时逐渐淡出。Black Capture 的屏幕标签与边框可淡出，录屏中的黑块可能持续至遮挡关闭。
- Window Outline When Black Capture：默认开启，仅在 Window / Black Capture 模式显示遮挡区域边框。
- Outline Color：默认 Red，在启用上述边框时控制颜色。
- Normal Redact Mode：Color、Blur (PRO)、Window，专业版默认 Blur (PRO)。模糊独立于 HUD Blur 的模式选择。
- Normal Redact Color / Color Opacity (0~1)：默认 Black / 1，控制颜色遮挡。
- Normal Redact Blur Taps / Blur Strength (0~1)：默认 6 / 0.5，控制模糊采样及强度。
- Normal Redact Window Mode：Color 或 Black Capture，默认 Black Capture。Color 创建纯色遮挡窗口；Black Capture 在屏幕上近乎透明，受支持的录屏显示黑色区域。请先验证录屏软件支持。
- Normal Redact Window Color：默认 Black，仅在 Normal Redact Mode 为 Window 且窗口模式为 Color 时显示。
- Normal Redact Window Opacity (0~1)：默认 1，与窗口颜色一起仅在 Window / Color 模式显示；Black Capture 保持近乎透明。窗口置顶、无边框、鼠标穿透且不抢焦点，关闭模块时销毁。
- InGame Redact Mode：Color 或 Blur (PRO)，默认 Blur (PRO)。
- InGame Redact Color / Color Opacity (0~1)：默认 Black / 1。
- InGame Redact Blur Taps / Blur Strength (0~1)：默认 6 / 0.5。
- Accurate Box：默认开启，按 OCR 命中字符位置估算区域范围，仅在选择 OCR 时显示。
- Recognize Min Confidence (0~100)：默认 85，仅用于 OCR。
- Box Extra Width / Height：默认 0，分别向左右或上下各扩展设置值的一半。
- Lag Range：默认关闭；达到区域阈值后，按 Stuck 的进程列表启用 Process 模式，结束后恢复原模式与开关状态。
- Lag Range Only When Streamer Enabled：默认开启。
- Lag Range Region Threshold：默认 5。
- Auto Disconnect：默认关闭，达到阈值且 Streamer 已开启时停止直播，需要已登录直播账号。
- Auto Disconnect Region Threshold：默认 10。

## 历史更新
无

## 备注
- 常规 Color 或 Blur 模式与 Anti Capture 冲突，开启反捕获后文本审查会自动关闭并提示。需要同时使用时选择 Window。卡顿区间会暂停 Stuck 进程列表中的程序，请预先检查目标。

## 相关命令
无

## 相关模块
无

## 相关资料
无
