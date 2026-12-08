# Lock Sound
锁定键提示音
分类：Control
描述：控制 Caps Lock、Num Lock、Scroll Lock 的系统提示音，可配置快捷键并同步系统设置。

## 需求
- 安全级别：常规模块
- 权限需求：当前登录用户可管理对应系统设置
- 驱动依赖：无需客户端驱动
- 联网需求：无需联网
- 开发状态：常规
- 版本属性：普通可用

## 介绍
- 控制 Caps Lock、Num Lock、Scroll Lock 的系统提示音，可配置快捷键并同步系统设置。

- 在 ClickGUI 的 Control 列中找到 `Lock Sound`。模块开关控制三个锁定键的系统提示音。

- 开启 Config 的 `Check Module Toggle` 后，按其检查间隔静默同步系统状态。打开或关闭 ClickGUI 时也会同步；配置项修改后即时应用对应系统设置。

## 配置项
- Shortcut Enabled
  - 允许长按 Num Lock 五秒切换锁定键提示音。
- Shortcut Sound
  - 通过系统辅助功能快捷键切换时播放提示音。

## 历史更新
- v1.2.3：新增 Lock Sound，支持系统设置控制与定期静默同步。

## 备注
无

## 相关命令
无

## 相关模块
无

## 相关资料
无
