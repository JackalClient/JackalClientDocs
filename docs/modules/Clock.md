# Clock
时钟
分类：Render
描述：显示模拟时钟，支持刻度、数字、独立配色及 Android 风格预设。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 联网需求：否
- 开发状态：稳定/常规
- 版本属性：普通可用；悬浮指针阴影、数字和指针发光、动态不透明度及 Test 数字为专业版功能

## 介绍
- Clock 显示本地时间，支持通过 HudEditor 拖动定位。选择 Preset 的 Android 可应用花瓣底盘、圆头时分针、环绕秒点及左下角倾斜日期；应用后可继续独立调整各项外观。TimeDisplay 的 Clock Enabled 可以联动切换本模块。

## 配置项
- Preset（预设）
  - 类型：单选；默认：Custom。
  - 可选：Classic、Android、Custom。Classic 恢复默认外观，Android 应用参考样式；手动修改外观后显示 Custom。位置、整体缩放及隐藏行为保持当前设置。
- X Rate / Y Rate（横纵坐标比例）
  - 类型：数值；默认：0.8 / 0.1。
  - 说明：控制时钟中心位置，也可在 HudEditor 中拖动。
- Scale（缩放）
  - 类型：数值；默认：1.0。
  - 说明：调整整个时钟大小。
- Opacity (0~1)（指针不透明度）
  - 类型：数值；默认：0.9。
  - 说明：时分针、秒针或秒点的不透明度，底盘、数字、描边及文字分别调整。
- Hide In Fullscreen Window（全屏窗口时隐藏）
  - 类型：布尔；默认：false。
  - 说明：前台窗口全屏或最大化时自动隐藏 HUD，退出该状态后恢复；HudEditor 编辑时保留显示。
- Hide When Menu On（菜单打开时隐藏）
  - 类型：布尔；默认：false。
  - 说明：打开菜单时隐藏时钟，HudEditor 编辑时保留显示。
- Give Way to Mouse（鼠标避让）
  - 类型：布尔；默认：true。
  - 说明：鼠标移入时淡出，离开后恢复；HudEditor 编辑时保持显示。
- Face Style（底盘风格）
  - 类型：单选；默认：Off。
  - 可选：Off、Circle、Scalloped。Scalloped 为花瓣状底盘，可与刻度和数字组合。
- Face Color / Face Opacity (0~1)（底盘颜色／不透明度）
  - 类型：颜色／数值；默认：深灰紫色 / 0.9。
  - 说明：有底盘时显示，颜色支持预设、自定义 RGB 和 Sin 双色。
- Dial Style（刻度风格）
  - 类型：单选；默认：Detailed。
  - 可选：Off、Normal、Detailed、Dual。Normal 显示小时刻度，Detailed 增加分钟刻度，Dual 显示外圈分钟和内圈 24 小时刻度。
- Dial Color / Dial Opacity (0~1)（刻度颜色／不透明度）
  - 类型：颜色／数值；默认：Magenta / 0.9。
  - 说明：启用刻度时显示。
- Outline Style（外轮廓风格）
  - 类型：单选；默认：Circle。
  - 可选：Off、Circle。
- Outline Color / Outline Opacity (0~1)（外轮廓颜色／不透明度）
  - 类型：颜色／数值；默认：Purple / 0.4。
  - 说明：启用外轮廓时显示。
- Hand Style（指针风格）
  - 类型：单选；默认：Classic。
  - 可选：Classic、Rounded。Rounded 为圆头、短尾时分针，采用 Android 样式的长度与粗细比例。
- Thickness Rate（粗细倍率）
  - 类型：数值；默认：1.0。
  - 说明：调整指针、秒点及刻度粗细。
- Hour Color / Minute Color / Second Color（时针／分针／秒针颜色）
  - 类型：颜色；默认：Purple / Red / Blue。
  - 说明：支持颜色预设、自定义 RGB 和 Sin 双色，Second Color 同时用于秒点。
- Second Enabled（显示秒针）
  - 类型：布尔；默认：true。
  - 说明：控制秒针或秒点显示。
- Second Style（秒针风格）
  - 类型：单选；默认：Hand。
  - 可选：Hand、Dot。Dot 在表盘内缘运行。
- Second Movement（秒针运动）
  - 类型：单选；默认：Inertia。
  - 可选：Smooth、Discrete、Inertia，分别为平滑、逐秒跳动和惯性运动；秒点及跟随日期使用同一运动方式。
- Number Style（数字风格）
  - 类型：单选；默认：Normal。
  - 可选：Off、Normal、Roman、Test (PRO)。Test 根据当前时间渐变显示 12/24 小时数字。
- Number Color / Number Opacity (0~1) / Number Scale（数字颜色／不透明度／缩放）
  - 类型：颜色／数值；默认：Magenta / 0.9 / 1.3。
  - 说明：启用数字时显示。
- Number Rotation（数字旋转）
  - 类型：布尔；默认：false。
  - 说明：数字随其表盘位置旋转。
- Date Style（日期风格）
  - 类型：单选；默认：Off。
  - 可选：Off、Fixed、Follow Seconds。Fixed 在左下角倾斜显示；Follow Seconds 在秒点对侧随之绕行并旋转，隐藏秒针后日期仍可运动。
- Date Language（日期语言）
  - 类型：单选；默认：Auto。
  - 可选：Auto、Chinese、English。Auto 跟随客户端语言，日期显示为“周三 3”或“Wed 3”等星期与日的组合。
- Date Color / Date Opacity (0~1) / Date Scale（日期颜色／不透明度／缩放）
  - 类型：颜色／数值；默认：White / 0.9 / 1.0。
  - 说明：启用日期时显示，日期缩放范围为 0.1～5。
- Text Enabled / Text（显示文字／文字内容）
  - 类型：布尔／字符串；默认：false / AUTOMATIC。
  - 说明：在圆心下方显示自定义文字。
- Text Color / Text Opacity (0~1) / Text Scale（文字颜色／不透明度／缩放）
  - 类型：颜色／数值；默认：Pink / 0.5 / 0.6。
  - 说明：启用自定义文字时显示。
- Shadow (PRO)（指针阴影）
  - 类型：布尔；默认：Free 关闭，Pro 开启。
  - 说明：专业版为指针和秒点添加悬浮阴影。
- Number Glow (PRO) / Hand Glow (PRO)（数字／指针发光）
  - 类型：布尔；默认：false。
  - 说明：专业版提供发光效果，可通过对应 Glow Opacity (0~1) 调节强度，默认 0.5。
- Dynamic Dial Opacity Control (PRO) / Dynamic Number Opacity Control (PRO)（刻度／数字动态不透明度）
  - 类型：数值；默认：Free 为 0，Pro 为 0.7。
  - 说明：专业版可让靠近指针的刻度或数字更明亮。

## 历史更新
- v1.2.2：新增 Android 风格预设、独立底盘、圆头指针、秒点及中英文日期，支持日期绕行并整理配置分组。

## 备注
- Android 预设默认关闭刻度、数字、外轮廓、阴影及发光，采用平面配色。可在应用后重新开启需要的元素，再保存到 Profile。

## 相关命令
无

## 相关模块
- [TimeDisplay（时间显示）](./TimeDisplay.md)
- [HudEditor（HUD 编辑器）](./HudEditor.md)

## 相关资料
无
