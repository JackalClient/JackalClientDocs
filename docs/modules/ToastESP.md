# ToastESP
通知透视
分类：Window
描述：监视当前用户的 Windows 通知，并将来源、标题和正文转发到客户端。

## 需求
- 安全级别：涉及通知内容读取，使用时应注意个人隐私
- 权限需求：WinRT 模式需当前用户授权通知访问；安装时信任证书可能需要管理员确认
- 驱动依赖：否
- 联网需求：本地通知监听不需要联网
- 开发状态：稳定/常规
- 版本属性：普通可用（Free / Pro）

## 介绍
- ToastESP 将 Windows 通知的来源、标题和正文转发到客户端通知、标题、语音或灵动岛。
- 支持 WinRT 和 Legacy 两种采集模式，可在 Mode 中选择。

- WinRT 模式需要 Windows 10 2004 或更新版本，并由当前用户授权通知访问。
- 启用后转发新增和更新的通知；启动前的历史通知仅用于建立初始状态。
- 可显示应用图标；图标获取失败时使用默认图标。
- Notify Mode 选择 Island 时，以灵动岛通知卡片显示来源、正文和图标。
- Windows 通知中心与屏幕横幅的内容可能不同，系统免打扰和隐私设置会影响可读取范围。

- 在 Extensions 页面下载并安装 jd-toast-winrt 扩展。
- 先关闭正在运行的 WinRT 通知透视，再点击 Install and Start WinRT，或执行 /toastesp install。
- 在安装向导中核对发布者、证书指纹和目录，确认后按 Windows 提示完成信任与注册。
- Windows 请求通知访问时选择允许；向导完成后自动选择 WinRT 并启用模块。
- 若提示身份包未签名，请获取完整的已签名发行版本。迁移目录或更新时，先关闭所有客户端的通知监听，再按向导确认。

- Legacy 通过可见通知窗口采集内容，适合兼容性受限或 WinRT 无法使用的情况。
- 支持 QQ 聚合内容解析；可在 Mode 中手动选择。

- 更新扩展前，请关闭使用同一扩展目录的所有 ToastESP 监听。
- 关闭模块、切换模式或退出客户端时，后台监听会自动停止。

## 配置项
| 配置 | 默认值 | 说明 |
| --- | --- | --- |
| Mode（模式） | WinRT | 置顶显示。WinRT 使用原生通知监听；Legacy 保留旧版 UIAutomation 采集。 |
| Install and Start WinRT（安装并启动 WinRT） | 命令按钮 | 仅在 WinRT 模式显示，直接调用 `toastesp install` 打开安装向导，成功后自动启动模块。 |
| Exclude Client（排除客户端） | true | 排除客户端自身通知，避免转发循环。 |

| Notify Mode（通知模式） | Notify | 可选择 Off、Notify、Chatter、Title、Speak、Island、Actionbar、ChatBar。 |

- 模块开启期间切换 Mode 会重启通知监听。

## 历史更新
无

## 备注
- 缺少组件、身份未注册、通知权限被拒绝或启动失败时，会提示原因并关闭模块。修复安装或权限后重新开启，也可手动选择 Legacy。

## 相关命令
无

## 相关模块
无

## 相关资料
无
