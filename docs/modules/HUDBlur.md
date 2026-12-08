# HUDBlur
HUD模糊
分类：Render
描述：应用模糊效果到HUD。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 联网需求：否
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
- HUD Blur 为 HUD 和部分 GUI 提供背景模糊，专业版支持液态玻璃效果。
- 默认使用 Experimental（实验性），也可选择 Legacy。Experimental 面向 Windows 10 2004 及以上版本和 Windows 11；效果不可用时可尝试切换后端。
- Other HUD Blur 控制普通 HUD 与 GUI 的模糊；Glow 和 WindowHighlight 的背景模糊可单独使用。
- Glow 与 WindowHighlight 可自动启用 HUD Blur；两处效果都关闭后，恢复此前的模块状态。

## 配置项
- Backend：Experimental 使用系统局部背景模糊，专业版可选择原生 Liquid Glass；Legacy 提供原有模糊和玻璃效果。
- Experimental 的普通模糊强度由 Windows 管理；Liquid Glass 可调整折射、流动、高光、亮度和散射等参数。
- Legacy 根据所选样式显示模糊参数，并自动启停所需屏幕捕获。
- Custom HUD 的 Apply HUD Blur 可多选 Text Background 和 Image Areas，默认全选。
- Arraylist 开启 Background 后可使用模糊；Neverlose 主窗口需开启 Neverlose GUI Background (PRO)。两者均需先启用 HUD Blur。
- Notification 的 Blur Opacity 控制通知模糊层，Background Opacity 需低于 1 才能看到效果。
- Island 的 Blur Opacity (0~1) 默认 0.9，随整体透明度和鼠标避让变化。
- 截图工具或暂停模块更新时，实验模糊暂时隐藏；发生故障时可重新切换后端。

- 配置界面说明：两个后端均可选择 Style；玻璃参数随 Liquid Glass (PRO) 显示，普通模糊参数在 Legacy 的 Blur 或开启 Liquid Blur 时显示。

- Backend（后端）
  - 类型：枚举；默认："Legacy"
  - 可选：Legacy（旧版）；Experimental（实验性）。

- Style（风格）
  - 类型：枚举；默认："Blur"
  - 说明：这是选项型配置。默认值 Blur 一般更稳妥；建议按使用场景逐个试用，而不是一次性切换多项。
  - 可选：Blur（模糊）；Liquid Glass (PRO)（液体玻璃（专业版））
- Screen Capture Cooldown (ms)（屏幕捕获冷却（毫秒））
  - 类型：数值；默认：10 毫秒
  - 说明：控制捕获背景的刷新间隔；较小的值跟随更及时，较大的值更省资源。适用于 Legacy 与 Experimental 液态玻璃。
