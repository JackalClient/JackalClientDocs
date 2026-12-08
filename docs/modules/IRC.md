# IRC
新版聊天室
分类：Web
描述：和验证合二为一的聊天室系统。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 联网需求：是
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
- 该模块用于客户端账号系统和聊天室。
- 命令语法在下面

## 配置项
- Realm Route Order（Realm 线路顺序）
  - 类型：枚举；默认："CN-Ali > GL-EdgeOne > GL-Web"
  - 说明：控制新版 Realm WS 连接时三条线路的尝试顺序。每条线路会按配置顺序尝试，并保留协议兜底。
  - 可选：CN-Ali > GL-EdgeOne > GL-Web；CN-Ali > GL-Web > GL-EdgeOne；GL-EdgeOne > CN-Ali > GL-Web；GL-EdgeOne > GL-Web > CN-Ali；GL-Web > CN-Ali > GL-EdgeOne；GL-Web > GL-EdgeOne > CN-Ali
- Realm Route Order Auto Adjust（Realm 线路顺序自动调节）
  - 类型：布尔；默认：true
  - 说明：开启后，如果当前首选 Realm 线路连续多次失败、但后续线路可以连接成功，客户端会自动把该线路移动到顺序最后，并同步修改 Realm Route Order。
- Old Messages Threshold (s)（久远消息阈值 (秒)）
  - 类型：数值；默认：180
  - 说明：见下
- Ignore Old Messages（忽略久远的消息）
  - 类型：布尔；默认：true
  - 说明：忽略较早的消息。具体值为 `Old Messages Threshold (s)`
- Cancel Sending When As Guest（访客身份时取消发送）
  - 类型：布尔；默认：true
  - 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Cancel Sending Repeated Message（取消发送重复消息）
  - 类型：布尔；默认：true
  - 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Notify My Mentions（通知对我的@）
  - 类型：枚举；默认："Notify"
  - 说明：用于选择结果反馈方式。默认值 Notify 适合大多数场景；若你不想打扰可改为更安静的输出方式。
  - 可选：Off（关闭）；Notify（通知）；Chatter（弹幕）；Title（标题）；Actionbar（行为栏）；WinToast（系统通知）
- Message Notify Type（消息通知类型）
  - 类型：枚举；默认："Notify"
  - 说明：用于选择结果反馈方式。默认值 Notify 适合大多数场景；若你不想打扰可改为更安静的输出方式。
  - 可选：Off（关闭）；Notify（通知）；Chatter（弹幕）；Actionbar（行为栏）；Title（标题）；Island（岛）
- Quick Send Style（快速发送的样式）
  - 类型：枚举；默认："Input Box"
  - 说明：快速发送的弹窗方式。
  - 可选：Off（关闭）；Bottom Chat（底部聊天栏）；Input Box（输入框）
- Quick Send Hotkey（快速发送快捷键）
  - 类型：按键/复合；默认：`{ { "Keybind", {VK_LCONTROL, VK_LMENU, '0' } }`}
  - 说明：按键后会弹窗，可以输入文本后确认发送
- Message Length Limit Via GET（使用GET时的消息长度上限）
  - 类型：数值；默认：39
  - 说明：无
- Speak Message（讲述消息）
  - 类型：布尔；默认：true
  - 说明：开启后会朗读收到的聊天消息。
- Speak Max Length（最大讲述长度）
  - 类型：数值；默认：60
  - 说明：讲述时允许的最大长度。
- Anti Spam（反刷屏）
  - 类型：布尔；默认：true
  - 说明：开启后，如果连续收到完全相同的同一用户消息，新重复消息会被屏蔽，不再输出到通知、控制台或聊天栏。
- Console Output（控制台输出）
  - 类型：布尔；默认：true
  - 说明：是否在控制台输出。
- Fast Send With # Prefix Command（使用#开头的命令快速发送）
  - 类型：布尔；默认：true
  - 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Blocked User Names (Sep With Semicolon) (PRO)（已屏蔽用户名称（用分号分隔）（专业版））
  - 类型：文本；默认：""
  - 说明：专业版用户可以指定屏蔽用户发言。
- Underline Pro User Messages（为专业版用户的消息添加下划线）
  - 类型：布尔；默认：true
  - 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Taboo Filter（违禁词过滤）
  - 类型：布尔；默认：false
  - 说明：开启后，命中客户端内置词库的违禁词会被替换为*。
- Presence Message Cooldown Enabled（登入离开消息冷却启用）
  - 类型：布尔；默认：true
  - 说明：开启后，同一用户的登入消息和离开消息会分别按冷却时间限频，减少用户频繁上下线造成的刷屏。
- Presence Message Cooldown (min)（登入离开消息冷却（分钟））
  - 类型：数值；默认：5
  - 说明：同一用户同一类登入/离开消息的最短输出间隔。每个用户的登入和离开分别计时。
