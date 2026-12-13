# AutoDanmaku
自动弹幕
分类：Render
描述：根据xml文件自动发送弹幕。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 联网需求：本地播放无需联网；查询点赞数及下载会员样式、UP 主标记、图标时需要联网
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
- AutoDanmaku（自动弹幕）用于根据xml文件自动发送弹幕。
- 支持大会员彩色弹幕，文字从左到右呈淡粉色、白色、浅蓝色的平滑渐变，兼容独立字体、图层雾气、模糊与淡出效果。
- 会员渐变显示依赖弹幕文件中的样式信息；旧版下载文件可通过 BiliChatter 重新下载，BiliVideoHelper 会自动更新缺少样式信息的旧缓存。
- 适合在日常管理与自动化场景中按需启用。
- 初次使用可优先调整：File Selection Mode、Notify Danmaku File Name、Danmaku Font Size Mode。

## 配置项
- Box For Own Danmaku（本人弹幕方框）
  - 类型：布尔；默认：开启
  - 说明：将弹幕发送者哈希与客户端当前登录的 B 站账号进行比对，本人弹幕显示方框。支持长 UID、切换账号及退出登录；使用前请先在客户端登录 B 站。
- Box For Own Danmaku Color（本人弹幕方框颜色）
  - 类型：颜色；默认：White
  - 说明：开启本人弹幕方框后显示，用于调整方框颜色。
- Box For Own Danmaku Opacity (0~1)（本人弹幕方框不透明度）
  - 类型：数值；默认：1.0
  - 说明：范围 0～1，最终不透明度乘以 Chatter 的不透明度，并跟随暂停淡出、鼠标避让和分层效果。
- Box For Own Danmaku Roundness (0~1)（本人弹幕方框圆角程度）
  - 类型：数值；默认：0.1
  - 说明：范围 0～1，按弹幕字号决定圆角大小，同字号下长短弹幕具有一致的圆角。
- Highlight Uploader Danmaku（高亮 UP 主弹幕）
  - 类型：枚举；默认：Strict
  - 说明：Off 关闭；Normal 仅采用官方 UP 主标记，在弹幕左侧显示粉底白字 UP；Strict 还将发送者哈希与当前视频 UP 主 UID 比对，仅通过哈希识别的弹幕显示深红底白字 UP。BiliVideoHelper 同步时提供视频 UP 主信息；官方标记由 BiliChatter 下载时补全，缺少标记的旧缓存会自动更新。方框与 UP 标记均计入布局，并随字号、分层、雾气、模糊和淡出效果显示。
- VIP Gradient（大会员渐变弹幕）
  - 类型：布尔；默认：开启
  - 说明：同时控制会员样式查询与渐变显示。开启后，BiliChatter 下载时补全会员样式，BiliVideoHelper 自动更新缺少样式信息的旧缓存；带有会员标记的弹幕正文从左到右显示淡粉色、白色、浅蓝色渐变。关闭后停止新增样式查询并使用普通弹幕颜色。
- Like Icon（点赞图标）
  - 类型：布尔；默认：开启
  - 说明：同时控制点赞数查询与黄色点赞图标显示。按视频 CID、弹幕 ID 批量查询，预取未来 30 秒的弹幕，每批最多 50 条；结果在本次运行中缓存 5 分钟，失败后至少等待 30 秒再重试。查询需要 XML 中包含有效的 chatid 和弹幕 ID，未知点赞数暂不显示图标。
- Like Icon Threshold（点赞图标阈值）
  - 类型：整数；默认：10
  - 说明：开启 Like Icon 后显示，最小为 1。点赞数大于等于阈值时，在正文左侧显示黄色点赞图标，随字号缩放，并参与布局、分层雾气、模糊、鼠标避让和淡出。图标通过在线资源提前加载并缓存，下载失败后定期重试。
- Text Filter Mode（文本过滤模式）
  - 类型：枚举；默认：Replace
  - 说明：Off 关闭过滤；Replace 将匹配内容替换为星号；Delete 跳过整条匹配弹幕。
- Text Filters（文本过滤词组）
  - 类型：多选；默认：仅 Builtin
  - 说明：Builtin 使用内置屏蔽词；Numbers 匹配整条只含阿拉伯数字 0～9 的弹幕；Suggested (PRO) 使用专业版推荐词库；Custom 使用自定义词库。可组合选择。
