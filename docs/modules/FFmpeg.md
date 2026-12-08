# FFmpeg
FFmpeg
分类：Misc
描述：配置 FFmpeg、FFprobe、FFplay 的程序路径和环境变量。

## 需求
- 安全级别：常规模块
- 权限需求：修改系统 PATH 时按需单独申请管理员授权
- 驱动依赖：否
- 联网需求：下载扩展时需要
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
- 该模块用于设定三个音视频工具的路径。填写程序完整路径，或安装 ffmpeg 扩展后点击 Fill Pathes Now。命令可直接使用，模块开关仅用于显示启用状态。

- 两个 Add 开关在更改后立即把程序所在目录加入或移出对应 PATH；开启时修改路径或自动填充，也会应用新路径。需要管理员权限时，系统会为独立命令提示符申请授权；取消或失败后对应开关关闭。关闭开关会移除对应工具目录，请确认该目录是否还供其他工具使用。

## 配置项
- FFmpeg Path（FFmpeg 路径）：文本，默认空，填写 ffmpeg.exe 完整路径。
- FFprobe Path（FFprobe 路径）：文本，默认空，填写 ffprobe.exe 完整路径。
- FFplay Path（FFplay 路径）：文本，默认空，填写 ffplay.exe 完整路径。
- Add to User PATH（加入用户 PATH）：开关，默认关闭，将有效程序的目录加入当前用户 PATH。
- Add to System PATH（加入系统 PATH）：开关，默认关闭，将有效程序的目录加入系统 PATH，按需申请管理员授权。
- Sync（同步）：开关，默认开启，在 Check Module Toggle 检查时刷新三个路径和两个 PATH 开关。保留有效自定义路径，从系统和用户 PATH 查找缺失工具。
- Sync Now（立即同步）：按钮，立即执行一次同步。
- Search With Everything（使用 Everything 搜索）：按钮，开启 Everything 后依次执行三次 findfile，显示 ffmpeg.exe、ffprobe.exe、ffplay.exe 的搜索结果。
- Fill Pathes Now（立即填充路径）：按钮，优先使用已安装的 ffmpeg 扩展，缺少工具时使用 Everything 搜索，填充后应用已开启的 PATH 设置。
- Download Extension（下载扩展）：按钮，从扩展市场安装 ffmpeg。

## 历史更新
- v1.2.3：新增 FFmpeg 设定模块、三个工具命令及 PATH 管理。

## 备注
- 安装扩展需要网络；搜索本机程序需要 Everything 可正常开启。有效自定义路径优先保留，使用 Fill Pathes Now 可改用扩展附带的工具。定期同步受全局 Check Module Toggle 设置控制。

## 相关命令
- `/ffmpeg [arguments...]`
- `/ffprobe [arguments...]`
- `/ffplay [arguments...]`

- 例如：`/ffmpeg -i "D:\Music\input.wav" "D:\Music\output.mp3"`。

## 相关模块
- [Everything](./Everything.md)
- [TesseractOCR](./TesseractOCR.md)

## 相关资料
- FFmpeg 扩展与命令安装方法见[扩展与 SDK](../extension-sdk.md)。