- Opacity (0~1)（不透明度 (0~1））
  - 类型：数值；默认：1.0f
  - 说明：用于控制透明度。默认值 1.0f 兼顾可见性和遮挡；如果你觉得挡视线可小幅下调，若看不清可小幅上调。
- Blur Strength（模糊强度）
  - 类型：数值；默认：20.0f
  - 说明：这是数值型配置。默认值 20.0f 通常在稳定性与效果之间做了平衡，建议小步调整并观察实际变化。
- Blur Taps（模糊采样数）
  - 类型：数值；默认：32
  - 说明：这是数值型配置。默认值 32 通常在稳定性与效果之间做了平衡，建议小步调整并观察实际变化。
- Dropdown GUI Background (PRO)（下拉式 GUI 背景（专业版））
  - 类型：布尔；默认：true
  - 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Neverlose GUI Background (PRO)（Neverlose GUI 背景（专业版））
  - 类型：布尔；默认：true（PRO）/ false（免费版）
  - 说明：HUD Blur 开启且 GUI Blur 未开启时，控制是否对 Neverlose GUI 主窗口矩形绘制 HUD Blur；跟随窗口圆角和菜单动画，使用前需开启 HUD Blur。
- Liquid Blur（液体模糊）
  - 类型：布尔；默认：false
  - 说明：用于指定模块实际作用对象。建议先对单个目标测试通过，再扩大到多目标，降低误操作风险。
- Liquid Corner Roundness Rate（液体角落圆角率）
  - 类型：数值；默认：0.6f
  - 说明：用于细调显示样式和间距。默认值 0.6f 通常是平衡视觉效果与紧凑度的设置，建议小步调整并实时观察。
- Liquid Thickness Rate（液体厚度占比）
  - 类型：数值；默认：0.2f
  - 说明：用于细调显示样式和间距。默认值 0.2f 通常是平衡视觉效果与紧凑度的设置，建议小步调整并实时观察。
- Liquid Edge Width Rate（液体边缘宽度占比）
  - 类型：数值；默认：0.45f
  - 说明：用于指定模块实际作用对象。建议先对单个目标测试通过，再扩大到多目标，降低误操作风险。
- Liquid Distortion (px)（液体扭曲（像素））
  - 类型：数值；默认：10.0f
  - 说明：用于指定模块实际作用对象。建议先对单个目标测试通过，再扩大到多目标，降低误操作风险。
- Liquid Highlight（液体高光）
  - 类型：通用；默认：8.f
  - 说明：用于指定模块实际作用对象。建议先对单个目标测试通过，再扩大到多目标，降低误操作风险。
- Liquid IOR（液体折射率）
  - 类型：数值；默认：1.5f
  - 说明：用于指定模块实际作用对象。建议先对单个目标测试通过，再扩大到多目标，降低误操作风险。
- Liquid Scatter Size (px)（液体散射大小（像素））
  - 类型：数值；默认：1.0f
  - 说明：用于指定模块实际作用对象。建议先对单个目标测试通过，再扩大到多目标，降低误操作风险。
- Liquid Scatter Directions（液体散射方向数）
  - 类型：数值；默认：5
  - 说明：用于指定模块实际作用对象。建议先对单个目标测试通过，再扩大到多目标，降低误操作风险。
- Liquid Scatter Quality（液体散射质量）
  - 类型：数值；默认：2.0f
  - 说明：用于指定模块实际作用对象。建议先对单个目标测试通过，再扩大到多目标，降低误操作风险。
- Liquid Flow Strength（液体流动强度）
  - 类型：数值；默认：0.2f
  - 说明：用于指定模块实际作用对象。建议先对单个目标测试通过，再扩大到多目标，降低误操作风险。
- Liquid Flow Scale（液体流动比例）
  - 类型：数值；默认：14.0f
  - 说明：用于指定模块实际作用对象。建议先对单个目标测试通过，再扩大到多目标，降低误操作风险。
- Liquid Speed（液体速率）
  - 类型：数值；默认：0.8f
  - 说明：用于指定模块实际作用对象。建议先对单个目标测试通过，再扩大到多目标，降低误操作风险。
- Liquid Brightness（液体亮度）
  - 类型：数值；默认：0.8f
  - 说明：用于指定模块实际作用对象。建议先对单个目标测试通过，再扩大到多目标，降低误操作风险。

## 历史更新
- 35. 为 HUD Blur 添加配置项：
- 58. 添加 HUD Blur 模块，为 HUD 背景添加模糊或者【PRO】液体玻璃效果。需要实时屏幕捕获，会降低性能，但是可以调低频率。

## 备注
- 推荐使用实验性模式，高性能。

## 相关命令
无

## 相关模块
- [GUIBlur](./GUIBlur.md)
- [AntiCapture](./AntiCapture.md)

## 相关资料
- [重新诠释 Windows 工具箱 | JackalClient v1.1.9](https://www.bilibili.com/video/BV1VmHx6XEVu/)
- [Windows 美丽的窗口局部毛玻璃（非DWM）](https://www.bilibili.com/video/BV1FSiMBUEQd)
