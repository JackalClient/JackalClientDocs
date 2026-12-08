# Alarm
闹钟
分类：Misc
描述：创建由 Windows 计划任务或客户端触发器驱动的闹钟。

## 需求
- 安全级别：常规模块
- 恶意标记：否
- 权限需求：无
- 驱动依赖：否
- 联网需求：否
- 开发状态：稳定
- 版本属性：普通可用

## 介绍
- Alarm 用于管理闹钟列表，支持计划任务和客户端两种模式。
- 计划任务模式在客户端退出后仍可触发；客户端模式配合 Triggers 使用。
- 默认铃声会自动下载。需要在退出客户端后响铃时，请先确认铃声已下载；修改旧闹钟的铃声后重新保存。

## 配置项
- Open Alarm App（打开闹钟应用）
  - 类型：按钮；说明：打开 Alarm App 的闹钟页。
- Sync Scheduled Tasks（同步计划任务）
  - 类型：按钮；说明：手动同步系统计划任务到闹钟列表。

- Show External Scheduled Tasks（显示外部计划任务）：控制 Alarm App 是否显示同步导入的外部计划任务，和 App 顶部 Imported 开关联动。
- External Scheduled Task Color（外部计划任务颜色）：设置外部计划任务闹钟项的边框颜色。
- Client Alarm Color（客户端闹钟颜色）：设置客户端创建闹钟项的边框颜色。
- Category Default Value（类别默认值）：设置新建闹钟默认使用计划任务或客户端闹钟。
- Repeat Default Value（重复默认值）：设置新建闹钟的默认重复周期。
- Ring Enabled Default Value（默认启用响铃）与 Ring Sound Default Value（默认响铃声音）：设置新建闹钟的响铃默认状态和音源。
- Custom Ring Default Path（默认自定义铃声路径）：自定义铃声默认路径，默认 assets\FunkyStars.mp3。
- Folder Mode Default Value、Action Default Value、Run Command Default Value、Cmd Command Default Value、Powershell Command Default Value、Jackal Command Default Value、Auto Delete Default Value：分别控制新建闹钟的文件夹播放模式、默认动作、各动作默认命令和触发后自动删除。

- App 内支持鼠标滚轮、方向键和 Home/End 滚动；同步及启停计划任务时显示加载动画。外部计划任务须包含动作才会导入。

- 当 Triggers 模块被手动关闭时，客户端闹钟的开关会显示为暗红色；鼠标悬停可查看提示，重新开启 Triggers 后客户端闹钟才会生效。

- Run、Cmd、Powershell、Jackal Command 分别设置动作命令。Run/Cmd/Powershell 默认留空；Jackal Command 默认使用 `mj title 你闹钟响了。;;chatter alarm triggered!`。
- 编辑闹钟时可滚动配置区，按 Esc 或点击弹窗外取消编辑。
- 闹钟列表按时间和标题排序；标题显示当前开启的闹钟数量。
- Once 客户端闹钟开启 Auto Delete 后，在触发后自动删除。小睡闹钟继承原闹钟的铃声、动作和小睡时长。

## 历史更新
- 1. 新增 Alarm 模块：支持计划任务闹钟和客户端闹钟两种模式，提供闹钟列表、编辑页、任务同步与响铃动作管理。

## 备注
- 计划任务模式适合需要在客户端退出后继续触发的场景；客户端模式适合和 Triggers 联动管理。

## 相关命令
- [/alarm fire](../commands/system-commands.md)
- [/alarm sync](../commands/system-commands.md)
- [/alarm list](../commands/system-commands.md)

## 相关模块
- Triggers（触发器）
- [AutoStart](./AutoStart.md)

## 相关资料
无
