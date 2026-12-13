# PowerSaving

节电模式，分类：Render。

开启后临时约束渲染与采样开销。模块开关和配置档案保存用户自己的设置，临时生效值不会写入档案。关闭模块或不再满足触发条件时，撤销接管并恢复仍被用户启用的模块。省电期间手动关闭某个被暂停模块，退出省电后不会重新开启它。

## 档位与触发

| 配置项 | 默认值 | 用法 |
| --- | --- | --- |
| Preset | Balanced | Legacy 保留原有配置方式；Balanced 适度降级；Aggressive 进一步降低视觉开销；Custom 按类别选择 |
| Activation | Always | 可改为 System Energy Saver 或 On Battery；无法读取系统电源状态时等待，不误触发 |
| Limit FPS | 60 | 省电帧率硬上限，范围 15～240，同时尊重客户端更低的 Max FPS |
| Interactive FPS | 60 | Custom 的菜单、HUD 编辑及截图交互预算 |
| Dynamic HUD FPS | 30 | Custom 的其余可见场景预算 |
| Managed Categories | 全选 | Custom 可选择 Frame Rate、Visual Effects、Decoration、Telemetry |
| Forbid Some Modules | true | Legacy/Custom 暂停原有五个特效模块；Custom 需同时勾选 Visual Effects |
| Weak Rendering | true | Legacy/Custom 简化动态文字着色；Balanced/Aggressive 自动生效 |
| Hide Controlled Options | true | 默认隐藏被接管选项，关闭后以只读方式显示 |
| Notify Policy Changes | true | 接管生效、释放时通知；资源恢复失败另行提示 |
| Managed Options | 按钮 | 查看当前接管摘要及用户值 → 生效值；受影响配置页也提供摘要 |

新档案使用 Balanced。旧档案缺少 Preset 时迁移到 Legacy，原有 Limit FPS、Forbid Some Modules、Weak Rendering 保留。Legacy 仍保留原先在客户端上限更低时将该上限减半、最低 15 FPS 的兼容行为。

## 运行时策略

| 内容 | Balanced | Aggressive |
| --- | --- | --- |
| 交互 / 动态 HUD 帧率 | 60 / 30 | 30 / 15 |
| MotionBlur、Shaders、WarpUI、HUDBlur、GUIBlur | 暂停 | 暂停 |
| Glow（专业版） | 保留用户选择 | 暂停 |
| Neverlose 动态背景 Shader | 临时关闭，静态图片保留 | 临时关闭，静态图片保留 |
| FancyText、Chatter、Island 的相关过渡/雾化模糊 | 暂时关闭适用项 | 暂时关闭适用项 |
| ParticleLyrics 粒子密度 | 最高 0.35 | 最高 0.15 |
| GUI 阴影/抗锯齿、部分 HUD 阴影与视差、镜头晃动和音频脉动装饰 | 保留 | 降级适用项 |
| Performance HUD 指标 / 图表刷新间隔下限 | 2000 / 1000 ms | 5000 / 2000 ms |
| 音频频谱分析间隔下限 | 100 ms | 200 ms |

音频预算实际作用于采集回调的 DSP/FFT。仍有全局脉动或节拍效果依赖时保留原分析频率；没有可见频谱模式、节拍或全局消费者时暂停分析，不关闭音频播放、媒体时间轴或 CDP。Custom 的 Telemetry 类别控制采样预算。

恢复模块仍经过原有权限与可用性检查。若资源恢复失败，保留用户的启用意图并保持该模块暂停，通知一次，不逐帧重试；用户手动切换或重新加载档案后可重试。互斥模块仍遵循原有互斥规则。

## 范围与验证

本批尚未实现静态 HUD 自动识别、输入与绘制解耦、通用后台消费者调度和无变化停绘。Hidden 原有的低帧率兼容路径继续使用。未修改媒体同步、CDP 保活或业务防护任务的周期。

未进行编译、客户端实测或性能测量，不能据此承诺具体 CPU/GPU 降幅。
