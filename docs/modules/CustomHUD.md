# CustomHUD
自定义显示
分类：Render
描述：自定义 HUD 元素。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 联网需求：否
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
CustomHUD（自定义显示）用于自定义 HUD 元素。
请使用/customhud 系列命令操作。
注意，每一个元素都可以用 HudEditor 拖动。
Image 元素支持 PNG、JPG、BMP、WebP 与 GIF；GIF 图片会在 HUD 中自动循环播放，并可通过 GIF Playback Speed 调整播放速率。Image 支持横向翻转、纵向翻转和旋转，Text 支持旋转。图片路径解析结果会短时缓存，持续渲染时不会逐帧查询磁盘；新落盘资源会在缓存刷新后自动识别。
CustomHUD 元素在 HudEditor 中支持复制。粘贴副本会创建独立元素，粘贴引用会共享源元素的内容属性但保留独立位置；修改引用的内容会同步修改源元素。

文本与富文本分段支持性能变量：`%cpu%` / `%cpu_client%` 为客户端 CPU，`%cpu_system%` 为系统 CPU；`%gpu%` / `%gpu_client%` 为客户端最忙 GPU 引擎，`%gpu_system%` 为全部显卡中最忙物理引擎的系统占用。占用值保留两位小数，可写为 `GPU: %gpu_client%%`；`%gpu_name%` 为当前桌面显卡名称。`%memory%` 为客户端工作集，系统物理内存使用 `%memory_used%` / `%memory_total%` / `%memory_free%`，系统提交量使用 `%commit_used%` / `%commit_total%`。首次采样或数据不可用时显示 `-`，统计口径与 Performance HUD 一致。

- `%cpu_kernel%`：系统 CPU 内核占用，保留两位小数、不带百分号。
- `%memory_client%` / `%memory_working_set%`：客户端工作集，与 `%memory%` 相同；`%memory_private%`：客户端私有提交；`%memory_cache%` / `%memory_kernel%`：系统缓存与内核内存。内存值附带大小单位。
- `%disk_read%` / `%disk_write%`：系统物理磁盘合计读写速率；`%disk_activity%`：物理磁盘平均活动率，两位小数、不带百分号。
- `%io_read%` / `%io_write%`：客户端 I/O 读写速率，包括文件、管道和设备。
- `%network_system%`：所选网卡的上下行总速率；`%network_download%` / `%network_upload%`：下载与上传速率；`%network_capacity%`：收发链路容量之和；`%network_client%`：客户端网络值，当前显示未知 `-`。网卡范围沿用 Performance HUD 的 Network Interfaces。
- 所有速率变量按文件大小单位设置格式化并带 `/s`，独立于 HUD 的 Mbps 显示设置；`%processes%` / `%threads%` 为系统进程与线程数，`%handles_client%` / `%handles_system%` 为客户端与系统句柄数，均为整数。

MSDF 字体的字形生成会校正轮廓填充与插值伪影，改善部分字体在笔画交接处出现异常缺口或额外色块的问题；正常字腔和尖角保持不变，无需新增配置。此修正也适用于使用同一 MSDF 字体引擎的其他界面文字。

Resource Market 新增 PresetHUD 标签页，从 Gitee 的 `presethud/` 目录读取 HUD 预设。所有存在对应 `presethud_thumb_*.png/.jpg` 的预设都会加载预览；仅当服务端明确提供缩略图大小且超过 10 MiB 时跳过，大小未知时仍正常加载。点击项目时才下载同名 JSON 到 `output/Cache/CustomHUDMarket/`。再次点击已下载项目会追加一个 Preset 容器，不会删除已有 HUD。组合内的子元素在 HUDEditor 中视为一个整体，可统一移动、缩放、旋转、调整透明度、复制、删除、设置快捷键、显示条件或鼠标避让；鼠标进入组合范围时所有元素使用相同淡出系数。旋转以组合中心为锚点，子元素相对位置与整体选框保持一致。