- NL User Chat Box Style（Neverlose用户聊天框样式）
  - 类型：枚举；默认："Text"
  - 说明：控制 Neverlose GUI 用户信息页下方 IRC 聊天框的显示样式。 `Text` 为经典文本聊天框， `Modern` 为现代聊天框风格，支持消息和头像的右键菜单。
  - 可选：Text（文本）；Modern（现代）

## 历史更新
- v1.2.0：连接反复断开时，相同接收错误最多每 5 分钟输出一次；补充空闲连接保活，并保留不稳定线路的重试退避。
- v1.2.0：修复长时间运行后连接超时却无法恢复、导致专业版验证、授权刷新及 IRC 发送持续失败的问题；网络异常时自动重连，并逐步延长失败重试间隔。
- v1.1.6：Neverlose 用户聊天框新增历史分页、鼠标选区、等级标识、+1 跟发和服务端消息撤回，并解除 Chat Bar 模块依赖。
- v1.1.4：完善 Neverlose 用户聊天框 Modern 样式，增加用户名/称号显示并修正自己的消息方向。
- v1.1.4：Neverlose 用户聊天框 Modern 样式新增消息/头像右键菜单、翻译切换和管理操作入口。
- v1.1.4：新增登入/离开消息冷却配置，并新增 Neverlose 用户聊天框 Modern 气泡样式配置。
- v1.1.3：优化免费版未登录时的自动登录重试频率，减少未登录状态下的日志刷屏。
- v1.1.2：修复消息显示中用户名以称号前缀开头时仍可能被截断的问题。

## 备注
- 完成登陆后，在命令行可以用#开头发消息。请友善交流。不合规的消息可能会导致被禁言或封禁。

- 切换档案时保留当前账号的登录凭据。若新档案关闭 IRC，客户端断开聊天室连接；再次开启时使用已保存的账号恢复登录。连续切换档案时按最终的模块状态连接。

- 每条消息最多 40 个字符，支持中文和表情。异常消息会被拦截，减少聊天中出现乱码的情况；正常短消息仍持续发送失败时，请重新登录或更新客户端。

## 相关命令
- /irc
- 切换IRC聊天室模块状态（最新 Realm WS 系统）。

- /irc login &lt;user&gt; &lt;pass&gt;
- 登录 Realm 账号。

- /irc email send register &lt;email&gt;
- 向指定邮箱发送注册验证码。

- /irc email send reset &lt;email&gt;
- 向指定邮箱发送重置密码验证码。

- /irc register &lt;user&gt; &lt;pass&gt; &lt;email&gt; &lt;code&gt; [card]
- 注册 Realm 账号并自动登录。code 为邮箱验证码；card 为 Pro 激活码（Pro 版可选）。

- /irc resume
- 使用本地 token 自动恢复登录。

- /irc guest
- [FREE] 使用访客登录。

- /irc password change &lt;newPassword&gt;
- 登录后修改密码（30 秒冷却，newPassword 可包含空格）。

- /irc password reset <user/email> &lt;code&gt;
- 未登录重置密码（60 秒冷却）。成功后会发送随机密码到邮箱。

- /irc logout
- 退出当前登录并断开 WS 连接。

- /irc status
- 查看 WS/认证/IRC 加入状态。

- /irc setname &lt;name&gt;
- 设置 Realm 用户昵称（Title 字段）。服务端会校验内容并限制每天仅可修改一次。

- /irc list
- 查看当前在线用户数量。PRO 下按用户组分组显示在线用户，格式为：
- [前缀] title - (username) #id
- 当 title 为历史默认值 Rookie 时，客户端自动回退显示 username。
- 在 Neverlose GUI 中，手动执行该命令也会临时刷新右上角在线人数徽标。

- /irc announce list [page=1]
- 拉取 IRC 公告列表（Realm WS 最新系统）。

- /irc report &lt;type&gt; [detail...]
- 【WIP 维护中】举报用户行为。type 为举报类型（如 crack），detail 为补充说明（可选）。

- /irc block &lt;name&gt;
- /irc unblock <name|all|*>
- 【PRO】屏蔽/取消屏蔽指定用户（用分号分隔多个名字）。

- /irc send [msg...]
- 发送一条聊天室公共信息（Realm WS 最新系统）。你需要先登入IRC并启用模块。
- 如果不填 msg，将会打开一个框，你可以在里面输入（也可以输入中文）。
- 当前不支持私聊。友善交流讨论。

## 相关模块
- [IRCLegacy (旧版聊天室)](./IRCLegacy.md)

## 相关资料
- [【JackalClient 新版IRC和验证系统说明】](https://www.yuque.com/wormwaker/tkpgqw/pzx8qe24d90ildn4?singleDoc)
