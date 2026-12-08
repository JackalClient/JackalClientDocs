# Agent HUD
智能体 HUD
分类：Process
描述：显示 Codex 与 Claude Code 的运行会话、任务状态和子进程。

## 需求
- 安全级别：低风险模块
- 权限需求：无需管理员权限；受保护进程的信息可能无法读取
- 驱动依赖：否
- 联网需求：否
- 开发状态：稳定/常规
- 版本属性：专业版独有

## 介绍
- Agent HUD 显示正在运行的 Codex 与 Claude Code 会话，可查看工作区、PID、进程运行时间、任务状态、任务持续时间和子进程。
- 状态包括 New（新会话）、Working（工作中）、Thinking（思考中）、Ask for Approval（等待批准）、Completed（已完成）和 Interrupted（已中断），以不同颜色的指示点区分。
- 任务持续时间在完成或中断后停止计时；进程运行时间持续显示。
- 会话出现和消失时使用平滑淡入淡出；没有运行中的会话时短暂显示 Empty，随后隐藏。
- Session Display 可选择 Seperate 按会话分别显示，或选择 Merged 按 Agent 类型合并。Background Session Display 支持 Full、Body 和 Seperate 三种背景布局。

## 配置项
- Notify Start：识别到新的活动任务时通知任务开始，可选择 Off、Notify、Chatter、Title、Speak 或 WinToast，默认 Off。
- Notify Request：会话进入 Ask for Approval 时通知权限请求，选项同上，默认 Notify。
- Notify Complete：task_complete 到达并进入 Completed 时通知任务完成，选项同上，默认 Notify。
- 状态通知从首次识别会话或重新开启模块时的当前进度开始；权限请求仅在仍待处理时提醒，一次刷新内已经结束的任务仅提醒完成。多个会话同时运行时保持各自归属。
- Notify Agent Steps：提醒 Codex 与 Claude Code 的中间步骤，可选择 Off、Notify、Chatter、Speak 或 WinToast，默认 Off。开启后接收新步骤，首次发现的会话从当前进度开始提醒。
- Agent Steps Max Characters：每行最多保留的字符数，默认 60；中文和表情按字符计数，超出时截断并追加 `...`。
- Agent Steps Max Lines：每条步骤最多选取前几行，默认 5；每行分别发送，超出部分另发一条 `...`。空行占用行数，仅有正文的行发送提醒。这两项限制仅在步骤提醒开启时显示。
- Auto Hide：选择 Off 保持全部会话，Completed 隐藏已完成会话，Busy 隐藏 Working 会话，Not Asking 隐藏所有不是 Ask for Approval 状态的会话。
- Give Way to Mouse：默认开启；鼠标经过 HUD 时，HUD 整体平滑淡出到原不透明度的 30%。HUD Editor 开启时不生效。
- Exclude Subprocesses Enabled：控制是否启用子进程名称排除列表，默认关闭。
- Exclude Subprocesses (Sep With Semicolon)：填写需要隐藏的完整子进程名称，名称之间使用英文分号分隔；默认值为 pwsh.exe;codex-code-mode-host.exe。
- Workspace：显示会话 JSON 中工作目录的最后一级文件夹名称，前置灰色 `@` 符号。
- Session Display：选择会话分开显示或按 Agent 类型合并。
- Background Session Display：选择整块背景、标题与正文双背景，或标题及各会话独立背景。
- Session Gap：调整独立会话背景间距。
- Scale：调整 HUD 整体缩放。
- X Rate / Y Rate：调整 HUD 锚点。
- Text Opacity (0~1)：调整文字与图标不透明度。
- Elements：控制标题、图标、状态点、Agent 类型、工作区、PID、运行时间、任务及子进程等显示元素。
- Title Color / Agent Type Color / Task Color / Subprocess Color：调整主要文字颜色。
- Background：控制背景开关。
- Background Color / Background Opacity (0~1) / Background Roundness (0~1)：调整背景外观；圆角配置作为动态系数，矩形越大时实际圆角会按短边自动收敛。
- Background Shadow / Background Shadow Thickness / Background Shadow Opacity (0~1)：调整背景阴影。

## 历史更新
- v1.2.2：新增智能体步骤提醒，支持逐行通知、弹幕、朗读和系统通知，可限制单行字符数及消息行数；修复任务开始、权限请求和完成通知成组重复弹出，以及误报权限请求的问题。
- v1.1.5：新增 Agent HUD，支持 Codex 与 Claude Code 会话状态、子进程、合并显示和动态背景布局。
- v1.1.5：新增 Auto Hide 会话筛选，并改进进程运行时间计时与子进程信息显示。
- v1.1.5：新增鼠标让位淡出，状态识别改为 JSONL 事件状态机，任务计时改用会话事件时间戳。
- v1.1.5：新增子进程名称排除列表，以及会话 EaseOutCubic 入场和 EaseInExpo 出场动画。
- v1.1.5：修复完成状态在后续事件到达后无法恢复工作状态、升级权限无法显示 Ask for Approval 的问题；新增工作区名称，并优化背景圆角。
- v1.1.5：新增 New 状态、无会话延迟淡出、连续可逆的会话进出场动画，以及任务开始、权限请求和任务完成通知。

## 备注
- 会话状态依赖本地会话记录。记录尚未更新、被移动或读取受限时，部分会话可能暂时显示为 New。

## 相关命令
无

## 相关模块
- [Agent](./Agent.md)
- [CodexNotifier](./CodexNotifier.md)

## 相关资料
无
