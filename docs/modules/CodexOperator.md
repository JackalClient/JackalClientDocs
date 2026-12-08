# Codex Operator
Codex 操作器
分类：Window
描述：监视已捕获的 Codex CLI 终端窗口，并按窗口标题自动发送批准按键。

## 需求
- 安全级别：自动批准属于高风险操作，仅应捕获可信任务的终端
- 权限需求：需要能够向目标终端发送窗口消息或模拟输入；受目标进程权限限制
- 驱动依赖：否
- 联网需求：窗口监视与按键操作本身不需要联网
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
- `Codex Operator` 位于 Window 类目、`Keyword ESP` 下方，用于锁定一个 Codex CLI 终端窗口，并在窗口标题包含 `Action Required` 时自动发送批准键 `1`。

- 打开 Codex CLI 终端，将其置于前台，按 Capture Key（默认 LCtrl+LAlt+O）捕获窗口。
- 开启模块后自动监视批准请求；可同时监视多个窗口，再次对已捕获窗口按快捷键可移除。
- HUD 开启且尚未捕获窗口时，显示 Waiting for capture。
- Check Terminal 开启时，只允许捕获受支持的控制台或 Windows Terminal 窗口。

## 配置项
- WMessage：向目标终端发送 Window Message Types 中选定的消息，默认 WM_KEYDOWN 和 WM_KEYUP。Set Foreground Window 默认开启，批准前显示倒计时并等待输入空闲，操作后切回原窗口。
- Simulation：倒计时后切换到目标终端模拟按键；Focus Back After Approval 可在批准后切回原窗口。
- Chain：先尝试 WMessage，失败后自动使用 Simulation。
- 当前正在目标终端操作时，Simulation 的批准倒计时最多为 0.5 秒；倒计时结束后最多再等待三秒，待按键松开后执行。
- Cursor Hidden Actions、Fullscreen Actions 和前台进程黑名单可分别控制暂停倒计时和隐藏 HUD。鼠标移动本身不计为输入活动。
- Sound Enabled (PRO) 控制事件音效，可分别为新请求、成功和失败选择内置音效、自定义文件或文件夹。
- Minimize After Approval 可选 Always、Same As Previous（默认）或 Never，控制批准后的最小化行为。
- Allow Retry 开启后，可用 Retry Max Attempts 和 Retry Interval (ms) 设置重试次数与间隔。

- `HUD Progress Bar Style` 可选择 `Classic` 或 `M3 Wavy (PRO)`，免费版默认 Classic，专业版默认 M3 Wavy。开启 HUD 倒计时进度时可调整该选项；波浪进度线带柔和发光。批准倒计时结束后，文字与进度条保持最后显示状态并一起淡出，鼠标避让也作用于整条进度线和轨道。

- `Notify Capture` 和 `Notify Approval` 支持 `Off`、`Notify`、`Chatter`、`WinToast`、`Actionbar`。HUD 支持颜色、缩放和相对坐标配置；Chain、Simulation 及开启 `Set Foreground Window` 的 WMessage 共用批准倒计时、输入空闲等待和进度条配置。输入等待 HUD 显示 `Input Idle Delay (s)` 的剩余空闲等待时间，进度条随该时间缩短；再次输入时重置空闲等待进度，等待结束后恢复显示批准倒计时进度，等待期间批准倒计时保持暂停。`Fullscreen Actions` 的隐藏 HUD 选项仅在当前前台窗口为全屏时生效。

- HUD 在空闲状态下自动隐藏；显示与隐藏之间使用 500 毫秒淡入淡出。开启 `HUD Give Way to Mouse` 后，鼠标移入 HUD 区域时整体不透明度平滑降低至 20%；WMessage 模式下，当前前台窗口已经是目标时，按键提示会改为移除目标窗口。按键提示现在使用前景色填充的紧凑矩形徽章，徽章内文字字号为原来的 50%，右侧描述文字保持原字号。开启重试后，WMessage 的中间失败会短暂显示终端编号和尝试次数。

- 只要存在捕获目标，Arraylist 额外信息会显示目标数量；当倒计时因输入、全屏、隐藏光标或前台进程黑名单而暂停时，会显示 `Paused`。

- `Approve Key` 自定义批准按键，默认是 `1`；`Focus to Approval Delay (s)` 控制前台批准流程实际聚焦后到发送按键或消息之间的等待时间，默认 0.5 秒。需要切换到目标时使用客户端统一的窗口聚焦流程；目标已经位于前台时，不重复聚焦，也不额外等待该聚焦延迟。Simulation 确认目标在前台后才发送模拟按键。切换批准模式或调整 `Set Foreground Window` 时，重置重试次数、倒计时及失败状态，并立即重新检查目标。

- WMessage 无法输入时，可切换到 Simulation，或使用 Chain 自动回退。

## 历史更新
无

## 备注
无

## 相关命令
无

## 相关模块
无

## 相关资料
无
