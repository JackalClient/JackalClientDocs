# Mouse Mover
小键盘鼠标
分类：Control
描述：控制使用数字小键盘移动鼠标，可设置速度、加速时间、快捷键及 Num Lock 行为，并同步系统设置。

## 需求
- 安全级别：常规模块
- 权限需求：当前登录用户可管理对应系统设置
- 驱动依赖：无需客户端驱动
- 联网需求：无需联网
- 开发状态：常规
- 版本属性：普通可用

## 介绍
- 控制使用数字小键盘移动鼠标，可设置速度、加速时间、快捷键及 Num Lock 行为，并同步系统设置。

- 在 ClickGUI 的 Control 列中找到 `Mouse Mover`。开启后使用数字小键盘移动鼠标及执行鼠标操作。

- 开启 Config 的 `Check Module Toggle` 后，按其检查间隔静默同步系统状态。打开或关闭 ClickGUI 时也会同步；数值滑块在松开鼠标后一次性应用，直接输入数值则在确认后应用，其他配置项即时应用。

## 配置项
- Shortcut Enabled
  - 允许左 Alt + 左 Shift + Num Lock 切换小键盘鼠标。
- Shortcut Sound
  - 通过系统辅助功能快捷键切换时播放提示音。
- Max Speed
  - 鼠标指针最高移动速度，范围为 10–360。
- Acceleration Time (ms)
  - 达到最高速度所需的时间，范围为 1000–5000 毫秒。
- Modifier Speed
  - 允许 Ctrl 加速、Shift 精细移动。
- Use Num Lock
  - 开启时在 Num Lock 开启时控制鼠标，关闭时在 Num Lock 关闭时控制鼠标。

## 历史更新
- v1.2.3：新增 Mouse Mover，支持系统设置控制与定期静默同步。

## 备注
无

## 相关命令
无

## 相关模块
无

## 相关资料
无