- Text Suggested Filter Keywords (READONLY)（推荐屏蔽关键词，只读）
  - 类型：字符串列表；初始为空
  - 说明：点击可打开只读列表并滚动查看当前推荐关键词，随云端词库更新，匹配区分大小写；专业版选择 Suggested (PRO) 后生效。
- Text Suggested Filter Regex (READONLY)（推荐屏蔽正则表达式，只读）
  - 类型：字符串列表；初始为空
  - 说明：点击可打开只读列表并滚动查看当前推荐正则表达式，专业版选择 Suggested (PRO) 后生效。
- Text Custom Filter Keywords（自定义屏蔽关键词）
  - 类型：字符串列表；默认：空
  - 说明：选择 Custom 后生效，按区分大小写的子串匹配。
- Text Custom Filter Regex（自定义屏蔽正则表达式）
  - 类型：字符串列表；默认：空
  - 说明：选择 Custom 后生效，使用 ECMAScript 正则语法；中文字符组与长度限制按字符匹配，无效表达式跳过。推荐正则同样适用，Replace 将实际匹配的每个字符替换为一个星号。
- Text Suggested Filters Trigger Threshold（推荐屏蔽词触发阈值）
  - 类型：整数；默认：1
  - 说明：视频弹幕总数达到此值时应用推荐词库，按整份文件数量计算，跳转进度后仍使用原总数。此阈值仅控制推荐词库。
- Text Filter Apply To All Client Chatters（应用于所有客户端弹幕）
  - 类型：布尔；默认：关闭
  - 说明：开启后过滤规则同时应用到其他客户端弹幕，无需启用 Auto Danmaku。普通客户端弹幕的推荐过滤不受视频数量阈值限制。
- Update Suggested Filters（更新推荐屏蔽词库）
  - 类型：按钮
  - 说明：立即请求更新推荐词库并刷新只读列表。客户端每次启动也会更新，失败时沿用上次有效词库。
- File Selection Mode（弹幕文件选择模式。）
  - 类型：枚举；默认："Single File"
  - 说明：这是该模块的核心行为开关，不同选项对应不同执行策略。建议先保持默认 Single File ，确认稳定后再逐项切换比较效果。
  - 可选：Single File（单一文件）；Single File Loop（单一文件循环）；Folder Random Select（文件夹中随机选择）；Folder Sequential Select（文件夹中顺序选择）；Folder Loop Select（文件夹中循环选择）
- Path（路径）
  - 类型：文本；默认："danmaku_172423516.xml"
  - 说明：用于指定文件/目录路径。建议使用稳定的绝对路径并确认权限可访问，避免因路径变化导致功能失效。
- File Selection Max Attempts（文件选择最大尝试次数）
  - 类型：数值；默认：5
  - 说明：用于指定文件/目录路径。建议使用稳定的绝对路径并确认权限可访问，避免因路径变化导致功能失效。
- Recursive Selection in Folder（文件夹中选择文件时采用递归）
  - 类型：布尔；默认：false
  - 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- List Current Index（列表当前索引）
  - 类型：数值；默认：0
  - 说明：这是数值型配置。默认值 0 通常在稳定性与效果之间做了平衡，建议小步调整并观察实际变化。
- File Gap Duration (ms)（文件间隔时间 (毫秒)）
  - 类型：数值；默认：0L
  - 说明：用于控制检测/刷新/动画节奏。默认值 0L 以稳定为主；调小会更灵敏但可能增加资源占用，调大则更省资源但响应更慢。
- Correct /n to NewLine（纠正/n为换行符）
  - 类型：布尔；默认：true
  - 说明：这是开关型配置。默认值 true 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Notify Danmaku File Name（通知弹幕文件名）
  - 类型：布尔；默认：true
  - 说明：用于选择结果反馈方式。默认值 true 适合大多数场景；若你不想打扰可改为更安静的输出方式。
- Show Top Danmaku（展示顶部居中弹幕）
  - 类型：布尔；默认：true
  - 说明：这是行为开关项。建议先按默认值使用，确认行为符合预期后再逐项启停，避免多个开关同时改动造成排查困难。
- Show Bottom Danmaku（展示底部居中弹幕）
  - 类型：布尔；默认：true
  - 说明：这是行为开关项。建议先按默认值使用，确认行为符合预期后再逐项启停，避免多个开关同时改动造成排查困难。
- Show Reverse Danmaku（展示逆向弹幕）
  - 类型：布尔；默认：true
  - 说明：这是行为开关项。建议先按默认值使用，确认行为符合预期后再逐项启停，避免多个开关同时改动造成排查困难。