CustomHUD JSON 现支持多段异色/异字号文字、`SinColor` 自定义周期颜色、`Flow` 文本颜色、颜色或显隐闪烁、结构化文字背景与阴影、内置变量插值、元素独立快捷键、秒/毫秒/高精度计时器、Outline/Hollow/Neon/Glitch/Echo 等文字效果，以及文本元素中的相对图片。秒计时器的 `DurationSeconds` 支持 `0.5` 等小数；`ResetCondition` 支持 `Off`、`Show`、`Hide`、`Toggle`，默认在隐藏转为显示时重置，组合 HUD 内会同时考虑 Preset 容器与 Timer 自身的显示状态。缺少 `ElementId` 时会自动生成稳定 ID，避免重载配置或复用序号后继承旧计时状态。Flow 沿用 Shader 模块的 Flow Text 参数，富文本分段可独立使用。旧版 Text、Image 与内置 Logo 元素保持兼容。

Preset 可用 `market://文件名` 引用 ImageHUD 市场图片，也可用 `Type: Preset` 和 `market://预设名` 引用其他 PresetHUD；PresetHUD 名称的 `.json` 可省略，匹配不区分大小写，唯一的单字符误拼也会自动纠正。导入时客户端会递归下载并展开依赖，拒绝循环引用、过深嵌套和超过 256 个元素的组合；图片边界按实际像素尺寸计算，避免选择框明显大于内容。`DisplayCondition` 支持 `module_enabled` 与 `module_disabled`，分别在指定模块启用或禁用时显示；HUDEditor 开启时，普通自定义元素会忽略 Enabled 与显示条件，Custom HUD 配置中的内置预设则仅在对应配置项开启时显示。

文本或富文本分段可使用内置变量 `%minecraft_scene%`，例如 `场景：%minecraft_scene%`。显示 MinecraftUtils 当前或最近活动实例已识别的原始场景名称，例如 Skywars、Bedwars；没有实例或场景未识别时显示 Unknown。多个实例按最近活动实例选择，切到其他程序不会仅因游戏不在前台而清空场景。需要启用 MinecraftUtils 的日志解析来持续更新场景，变量本身不会自动开启模块；使用 `/variables` 可查看内置变量列表。

## 配置项
- Apply HUD Blur（应用 HUD 模糊）
 类型：多选枚举；默认全选 Text Background（文本背景）、Image Areas（图片区域），也可全部取消。
 说明：HUD Blur 已开启时，Text Background 对 Text / Timer 的已启用背景矩形施加模糊；Image Areas 对最终显示不透明度小于 1 且大于 0 的图片区域施加模糊，包括 Image 元素、GIF、文字中的相对图片及 Vape / LiquidBounce / SigmaJello / Rise / Jackal / Neverlose 等内置图片预设。组合预设内的子元素同样生效，模糊跟随位置、缩放、旋转、透明度及鼠标避让。不透明度为 1 的图片不应用模糊，不根据图片文件的透明像素单独判断；完全透明图片不绘制模糊。该设置使用 HUD Blur 当前的 Legacy / Experimental 后端，不会自动开启 HUD Blur 或额外联动其他模块。旧配置缺少该项时按全选处理。

- Global Scale（全局缩放）
 类型：数值；默认：1.0f
 说明：这是数值型配置。默认值 1.0f 通常在稳定性与效果之间做了平衡，建议小步调整并观察实际变化。
- GIF Playback Speed（GIF 播放速率）
 类型：数值；默认：1.0
 说明：控制 GIF 动画播放速率，数值越大播放越快。
- Default Font Size（默认字号）
 类型：数值；默认：30
 说明：用于控制文本可读性。默认字号 30 适合多数分辨率；高分屏可适当加大，低分辨率建议减少以免拥挤。
- Hide HUD When Menu On（打开菜单时隐藏HUD）
 类型：布尔；默认：true
 说明：这是行为开关项。建议先按默认值使用，确认行为符合预期后再逐项启停，避免多个开关同时改动造成排查困难。
