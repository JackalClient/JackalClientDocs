# Chatter
弹幕
分类：Render
描述：添加一条客户端弹幕后立即关闭。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 联网需求：否
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
- Chatter（弹幕）用于从 GUI 快速调用 `/chatter`，向客户端添加一条本地弹幕。
- 模块启用后会添加配置中的单条弹幕，然后自动关闭。
- AutoDanmaku 播放的大会员彩色弹幕使用从左到右的淡粉色、白色、浅蓝色渐变，并随图层雾气、模糊与淡出效果变化。
- 会员渐变和高赞弹幕的黄色点赞图标分别由 AutoDanmaku 的 VIP Gradient、Like Icon 控制，均默认开启；点赞数达到 Like Icon Threshold（默认 10）时显示图标，图标与正文一起参与布局及分层效果。

## 配置项
- Content（内容）
  - 类型：文本；默认："Hello, Jackal!"
  - 说明：要添加的弹幕正文。
- Color（颜色）
  - 类型：枚举；默认："Colorful"
  - 说明：本地弹幕颜色。该配置也会影响 `/chatter`、`/tchatter`、`/bchatter`、`/rchatter`、`/hchatter`、`/vchatter` 命令生成的弹幕颜色。其他模块的弹幕颜色请在对应模块中设置。
  - 可选：Flow（流动）；Colorful（彩色）；见 [NAMED_COLOR_BASE_LIST](./NAMED_COLOR_BASE_LIST.md)
- Line Gap（行距）
  - 类型：整数；默认：10
  - 说明：弹幕行间距。行位置按所选显示区域均匀分布，最后一行底部对齐显示区域底边。
- Dedicated Font（独立字体）
  - 类型：布尔；默认：开启
  - 说明：使用弹幕专用字体与独立字符池，适合密集弹幕。字体文件由 Dedicated Font Mode 选择，默认跟随客户端主字体；密集弹幕新字符准备期间使用专用备用字体显示；关闭后沿用客户端字体。
- Dedicated Font Mode（独立字体模式）
  - 类型：枚举；默认：Client；开启 Dedicated Font 后显示。
  - 说明：Client 与客户端主字体使用同一个字体文件，字符池保持独立；Select 使用 Dedicated Select Font 按字体名称选择；Custom 使用 Dedicated Custom Font 指定路径。旧 Legacy 配置自动迁移并保留原字体。
  - 可选：Client；Select；Custom。
- Dedicated Select Font（独立字体选择）
  - 类型：枚举；默认：Google Sans；仅在 Select 模式下显示。
  - 说明：逐个解析字体文件中的名称，先列出本地 assets 与资源市场已下载的字体，再列出系统字体；同名字体优先使用本地文件。客户端初始化时读取一次，之后使用 `/font updatelist` 手动更新，打开下拉列表时不重新扫描。列表支持 TTF、OTF、TTC、OTC 文件；字体缺失时使用客户端主字体文件，字符池保持独立。
- Dedicated Custom Font（独立字体自定义路径）
  - 类型：文本；默认：空字符串；仅在 Custom 模式下显示。
  - 说明：填写字体文件路径，也可通过文件选择器指定；留空或文件不存在时使用客户端主字体文件，字符池保持独立。
- Row Display Percentage（显示区域百分比）
  - 类型：整数；默认：100
  - 说明：弹幕显示区域占客户端窗口高度的百分比，范围 1～100，区域从窗口顶部开始。100 表示完整窗口高度，窗口覆盖任务栏时包含该区域。
- Overlap Mode（重叠模式）
  - 类型：枚举；默认：Layers
  - 说明：Avoid 在全部行都需要重叠时取消该条弹幕；Layers 优先选择空闲位置，重叠时将被遮挡的旧弹幕放入较低图层；Default 使用原有行分配与重叠显示方式。
  - 可选：Avoid；Layers；Default
- Layer Z Transition Speed（图层 Z 轴过渡速率）
  - 类型：小数；默认：2.0
  - 说明：仅在 Layers 模式下显示，控制弹幕向目标图层连续移动的速率，单位为 Z 轴单位/秒，范围 0.01～100。数值越小过渡越慢，越大越快；雾色、模糊和视差随实际深度平滑变化。
- Layer Fog Intensity (0~1)（图层雾气强度）
  - 类型：小数；默认：0.5
  - 说明：Layers 模式下，较低图层更接近雾气颜色；0 关闭雾色效果，1 为最大强度。