- Horizontal Reverse（横向翻转）
  - 类型：布尔；默认：false
  - 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Vertical Reverse（纵向翻转）
  - 类型：布尔；默认：false
  - 说明：这是开关型配置。默认值 false 代表作者推荐的初始行为；若要改动，建议一次只改一个开关便于观察影响。
- Danmaku Font Size Mode（弹幕字号模式）
  - 类型：枚举；默认："Auto"
  - 说明：用于控制文本可读性。默认字号 Auto 适合多数分辨率；高分屏可适当加大，低分辨率建议减少以免拥挤。
  - 可选：Fixed（固定）；Auto（自动）；Manual（手动）
- White Danmaku Color（白色弹幕颜色）
  - 类型：枚举；默认："White"
  - 说明：用于控制视觉配色。建议先选对比度高的配色保证可读性；若是动态颜色，注意在复杂背景下的辨识度。
  - 可选：见 [NAMED_COLOR_BASE_LIST](./NAMED_COLOR_BASE_LIST.md)
- White Danmaku Color Frozen（白色弹幕颜色是否冻结）
  - 类型：布尔；默认：false
  - 说明：用于控制视觉配色。建议先选对比度高的配色保证可读性；若是动态颜色，注意在复杂背景下的辨识度。
- Danmaku Font Size Manual Scale（弹幕字号手动缩放）
  - 类型：数值；默认：1.0f
  - 说明：用于控制文本可读性。默认字号 1.0f 适合多数分辨率；高分屏可适当加大，低分辨率建议减少以免拥挤。
- Lazy Danmaku Pushing（懒汉式推送弹幕）
  - 类型：布尔；默认：false
  - 说明：开启后每帧推送一条到期弹幕；关闭后分批推送到期弹幕，减少密集或积压弹幕造成的卡顿。已过期内容自动跳过。
- Hotkey (Next Danmaku File)（快捷键（下一个弹幕文件））
  - 类型：按键/复合；默认：`{ { "Keybind", {VK_LCONTROL, VK_LMENU, '2' } }`}
  - 说明：用于设置快捷键触发。建议避免与系统或常用软件冲突，优先使用组合键提高可控性。

## 历史更新
- 密集弹幕按批次推送，并跳过已过期内容，改善积压弹幕造成的卡顿。
- 修复 XML 弹幕颜色偏蓝的问题，兼容八字段的旧版 XML 和带屏蔽等级的新版 XML。
- 新增文本替换与删除过滤，支持多选内置、纯数字、专业版推荐和自定义词库；推荐词库自动更新并支持手动刷新，可选择应用到所有客户端弹幕。
- v1.1.2：模块关闭时会自动清理当前场上已暂停的同步弹幕。
- 17. 修复 AutoDanmaku 模块因为编码而无法启动问题。
- 22. 修改 AutoDanmaku 的示例文件为 danmaku_172423516.xml
- 15. 添加模块：Auto Danmaku，用于自动解析B站弹幕 XML 文件并自动播放弹幕。

## 备注
- XML 颜色字段采用十进制 RGB888，例如 `16711680` 为红色、`65280` 为绿色、`255` 为蓝色；白色弹幕继续遵循 `White Danmaku Color` 配置。

- 配合 BiliVideoHelper 同步视频弹幕时，视频暂停会停止发送新弹幕；当前同步弹幕立即开始 3 秒淡出，滚动及反向弹幕继续移动。淡出期间恢复播放会恢复尚未消失弹幕的不透明度；完全淡出的弹幕会被移除。
- 模块关闭时会清理当前场上已暂停的同步弹幕，避免外部同步源暂停后留下静止弹幕。
- 该模块可能受系统版本、权限级别、目标进程状态或安全软件策略影响；若功能未生效，优先检查管理员权限、驱动依赖、联网状态与系统兼容性。

## 相关命令
无

## 相关模块
- [Arraylist (模块列表)](./Arraylist.md)
- [Ambience (环境气氛)](./Ambience.md)
- [AutoTitle (自动标题)](./AutoTitle.md)
- [AutoTotem (自动图腾)](./AutoTotem.md)
- [AudioVisualizer (音频可视化)](./AudioVisualizer.md)
- [LyricsPhysics (物理歌词)](./LyricsPhysics.md)
- [BetterLyrics (更好的歌词)](./BetterLyrics.md)
- [MusicOverlay (音乐信息)](./MusicOverlay.md)

## 相关资料
无
