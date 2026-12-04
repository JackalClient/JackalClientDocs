# Translator
翻译器
分类：未分类
描述：使用 Edge、有道、DeepL、小牛等服务翻译文本。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 联网需求：是
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
Translator（翻译器）为翻译命令和其他调用统一翻译入口的功能提供在线翻译服务。
`/translate` 与 `/translatecopy` 直接使用本模块所选模式；异常回复的处理同样适用于命令及其他调用统一翻译功能的模块。选择 Fallback 时，原文会发送给后续尝试的翻译服务。
适合在日常管理与自动化场景中按需启用。
初次使用可优先调整：Mode、DeepL Use Custom ApiKey、Niutrans Use EnvVar ApiKey: NIUTRANS_API_KEY。

`/translateoffline` 的中文简繁及地区字形转换使用独立的 OpenCC 扩展，首次实际转换自动下载，安装后可离线运行。下载期间保留原文，收到安装通知后重新执行；该命令与本模块选择的在线服务分别使用。

## 配置项
- Module Status Auto Switch（模块状态自动切换）
 类型：布尔；默认：true
 说明：这是行为开关项。建议先按默认值使用，确认行为符合预期后再逐项启停，避免多个开关同时改动造成排查困难。
- Mode（模式）
 类型：枚举；默认："Edge"
 说明：选择翻译服务；Youdao 使用有道桌面客户端私有接口，无需填写 ApiKey，不依赖本机安装有道客户端。
 可选：Edge；Youdao（有道翻译）；DeepL；Niutrans（小牛翻译）；PearAPI；ApiHz；ApiHz 2；AI（人工智能）。
- Unexpected Response Handler（异常回复处理）
 类型：枚举；默认："Clear"
 说明：处理空结果、拒绝翻译回复，如“抱歉，我不能完成这个请求。”或包含“无法提供您所要求的内容”的回复。Off 保留回复；Clear 清空结果；Raw 返回原文；Fallback 按 Youdao、Edge、DeepL 顺序尝试其他翻译源，跳过当前来源，均失败时清空结果。此设置适用于所有调用统一翻译功能的场景。
 可选：Off（关闭）；Clear（清空）；Raw（原文）；Fallback（后备方案）。
- AI Prompt（人工智能提示词）
 类型：多行文本；默认："将冒号后面的文本翻译成{lang}，直接输出即可，不要输出其他任何内容：\n{text}"
 说明：仅在 Mode 选择 AI 时显示。{lang} 替换为目标语言名称，{text} 替换为待翻译文本。
## 历史更新
- v1.2.3：新增统一异常回复处理，支持清空、返回原文或依次尝试其他翻译源；AI Prompt 仅在 AI 模式显示。
- v1.2.1：新增 Youdao 模式，支持自动识别原文及简繁中文等多语言翻译。
- 29. 为 Translator 模式添加：PearAPI，可能不是很稳定，有时候会报 500 错误
- 27. 添加模块：Translator，翻译器及设定。

## 备注
Youdao 为实验性私有接口，无可用性承诺，密钥、协议及限流策略可能变化。仅限个人学习研究；商业用途应使用官方开放平台。需要尝试其他服务时，可将 Unexpected Response Handler 设为 Fallback。

指定目标语言时由有道识别原文，支持 `zh` / `zh-CN` / `zh-Hans` / `zh-CHS`（简体）、`zh-TW` / `zh-Hant` / `zh-CHT`（繁体）、`en`、`ja` / `jp`、`ko` / `kor` 等代码；未指定目标语言时沿用百度检测，中文译为英文，其他语言译为简体中文。

动态密钥仅在进程内缓存一小时，鉴权失败最多刷新重试一次；请求串行执行，连接超时八秒，取密钥总超时十五秒，翻译总超时三十秒。不完整的流式结果不会作为译文返回。

该模块可能受系统版本、权限级别、目标进程状态或安全软件策略影响；若功能未生效，优先检查管理员权限、驱动依赖、联网状态与系统兼容性。

## 相关命令
`/translate`、`/translatecopy`、`/translateto`、`/translatetocopy`、`/translateloop`、`/translateloopcopy`。

## 相关模块
无

## 相关资料
无
