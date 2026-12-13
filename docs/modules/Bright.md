# Bright
亮度修改
分类：未分类
描述：调节内置屏幕及支持 DDC/CI 的外接显示器亮度，提供快捷键、滚轮和独立 HUD。

## 需求
- 安全级别：常规模块
- 权限需求：通常无需管理员权限
- 驱动依赖：显示器与显卡驱动支持 DDC/CI 或 WMI
- 联网需求：否
- 开发状态：WIP / 维护中
- 版本属性：普通可用；Modern HUD 为专业版功能

## 介绍
- Bright（亮度修改）支持主显示器、鼠标所在显示器、前台窗口所在显示器及全部显示器。
- 默认按住左 Ctrl + 左 Alt 滚轮调节；开启 Hotkey Enabled 后，可使用左 Ctrl + 左 Alt + 句号 / 逗号提高 / 降低亮度。
- 与 Volume 一样，可分别选择通知方式、HUD 显示方式与样式，以及快捷键和滚轮各自的步长。建议先在单个显示器上确认支持情况，再尝试全部显示器。

## 配置项
- Target Monitor（目标显示器）
  - 类型：枚举；默认：Primary Monitor
  - 说明：鼠标和前台窗口目标按每次触发时的位置确定；全部显示器的相对调节按各屏当前亮度分别计算，HUD 显示可读取设备的平均亮度。
  - 可选：Primary Monitor（主显示器）、Mouse Monitor（鼠标所在显示器）、Foreground Monitor（前台窗口所在显示器）、All Monitors（全部显示器）
- Brightness Backend（亮度控制后端）
  - 类型：枚举；默认：Auto
  - 说明：Auto 优先使用 DDC/CI，读取不可用时尝试匹配的 WMI 内屏；DDC/CI 适合支持该功能的外接屏；WMI 适合受驱动支持的内置屏幕。
  - 可选：Auto、DDC/CI、WMI
- Restore On Disable（关闭时恢复）
  - 类型：布尔；默认：关闭
  - 说明：保存成功调节前的各屏原值，关闭模块时恢复。
- Hotkey Enabled（启用快捷键）
  - 类型：布尔；默认：关闭
  - 说明：开启后才显示并启用两个快捷键和快捷键步长。
- Hotkey Brightness+ / Hotkey Brightness-（提高 / 降低亮度快捷键）
  - 类型：快捷键；默认：左 Ctrl + 左 Alt + 句号 / 逗号
  - 说明：按当前目标和快捷键步长调节；编辑配置及刚结束编辑时暂缓响应，便于录入快捷键。
- Hotkey Step (%%)（快捷键步长）
  - 类型：数值；默认：5
  - 说明：每次调节 1～100 个百分点。
- Wheel Brightness Adjust（滚轮亮度调节）
  - 类型：枚举；默认：LCtrl + LAlt
  - 说明：按选定组合响应滚轮；与已开启的 Volume 冲突时自动设为 Off 并警告。
  - 可选：Off、LCtrl + LAlt、LCtrl + LWin、LWin + LAlt、Mouse On Taskbar、LAlt + Mouse On Taskbar、LCtrl + Mouse On Taskbar
- Wheel Brightness Step (%%)（滚轮亮度步长）
  - 类型：数值；默认：5
  - 说明：滚轮调节非 Off 时显示，每次调节 1～100 个百分点。
- Wheel Detect Only If Cursor Visible（仅在光标可见时检测滚轮）
  - 类型：布尔；默认：开启
  - 说明：仅在三种任务栏组合中显示并生效。
- Notify Type（通知方式）
  - 类型：枚举；默认：Off
  - 说明：控制成功调节后的提示，可选择控制台输出或通知；操作失败会单独限频提示。
  - 可选：Off、Console Output、Notify
- Limit Brightness（限制亮度范围）
  - 类型：布尔；默认：关闭
  - 说明：快捷操作及周期检查遵循上下限，恢复时使用保存的原值。
- Brightness Min / Brightness Max（最小 / 最大亮度）
  - 类型：数值；默认：5 / 100
  - 说明：范围 0～100%，填写反向时按较小值作为下限、较大值作为上限。
- Brightness HUD（亮度 HUD）
  - 类型：枚举；默认：Temp
  - 说明：Off 关闭；Temp 在调节后临时显示；Always 在模块开启且亮度可读取时持续显示。连续调节保留入场进度并延后出场。
  - 可选：Off、Temp、Always
- Brightness HUD Style（亮度 HUD 样式）
  - 类型：枚举；默认：Text
  - 说明：与显示方式分开选择；iOS 使用竖向亮度胶囊。
  - 可选：Bottom、Text、Modern (PRO)、iOS、iOS Old、Bottom Big、Giant、Giant 2、Rainbow Giant
- Hide HUD When Menu On（打开菜单时隐藏 HUD）
  - 类型：布尔；默认：关闭
  - 说明：控制菜单开启期间的亮度 HUD 可见性。
- Temp HUD Duration (ms)（临时 HUD 持续时间）
  - 类型：数值；默认：3000
  - 说明：临时 HUD 的显示时长，按 100～60000 毫秒处理。
- Temp HUD Animation Duration (ms)（临时 HUD 动画时间）
  - 类型：数值；默认：300
  - 说明：普通样式的淡入淡出时间；iOS 使用胶囊展开与收起动画。
- HUD Giant 2 Bar Color（巨型 2 矩形颜色）
  - 类型：颜色；默认：Gold
  - 说明：支持预设、自定义、透明度及动态颜色。
- iOS Brightness X Rate（iOS 横向位置比例）
  - 类型：数值；默认：0.8
  - 说明：范围 0～1，从左侧到右侧调整胶囊位置。
- iOS HUD Scale（iOS HUD 缩放）
  - 类型：数值；默认：1
  - 说明：按 0.25～3 倍处理。
- Refresh Interval (ms)（刷新间隔）
  - 类型：数值；默认：2000
  - 说明：亮度采样间隔，按 500～60000 毫秒处理；可检测外部亮度变化。
- Adjustment Debounce (ms)（连续调节合并间隔）
  - 类型：数值；默认：120
  - 说明：按 0～500 毫秒合并硬件调节，HUD 即时预览，完成后以实际读数校正。

## 历史更新
- v1.2.3：加入多屏、WMI、滚轮组合、亮度范围及独立 HUD；简化配置，快捷键默认关闭，滚轮冲突自动关闭；HUD 即时预览，连续调节延后出场。
- 修复亮度过渡时 HUD 数值回跳，以及滚轮策略保存后重启被误设为 Off 的问题。

## 备注
- 外接显示器通常需要在屏幕菜单开启 DDC/CI。部分转接器、扩展坞、远程桌面或显卡驱动可能限制读取与调节，建议先选择单屏并尝试不同后端。
- 模块支持在调节期间继续操作客户端。硬件响应时间由显示器和驱动决定；设置后会尝试确认实际亮度，部分设备可能出现延迟或只支持离散档位。
- 恢复按保存的设备身份执行；设备断开或拒绝恢复时会提示失败。退出异常、断电或强制结束进程时，恢复结果取决于设备和进程状态。
- 旧档案保留快捷键及关闭恢复设置，原 Lazy 转为开启关闭恢复；已移除的滚轮选项转为 Off，旧 HUD 自动转换为独立显示与样式。

## 相关命令
无

## 相关模块
- Volume：音量调节，可配合设置独立的滚轮修饰键。
- Gamma：适合需要调整画面伽马而非硬件背光的场景。

## 相关资料
无
