# PlayerList
玩家列表
分类：Render，位于 MCDisplay 下方。
描述：显示 Minecraft 玩家头像、名称、被你击杀的次数与生存状态。

## 需求
- 版本属性：专业版独有
- 权限需求：无
- 驱动依赖：否
- 联网需求：列表识别不需要联网，在线头像首次获取需要联网。

## 介绍
- 开启后自动启用 MinecraftUtils 和 Log Parser Utilities，根据游戏日志中的加入、离开、发言和死亡提示维护玩家名单。
- 名单按 Minecraft 实例分别显示；切换服务器或断线后清空。发言与死亡补充可分别关闭。
- 默认显示头像、名称、被我击杀次数和状态。头像不可用时使用默认头像，未知或零击杀数显示 -。
- 新玩家显示 Alive；检测到死亡后显示死因或 Dead。再次加入时恢复 Alive，并保留累计被我击杀次数。
- Filter Player Names 默认开启，用于过滤系统消息等无效名称。Fill Missing Players 可按服务器报告的人数补齐 ? 占位行。
- PrivacyProtect 的 StringFilter 可过滤显示名称和死因中的敏感内容。
- 支持行排序、入场缓动，以及 HUD Editor 拖动和缩放。

- 重启客户端后，可恢复仍在运行的同一 Minecraft 实例名单与场景。关闭模块时保留名单，切换世界或断线时清空。
- 默认仅在 Skywars、LuckyIslands、PillarOfFortune 显示表格。其他场景可选择只显示标题、显示场景名或隐藏整个 HUD。
- HUD Editor 中始终保留预览，便于拖动和缩放。

- 支持 joined the game、joined your game、left the game、left your game 等进退服提示。
- 提示包含当前人数与人数上限时，列表会据此校正行数。开启 Fill Missing Players 后，缺失玩家以 ? 占位；关闭后仅显示已识别的玩家。
- 玩家重新加入时恢复 Alive；切换世界或断线时清空名单。

## 配置项
- Severely Inappropriate Name Protection 可选择 Off、Follow Streamer 或 On，默认 Follow Streamer；跟随模式在 PlayerList 与 Streamer 都开启时生效。
- 检测到严重不当名称后，可执行 Black Capture 或 Disable Streamer，并发送固定的 Severely Inappropriate Name Detected 提示。
- 通知支持 Off、Notify、Chatter、Title、WinToast 和 Real Chatter，默认使用红色 Title。Real Chatter 需要有效直播间信息。
- Black Capture 触发后需手动恢复。保护动作和通知可分别设置。