- Layer Fog Color（图层雾气颜色）
  - 类型：颜色；默认：Black
  - 说明：Layers 模式下的雾气颜色，可选预设或自定义颜色。
- Layer Fog Blur (PRO)（图层雾气模糊，专业版）
  - 类型：布尔；默认：关闭
  - 说明：Layers 模式下为较低图层增加模糊，图层越低越模糊。
- Layer Fog Blur Intensity (0~1)（图层雾气模糊强度）
  - 类型：小数；默认：0.5
  - 说明：开启专业版图层雾气模糊后显示，范围 0～1。
- Layer Fog Blur Taps（图层雾气模糊采样数）
  - 类型：整数；默认：12
  - 说明：开启专业版图层雾气模糊后显示，范围 1～20。较高值使模糊更细腻，也增加绘制开销；密集弹幕可适当降低。
- Layer Parallax（图层视差）
  - 类型：布尔；默认：关闭
  - 说明：Layers 模式下，以鼠标位置为中心，较低图层沿远离鼠标的方向辐射偏移。鼠标静止时也保持偏移，深度越低、距离鼠标越远，偏移越明显。
- Layer Parallax Intensity (0~1)（图层视差强度）
  - 类型：小数；默认：0.5
  - 说明：开启图层视差后显示，范围 0～1。
- Show Duration（显示时长）
  - 类型：整数；默认：10000
  - 说明：弹幕从出现到结束的持续时间，单位为毫秒。
- Font Size（字号）
  - 类型：整数；默认：60
  - 说明：本地弹幕字号，也用于计算滚动弹幕可用行数。
- Opacity (0~1)（不透明度）
  - 类型：小数；默认：0.8
  - 说明：弹幕基础不透明度。
- Give Way to Mouse（鼠标避让）
  - 类型：布尔；默认：开启
  - 说明：鼠标经过弹幕时，将弹幕不透明度平滑降低为基础不透明度的 20%，离开后恢复。
- Movement（运动方式）
  - 类型：枚举；默认：Linear
  - 说明：滚动弹幕的水平运动曲线。
  - 可选：Linear；EaseInOutSine
- Row Decision（行决定方式）
  - 类型：枚举；默认：Auto
  - 说明：滚动弹幕选择行的策略。
  - 可选：Auto；Random
- Outline（轮廓）
  - 类型：枚举；默认：Shadow
  - 说明：弹幕文本轮廓效果。
  - 可选：Off；Shadow；Stroke

## 历史更新
- 修复 Select 模式的字体下拉列表只显示原有字体、执行 `/font updatelist` 后仍未更新的问题；可用 `/font parse <path...>` 查看字体内部名称及详细信息。
- 改善打开配置页和独立字体下拉列表时的卡顿。
- 修复 Notification 选择 Silent 后客户端弹幕消失的问题，并改善视频同步弹幕的显示稳定性。
- 图层视差改为以鼠标位置为中心的辐射偏移，鼠标静止时也有纵深效果。
- 新增独立字体与字符池、显示区域百分比、重叠模式、连续 Z 轴过渡与过渡速率、分层雾气及鼠标视差，专业版支持图层雾气模糊；修复弹幕底部留白，以及缺少专用字体文件或密集弹幕新字符准备期间大量文字变成问号的问题。
- 148. Chatter 接管原 HUD 中的弹幕显示选项，并新增 Give Way to Mouse 鼠标避让。
- 147. Chatter 新增 Color 配置，并统一影响本地弹幕命令颜色。
- 146. 新增 Chatter 模块，可通过图形界面快速添加单条本地弹幕。

## 备注
- 该模块对应本地客户端弹幕，不等同于直播间 `真弹幕(Real Chatter)` 发送。

## 相关命令
- /chatter <content...>
- /tchatter <content...>
- /bchatter <content...>
- /rchatter <content...>
- /hchatter <content...>
- /vchatter <content...>
- 发送一条弹幕。/tchatter 发送置顶弹幕。 /bchatter 发送置底弹幕。 /rchatter 发送反向弹幕。/hchatter 发送普通或反向弹幕。/vchatter 发送置顶或置底弹幕。

## 相关模块
- [Title (标题显示)](./Title.md)
- [AutoDanmaku (自动弹幕)](./AutoDanmaku.md)

## 相关资料
无
