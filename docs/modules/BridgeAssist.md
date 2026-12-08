# BridgeAssist
搭路辅助
分类：Control 控制
描述：用于按节奏切换潜行与放置操作。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 联网需求：部分
- 开发状态：正常
- 版本属性：普通可用

## 介绍
- BridgeAssist 按所选触发组合与放置速率交替执行潜行和放置，可自定义键位并查看本次操作计数。

## 配置项
- Trigger Condition 是开始条件，多选 Backward / Left / Right / Sneak / Place；默认 Backward、Right、Sneak、Place，必须全部按住才开始。
- Keep Condition 是保持条件，候选项相同，默认 Backward、Right；运行时全部满足才继续。未勾选的潜行键、放置键在开始后可松开，空选保持条件时持续运行直到中断。
- 触发与保持条件按真实键鼠输入判断。
- Interrupt Key 1/2/3/4 默认 E、Esc、T、/。操作期间按任意一个立即中断；打开客户端 ClickGUI、切换窗口或关闭模块也会停止。
- 中断后需要先松开开始组合，再重新按下，避免中断键松开后立即重启。
- Check Window 默认开启，仅在识别到 Minecraft 时运行。打开菜单或切换目标窗口会停止操作。

- Speed Preset：Speed / Regular / Slow / Sneak，默认 Regular。选择预设时套用对应 BPS，之后可手动调整；Profile 保留保存的自定义值。
- 速度参考值：Speed 3.0、Regular 2.29、Slow 1.65、Sneak 1.3 BPS。
- BPS 默认 2.29。输入间隔、渲染帧率或服务器延迟可能使实际放置速率低于目标。
- Input Method：SendInput / WMessage / Simulation，默认 SendInput。
- Backward Key / Left Key / Right Key 默认 S / A / D，Sneak Key 默认左 Shift，Place Key 默认鼠标右键；支持自定义组合键。Minecraft Utils 自动读取游戏键位时同步以上方向键、潜行键及放置键。
- Mode：Simple / Sneak，默认 Sneak。Sneak 模式在放置后重新进入潜行；Simple 模式按节奏点击潜行及放置。
- Sneak Internal Gap 默认 100 ms，Place Internal Gap 默认 10 ms，Sneak Reshift Gap 默认 50 ms（仅 Sneak 模式）。旧 Shift Internal Gap / Right Internal Gap 配置会保留数值迁移到对应新名称。
- Place Sound 默认开启。旧 S / S & A / S & D 触发条件转换为对应方向的多选条件。

- HUD 默认开启，仅在触发运行时显示，显示和隐藏均有 200 ms 淡入淡出；停止后保留本次计数完成淡出，下一次开始归零。

- HUD Style：Text 显示模块文本；Count 显示本次放置次数；Standard (PRO) 显示方块贴图及右侧次数，图文共用圆角矩形背景和阴影。Free 默认 Text，Pro 默认 Standard (PRO)。
- 计数表示模块已发出的放置操作次数，不能验证服务器是否成功放下方块。
- HUD Text Color 默认 White；HUD Scale 默认 1.0；HUD X Rate / HUD Y Rate 默认 0.5 / 0.65，定位 HUD 中心。
- HUD Opacity (0~1) 默认 0.6，控制文字、贴图、背景和阴影整体透明度。
- HUD Background 默认关闭；选择 Standard 时自动开启一次，之后可手动关闭。
- HUD Background Opacity (0~1) 默认 0.5。
- HUD Background Shadow 默认开启；HUD Background Shadow Opacity (0~1) 默认 0.5，Thickness 默认 10.0，Color 默认 Black。背景关闭时不绘制阴影。
- 背景、阴影等附属选项随对应开关隐藏，配置按功能分组。

## 历史更新
无

## 备注
无

## 相关命令
无

## 相关模块
- [AutoClicker](AutoClicker.md)
- [MinecraftUtils](MinecraftUtils.md)

## 相关资料
- [观看视频：\[ft.Jackal\] 完全外置的自动搭路？？](https://www.bilibili.com/video/BV1sykDYPEeS/)
