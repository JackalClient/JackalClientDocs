# Scoreboard
记分板
分类：Render
描述：在屏幕上显示自定义文本记分板。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 联网需求：本地显示不需要联网；变量数据源另计
- 开发状态：稳定/常规
- 版本属性：普通可用；带 PRO 标记的阴影与变量功能需要 PRO

## 介绍
- Scoreboard（记分板）在屏幕上显示自定义文本记分板。

## 配置项
- 开启变量替换后，可使用 `%cpu_client%` / `%cpu_system%` 显示客户端与系统 CPU 占用，`%gpu_client%` 显示客户端最忙 GPU 引擎占用，`%gpu_system%` 显示全部显卡中最忙物理引擎的系统占用。占用数值保留两位小数，例如 `GPU: %gpu_client%%`；`%gpu_name%` 为当前桌面显卡名称。`%memory%` 为客户端工作集，`%memory_used%` / `%memory_total%` / `%memory_free%` 为系统物理内存，`%commit_used%` / `%commit_total%` 为系统提交量与上限。首次采样或数据不可用时显示 `-`，同名变量与命令、CustomHUD 和 Performance HUD 使用相同统计口径。

- `%cpu_kernel%`：系统 CPU 内核占用，保留两位小数、不带百分号。
- `%memory_client%` / `%memory_working_set%`：客户端工作集，与 `%memory%` 相同；`%memory_private%`：客户端私有提交；`%memory_cache%` / `%memory_kernel%`：系统缓存与内核内存。内存值附带大小单位。
- `%disk_read%` / `%disk_write%`：系统物理磁盘合计读写速率；`%disk_activity%`：物理磁盘平均活动率，两位小数、不带百分号。
- `%io_read%` / `%io_write%`：客户端 I/O 读写速率，包括文件、管道和设备。
- `%network_system%`：所选网卡的上下行总速率；`%network_download%` / `%network_upload%`：下载与上传速率；`%network_capacity%`：收发链路容量之和；`%network_client%`：客户端网络值，当前显示未知 `-`。网卡范围沿用 Performance HUD 的 Network Interfaces。
- 所有速率变量按文件大小单位设置格式化并带 `/s`，独立于 HUD 的 Mbps 显示设置；`%processes%` / `%threads%` 为系统进程与线程数，`%handles_client%` / `%handles_system%` 为客户端与系统句柄数，均为整数。

- `Hide In Fullscreen Window`（全屏窗口时隐藏）：布尔，默认 `true`。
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