- Shell Mover Speed（命令行移动者速度）
 类型：数值；默认：10
 说明：这是数值型配置。默认值 10 通常在稳定性与效果之间做了平衡，建议小步调整并观察实际变化。
- Elements（元素）
 类型：文本；默认："[]"
 说明：该配置用于调整模块行为细节。建议先按默认值运行，确认需求后再逐步调整。
## 历史更新
- v1.1.7：新增 PresetHUD 预设市场，并扩展多段文字、动态颜色、闪烁、背景、阴影、计时器、独立快捷键、文字效果和图文组合格式。
- v1.1.6：Image 元素新增 GIF 动画、播放速率、横纵翻转与旋转支持，Text 元素新增旋转支持；修复 GIF 无法显示或额外叠加首帧的问题。
- 6. 添加新模块：CustomHUD，自定义HUD元素。可以使用 /customhud 命令进行各方面操作。

## 备注
该模块可能受系统版本、权限级别、目标进程状态或安全软件策略影响；若功能未生效，优先检查管理员权限、驱动依赖、联网状态与系统兼容性。

## 相关命令
/customhud
切换自定义HUD显示状态。

/customhud add &lt;json...&gt;
/customhud add text [text...]
/customhud add image &lt;path...&gt;
添加自定义HUD元素。
JSON 格式支持的键值有：
!表示必填项，其中 Color 和 ColorPrefab 两者选一个
!string	Type: 类型，可以是 text
!int		X
!int		Y
!string	Text: 文本内容。
string	Format: 可自定义格式。默认为 %s
!string	Color: 具体某种颜色。
!string	ColorPrefab: 颜色预设，支持动态
int		Size: 字号。
bool	Shadow: 是否绘制阴影。 默认开启。
bool	Stroke: 是否描边。默认关闭。
float 	Opacity: 不透明度，默认为 1.0
float 	OpacityMin: 不透明度最小值
float 	OpacityMax：不透明度最大值
int		OpacityDuration: 不透明度正弦变化的周期时间 (毫秒)
bool	WaveColor: 是否波动颜色。 
int		UpdateCooldown: 文本更新周期时间 (毫秒)；默认 2000ms
string	TextCache: 文本目前的内容。
int		LastUpdate: 文本上一次更新的时间。
float	Rotation: 顺时针旋转角度。Text 与 Image 均支持。
bool	FlipX: 是否横向翻转。仅 Image 支持。
bool	FlipY: 是否纵向翻转。仅 Image 支持。
	

/customhud list
枚举所有自定义HUD元素。

/customhud move &lt;id&gt; &lt;x&gt; &lt;y&gt;
移动指定的自定义HUD元素。

/customhud mover
交互式移动界面。

/customhud refresh
刷新缓存。

/customhud all
输出所有元素的JSON。

/customhud set &lt;id&gt; &lt;json...&gt;
设置某项自定义HUD元素。

/customhud modify &lt;id&gt; &lt;key&gt; &lt;value...&gt;
设置某项自定义HUD元素的一对键值。

/customhud remove &lt;id&gt;
移除指定自定义HUD元素。

/customhud clear
清空自定义HUD元素。

## 相关模块
- [Arraylist (模块列表)](./Arraylist.md)
- [HudEditor (HUD编辑器)](./HudEditor.md)

## 相关资料
- 源码仓库中的 `docs/customhud-format.md` 提供完整字段、市场打包约定和组合示例。

## 全屏窗口隐藏

- `Hide In Fullscreen Window`（全屏窗口时隐藏）：布尔，默认 `true`。
- 开启后，前台窗口为无边框全屏或独占全屏时自动隐藏显示；退出全屏或切换到普通窗口后恢复。普通带标题栏的最大化窗口不会触发，支持多显示器。
- 此选项只隐藏画面，不关闭模块或停止后台功能；HUD Editor 开启时保留显示，便于编辑布局。