- HUD Background：是否显示背景，默认 true。
- HUD Background Opacity (0~1)：背景不透明度，默认 0.3。
- HUD Background Round Corners：背景是否圆角，默认 true。
- HUD Background Roundness (0~1)：背景圆角程度，默认 0.5。
- HUD Background Color：统一 Color 类型，默认 Black，支持预设、RGBA 和 Sin。
- HUD Shadow：是否显示阴影，默认 true；可独立于背景显示。
- HUD Shadow Opacity (0~1)：阴影不透明度，默认 0.5，不与背景不透明度相乘。
- HUD Shadow Thickness：阴影厚度，默认 20.0，跟随整体缩放。
- HUD Scale：整体缩放，默认 1.0，不跟随 ClickGUI 缩放。
- HUD Text Opacity (0~1)：文字与图标不透明度，默认 1.0。
- HUD Title：显示标题，默认 true；左侧图标为 `newplayers.png`。
- HUD Title Text：标题文字，默认 `Players ({count})`；`{count}` 在开启未知玩家补齐时使用校正人数（包括占位行），关闭时使用实际已知玩家数；`{max_count}` 替换为已检测到的人数上限，未知上限显示 `-`。未收到人数信息时使用已识别姓名行数。
- HUD Title Color：统一 Color 类型，默认 White。
- HUD Table Data：多选 combobox，可选 Avatar、Name、Kills by me、Status，默认全部开启；列按此固定顺序排列。
- Fill Missing Players：补齐未知玩家，默认 true。已知名单不足校正人数时补齐 `?` 占位行；关闭后只显示实际掌握的玩家及相应人数。占位行与真实玩家共用列选择、整体缩放、鼠标淡出、场景筛选及布局缓动。
- Filter Player Names：过滤无效玩家名称，默认 true；保留本人，不应用 AutoL 黑名单，对已有名单也即时生效。
- Cheater Name Detection：按名称规则标记疑似作弊者，默认 true。名称标记仅供参考，请结合实际行为判断。
- Player Name Color：普通玩家名称颜色，默认 Gray。
- Your Name Color：本人名称颜色，默认 Green，优先于作弊者名称颜色。
- Cheater Name Color：疑似作弊者名称颜色，默认 Red。
- Status Alive Color：存活状态颜色，默认 Dark Green。
- Status Dead Color：普通死亡状态颜色，默认 Red。
- Status Killed Color：被本人击杀的死亡状态颜色，默认 Gold。
- Easing Speed (0~1)：布局及新行的缓动速率，默认 0.15；0 关闭缓动，1 立即到达目标。
- Give Way to Mouse：默认 true，鼠标进入 HUD 实际区域时整体平滑淡出到 20% 不透明度，离开后恢复，不移动 HUD。文字、图标、背景、阴影和背景模糊同步淡出，背景与阴影的不透明度仍独立。
- Hide When Minecraft Not Focused：默认 true，当前 Minecraft 实例未聚焦时向最近屏幕边缘缓动隐藏，聚焦后恢复；Hud Editor 编辑时不隐藏。
- Sort By：Join Order、Kills by me、Name、Name Length，默认 Join Order；名称长度相同时按名称排序，名称排序不区分大小写。
- Sort Order：Ascending、Descending，默认 Ascending。
- Sort Topmost Cheaters：疑似作弊者置顶，默认 true；置顶组内部仍遵循排序设置。
- Sort Topmost Yourself：本人置顶，默认 true；优先级高于作弊者置顶。
- Vertical Anchor：Top、Center、Bottom，默认 Top；列表高度变化时从纵向锚点向外伸缩。
- Horizontal Anchor：Left、Center、Right，默认 Left；列表宽度变化时从横向锚点向外伸缩。
- X Rate、Y Rate：HUD 锚点位置占屏幕的比例，默认分别为 0.3、0.1。
- Add Players from Death Detection：默认 true，通过普通死亡检测补充缺失死者，记录死因与被本人击杀状态；补充时仍遵守人数上限，超过上限移除最早加入的玩家。
- Add Players from Chat Detection：默认 true，通过普通发言检测补充缺失发言者，已有玩家保持原生死状态与加入顺序；补充遵守人数上限并保存到真实名单缓存。
- Stream Sabotage Protection：On、Only Streamer Enabled、Off，默认 Only Streamer Enabled。
- Stream Sabotage Notify：Off、Notify、Chatter、Title、WinToast、Real Chatter，默认 Title，使用红色提示。
- Stream Sabotage Actions：Off、Black Capture、Disable Streamer，默认 Black Capture。
- Visible Scenes：多选 combobox，可选 Unknown、Lobby、Skywars、Bedwars、LuckyIslands、PillarOfFortune、EggWars、FFA；默认选中 Skywars、LuckyIslands、PillarOfFortune，可以取消全部选择。
- Outside Selected Scenes：Hide Table、Hide Table and Show Scene、Hide HUD，默认 Hide Table。Hide Table 仅显示标题，关闭标题时隐藏 HUD；Hide Table and Show Scene 在表格位置用粉色显示当前场景；Hide HUD 完全隐藏。

- 选项按布局、背景、阴影、标题、玩家名称、状态、排序、场景筛选、直播捣乱防护分组，相关颜色与附属项仅在对应开关或数据列开启时显示；保护关闭时隐藏通知与动作选项。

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
