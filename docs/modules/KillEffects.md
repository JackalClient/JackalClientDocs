# KillEffects
击杀效果
分类：Control
描述：根据 Minecraft 日志检测击杀，显示指示器、播放音效并可联动通知与命令。

## 需求
- 安全级别：常规模块；自定义命令的风险取决于命令内容
- 权限需求：需要可读取的 Minecraft 日志
- 驱动依赖：否
- 联网需求：部分（需要下载击杀指示器皮肤、连杀音效）
- 开发状态：稳定/常规
- 版本属性：普通可用；通知和命令效果为 PRO 功能

## 介绍
- KillEffects 击杀效果模块会自动在 MC 中击杀玩家后弹出指定的效果。
- 启用后自动启用 MinecraftUtils 和 Log Parser Utilities。与 AutoL 的 `Detect Kills = Killed by me` 使用相同的死亡消息与击杀模板解析，不要求启用 AutoL。默认只显示击杀指示器并播放音效；通知和命令仅专业版可用。

## 配置项
| 配置项 | 默认值 | 用途 |
| --- | --- | --- |
| Killed By Me Detection | Strict | Strict 按完整用户名判断本人击杀，忽略大小写；Line Contains Keyword 按提示行中的关键词判断。 |
| Killed By Me Line Contains Keyword | 空 | 仅在关键词模式显示；空值不触发。未知本人用户名时可使用关键词模式。 |
| Trigger Cooldown (ms) | 800 | 效果输出冷却；冷却期间的独立击杀仍计数。 |
| Event Dedup Cooldown (ms) | 2200 | 相同击杀消息的去重时间，最少 1000 毫秒。 |

- Strict 按完整用户名匹配本人击杀，忽略大小写；可通过 `/mclog setname <name>` 手动设置用户名。

- 连杀按 Minecraft 实例分别计数；进入或离开世界、断线、胜利、失败及本人死亡时归零。重新启用模块或切换用户名也会重新计数，重复消息只计一次。

- 启用 InGame Renderer 并在 Jackal HUD 中勾选 Kill Effects 后，击杀指示器可直接显示在游戏内，支持骷髅与 Valorant 皮肤的动画、粒子、位置、缩放及透明度。旧档案会补齐 Kill Effects 候选项，原先全选 HUD 的档案自动勾选，部分勾选的档案需手动启用。

- `Effects` 置顶，为多选 combobox：Kill Indicator、Sound、Notify (PRO)、Command (PRO)。默认选中前两项。只有选择对应效果后才显示附属选项。

| 配置项 | 默认值 | 用途 |
| --- | --- | --- |
| Kill Indicator Style | Skull | Skull 使用 `newblatant.png`；Valorant 使用云端 PNG 图层与原生动画，不播放 MP4 或 GIF。 |
| Kill Indicator Match Sound | true | 仅在 Valorant 指示器启用且 Sound Mode 为 Classic Streak 时显示，按经典连杀音效自动选择视觉皮肤。 |
| Kill Indicator Valorant Preset | Valorant Prime | 仅在 Valorant 模式且关闭 Kill Indicator Match Sound 后显示，可手动选择；包含 31 套皮肤，也可输入云端新增皮肤完整名称。 |
| Kill Indicator X Rate | 0.5 | 指示器中心的横向屏幕比例。 |
| Kill Indicator Y Rate | 0.75 | 指示器中心的纵向屏幕比例。 |
| Kill Indicator Scale | 1.0 | 按所选样式的基础尺寸缩放，Skull 为 96 像素。 |
| Kill Indicator Opacity (0~1) | 1.0 | 不透明度。 |

- Skull 击杀后以 1 秒的放大回弹入场；从击杀时刻起 2.5 秒后开始回弹缩小淡出，3.5 秒时结束。Valorant 按各皮肤时间轴绘制徽章、边框、连杀标记、粒子、入场闪烁、弹跳旋转和淡出；支持六个视觉阶段，后续击杀立即重新播放，不排队。日志无可靠爆头类型时不伪造爆头覆盖层。

- 经典连杀模式下默认开启指示器跟随音效。2021 音效使用 Champions 2021 视觉，2022～2024 或自定义音效没有对应同名 PNG 预设时回退 Skull。音效预设列表已移除 Match Indicator，旧 Profile 已保存的该值仍兼容，以已保存的手动视觉预设为基准；切换同步开关或音效预设会重新准备对应视觉资源。

- Valorant 皮肤首次使用时自动下载；资源尚未就绪时使用 Skull，下载后可正常显示。

- Preview Indicator 和 Preview Sound 分别预览当前的一杀指示器和音效，沿用音量、位置、缩放和透明度设置；可在游戏外使用。首次下载资源最多等待 30 秒。

- 也可使用 `/killeffects preview sound`、`/killeffects preview indicator`。

- `Sound Mode` 默认 Fixed，包含五种模式：

| 模式 | 对应配置 | 说明 |
| --- | --- | --- |
| Fixed | Sound (Fixed)，默认 totem.wav | 动态枚举 assets 内音频及 output/Cache/Sounds 中的音频。 |
| Custom | Sound Path (Custom)，默认空 | 指定固定音频路径。 |
| Classic Streak | Sound Classic Streak Preset，默认 Valorant 2021 | 保留 2021～2024 六级音效，并支持 31 套皮肤。皮肤有五或六级音效，超出后继续使用最后一级。 |
| Custom Streak | Sound Custom Streak Folder Path，默认空 | 文件名的扩展名前必须以数字结尾，从 1 开始，例如 a_1.wav、1.mp3。支持超过六杀，缺少对应级别时使用不超过当前连杀的最高已有级别；文件夹必须含一杀音效。 |
| Folder Random Select | Sound Folder Path (Random Select)，默认空 | 从指定文件夹直接包含的音频中随机选择，不扫描子文件夹。 |

- `Sound Volume (0~100)` 默认 100。支持 wav、mp3、ogg、flac、qoa 及中文路径，单文件最多 32 MiB。空路径或没有匹配音频时不播放。

- 经典音效会自动下载并缓存，已有本地音效可继续使用；首次下载最多等待 30 秒，超时后跳过本次播放。

- `Custom Command` 为多行编辑框，默认：

```text
echo 你击毙了{player}。当前击杀数：{kill}
```

- 调用客户端命令系统，可省略开头的 `/`。`Notify Mode` 可选 Notify、Chatter、Title、Speak、WinToast、Real Chatter，默认 Notify。Real Chatter 使用本人 B站直播间及现有登录设置。`Notify Format` 为多行编辑框，默认：

```text
{cnkill}杀！{player}已被我击毙。
```

- 两种输出共用插值：

| 变量 | 内容 |
| --- | --- |
| {kill} | 当前实例的连杀数，包含本次击杀。 |
| {cnkill} | 汉字连杀数，例如十一、二十一、一百零一。 |
| {win} | 当前 Minecraft 会话的胜利数。 |
| {winstreak} | 当前 Minecraft 会话的连胜数。 |
| {player} | 被击杀玩家的规范化昵称。 |
| {name} | 本人的 Minecraft 昵称。 |

- 胜利与连胜沿用 SessionHUD 的当前玩家或共享统计范围。每个事件保存发生时的计数与昵称，排队消息保留事件发生时的信息。未知占位符保留原文。

## 历史更新
无

## 备注
- 你可以在 `资源市场` 的 `音效` 内找到连杀音效，均以 `valorant` 开头。你不需要手动下载，选择一个预设，客户端会自动准备。

## 相关命令
无

## 相关模块
- [MinecraftUtils](MinecraftUtils.md)

## 相关资料
即将推出。
