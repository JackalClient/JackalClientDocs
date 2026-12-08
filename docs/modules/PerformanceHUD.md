# Performance HUD
性能 HUD
分类：Render
描述：在 HUD 中显示客户端与系统的性能信息。

## 需求
- 安全级别：常规模块
- 权限需求：常规显示无需管理员；部分系统指标可能受权限限制
- 驱动依赖：否
- 联网需求：更新图表配色主题时需要联网，可复用已有主题缓存
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
- Performance HUD 提供指标文本与历史折线图，二者可独立开关、定位、缩放，并分别在 HUD Editor 中拖动与缩放；桌面和游戏内显示使用相同设置。

## 配置项
- `Metrics Enabled`：默认开启，仅控制指标文本。原文字配置自动迁移到 `Metrics` 前缀，保留已有位置与样式，例如 `Metrics Scale`、`Metrics X Rate`、`Metrics Y Rate`、`Metrics Text Opacity (0~1)`、`Metrics Title`、`Metrics Title Color`、`Metrics Font Size`、`Metrics Line Gap`。
- `Metrics CPU / GPU / Memory / Network Display`：选择 Off、Client、System 或 Both；`Metrics Additional Metrics` 多选 CPU 内核、工作集、可用内存、提交量、系统缓存、内核内存、磁盘读写与活动率、客户端 I/O、网络上下行、进程、线程和句柄数。
- `Metrics Update Cooldown (ms)`：文本采样间隔，最短 200 毫秒。`Metrics Easing` 控制全部文本指标的数字缓动，`Metrics Value Precision` 控制小数位；背景与阴影分别设置不透明度。
- `Metrics Background Blur Opacity (0~1)`：默认 0.9，在指标背景和 HUD Blur 开启时显示并生效，实际模糊强度还会乘以背景不透明度与 HUD Blur 不透明度。
- `Graph Enabled`：默认关闭。`Graph Metrics Same As Text` 默认开启，跟随文本选定的指标与客户端/系统范围，文本关闭时仍可单独显示图表。关闭跟随后，`Graph Metrics` 可多选全部指标；同一指标的客户端与系统为同色独立实线。
- `Graph Update Cooldown (ms)`：独立采样间隔，默认 1000 毫秒。`Graph History Count` 默认 60，窗口长度为“采样数减一”乘以采样间隔，再除以 `Graph Horizontal Scale`；缺失数据在曲线上显示为断点。曲线先从左侧铺开，填满后开始滚动，未填充区域不画刻度；切换指标保留其他曲线的历史。
- `Graph Scale` 默认 1.0，`Graph X Rate` / `Graph Y Rate` 默认 0.02 / 0.4，采用与文本相同的左上角锚点；`Graph Width` / `Graph Height` 默认 500 / 240，最大宽高由 `Graph Max Width` / `Graph Max Height` 控制（默认 500 / 320）。`Graph Horizontal Scale` 控制横向缩放及滚动速度；`Graph Label Easing` 与速率控制 Key/Value 坐标缓动。
- `Graph Background` 默认关闭，`Graph Background Color` 默认 Black，`Graph Background Opacity (0~1)` 默认 0.2；开启 HUD Blur 时可设置 `Graph Background Blur Opacity (0~1)`，实际模糊强度同时受背景不透明度影响。
- `Graph Background Shadow` 默认开启，阴影不透明度与厚度分别由 `Graph Background Shadow Opacity (0~1)`、`Graph Background Shadow Thickness` 控制，默认 0.4 / 20；`Graph Background Roundness (0~1)` 默认 0.2，控制背景、模糊和阴影的圆角。
- `Graph Line Color Mode`：Single 使用基础颜色；Theme 使用配色主题（默认）；Mixed 混合两者。`Graph Line Base Color` 默认 Blue，动态颜色按指标错开初相；`Graph Line Theme Blend (0~1)` 默认 0.5，0 为基础颜色、1 为主题颜色。
- `Graph Line Theme`：默认 Rainbow，主题候选在启动时从云端更新；主题暂不可用时采用基础颜色。`Graph Line Width` 默认 2.0，`Graph Line Opacity (0~1)` 默认 1.0。`Graph Line Opacity Mode` 支持 Static、Horizontal、Vertical；渐变最低值由 `Graph Line Opacity Min (0~1)` 控制。Vertical 按每条曲线在可见窗口内的最小值到最大值独立渐变，客户端与系统各自计算，恒定曲线保持完整线条不透明度。
- `Graph Key Display`：Off 或 Left（默认），在曲线最左端上方显示指标名与 Client / System，滚动时名称横坐标固定；`Graph Key Opacity (0~1)` 默认 0.8。`Graph Label Easing Rate (0~1)` 默认 0.2，0 保持已有位置，1 立即到达目标。
- `Graph Value Display`：Off、Latest（默认，在尾部显示最新值）或 Extremes（标出可见范围内的最小、最大值，相同极值只取首次出现的位置）；`Graph Value Opacity (0~1)` 默认 0.8。`Graph Font Size` 默认 14，`Graph Value Precision` 默认 2。`Graph Text Shadow` 默认关闭；图表标题默认关闭，可设置对齐、颜色与不透明度。`Metrics Text Shadow` 控制指标文本阴影，默认关闭。
- `Graph Tick Display`：Off、Basic（默认，仅刻度线）或 Detailed（刻度线与数字）；`Graph Tick Color` 默认 Gray，`Graph Tick Opacity (0~1)` 默认 0.5，`Graph Tick Count` 默认 5。Horizontal 不透明度模式同时应用到刻度线。
- 百分比曲线固定为 0–100%；字节、速率和计数按各指标的可见最大值平滑缩放，同一指标的客户端与系统共享缩放。Detailed 纵轴为归一化百分比，横轴为距今秒数；曲线数值标签保留原始单位。
- `Client Memory Metric`：Working Set（默认）或 Private Commit，分别使用物理内存与系统提交上限计算文本百分比；工作集包括共享的驻留页。系统内存为物理内存使用量。
- `Network Interfaces`：Physical（默认）选择硬件网卡，All 包含 VPN 等虚拟接口，同一流量可能重复计数。`Network Unit`：Mbps（默认）或 Bytes/s。系统网络为所选接口上传与下载之和，客户端网络暂不可用并显示 `-`。
- CPU 按全部逻辑处理器归一化；GPU 为最忙引擎占用，选中 GPU 文本或曲线时按需采样，首次约需一秒建立采样，异常时自动重试。未知数据统一显示 `-`。磁盘吞吐为所有物理磁盘合计，活动率为平均值；客户端 I/O 包括文件、管道和设备。
- `Hide When Menu On` 默认 true，菜单开启时隐藏文本与图表，隐藏期间暂停桌面图表绘制，HUD Editor 开启时保留显示；`Give Way to Mouse` 对两部分分别生效。

- `Hide In Fullscreen Window`（全屏窗口时隐藏）：布尔，默认 `false`。
- 开启后，前台窗口为无边框全屏或独占全屏时自动隐藏显示；退出全屏或切换到普通窗口后恢复。普通带标题栏的最大化窗口保持显示，支持多显示器。
- HUD Editor 开启时保留显示，便于编辑布局。

## 历史更新
无

## 备注
无

## 相关命令
无

## 相关模块
无

## 相关资料
无
