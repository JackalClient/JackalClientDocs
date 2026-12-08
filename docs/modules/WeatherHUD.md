# WeatherHUD
天气显示
分类：Web（位于 WeatherInfo 上方）
描述：在 HUD 中显示当前天气数据，复用 WeatherInfo 的数据源、城市和接口配置。

## 需求
- 安全级别：常规模块
- 权限需求：无
- 驱动依赖：否
- 联网需求：是；选择 QWeather 时需要可用的 ApiKey 与 ApiHost
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
- 显示所选数据源的当前天气。复用 WeatherInfo 的 Data Source、城市、自动定位和连接超时设置，默认使用 Open-Meteo；选择 QWeather 时使用其 ApiKey、ApiHost。无需打开 WeatherInfo 模块开关，可运行一次 WeatherInfo 手动更新缓存。Open-Meteo 暂未提供的能见度、露点显示为破折号。

- 专业版 [Mini Map](MiniMap.md) 位于本模块上方，用于显示全国云图和雷达图。

## 配置项
| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| Components | Temperature、Feels Like、Weather、Weather Icon | 多选显示字段，天气描述与图标可独立开关 |
| Weather Consider AQI | true | 晴、阴或多云时，按轻度、中度、重度污染显示对应雾霾文字、图标及 Weather 背景；与 WeatherInfo 的同名开关独立控制 |
| Style | Card | Card：大温度与天气图标；省市显示在右上角；Compact：紧凑列表；Table：字段、数值二维表格。后两种布局的图标居中显示在列表或表格上方 |
| Scale | 1.0 | 整体缩放，可在 HUD 编辑器调整位置和大小 |
| Background | true | 显示背景 |
| Background Mode | Weather | Weather：按天气生成分层曲线；Color：使用指定颜色 |
| Background Moving Speed | Medium | 仅开启背景且选择 Weather 模式时显示，提供 Slow、Medium、Fast 三档；切换速度时背景位置连续变化 |
| Background Color | Black | 仅 Color 模式显示，支持统一颜色选择器 |
| Background Opacity (0~1) | 0.5 | 背景不透明度 |
| Hide HUD When Sunny | false | **开启后在晴天淡出背景**，含晴朗夜间；文字和图标继续显示。旧晴天开关键名自动兼容 |
| Text Opacity (0~1) | 1.0 | 根据背景亮度选择深色或浅色文字，使用客户端通用文本绘制；随通用 MSDF 设置保持缩放清晰度 |
| Text Shadow | false | 为全部 HUD 文字开启阴影，与背景 Shadow 独立控制 |
| Give Way to Mouse | true | 鼠标经过时整块 HUD 平滑淡出至原不透明度的 20%，移开后恢复；HUD 编辑时暂停避让 |
| Hide In Fullscreen Window | true | 前台窗口全屏时隐藏整个 HUD，HUD 编辑器开启时保留显示 |
| Hide When Menu On | false | ClickGUI 菜单打开时隐藏整个 HUD，HUD 编辑器开启时保留显示 |
| Shadow | true | 背景阴影，随背景淡出 |
| Shadow Opacity (0~1) | 0.5 | 阴影不透明度 |
| Shadow Thickness | 30.0 | 阴影厚度，随整体缩放 |
| Update Cooldown (min) | 15.0 | 最低 5 分钟，网络请求在后台执行 |
| X Rate / Y Rate | 0.8 / 0.1 | 相对屏幕位置，绘制时尽量保持面板在屏幕内 |

- 开启 HUD Blur 且 Background 为 true、Background Opacity 小于 1.0 时，Weather 和 Color 两种背景均在底层应用圆角局部模糊，兼容 Legacy 与 Experimental 后端。模糊跟随晴天背景淡出和鼠标避让；关闭背景或将不透明度设为 1.0 时不应用模糊。

- Components 提供 Province、City、Feels Like、Weather、Weather Icon、Temperature、Humidity、Precipitation (Last Hour)、Air Pressure、Observation Time、Wind Direction、Wind Speed、Visibility、Cloud Cover、Dew Point、AQI、Air Quality。AQI 和 Air Quality 默认不勾选；未匹配或失效时省略这两项，其他缺失字段显示破折号。取消所有字段后隐藏 HUD；可只选择 Weather Icon 显示图标。

- Card 中 Province、City 使用与左上角 Weather 相同的字号，右对齐显示在右上角；同时选择时按“省份 城市”排列，以一个空格分隔，不重复占用下面的详情列表。

- Card 中 AQI 居中显示在天气图标上方，格式为 `AQI  XXX`，字号为左上角天气文字的 70%；不显示图标时仍保留该位置。Air Quality 显示在下方详情表格。Compact 和 Table 的两项均作为普通字段显示。

- Observation Time 使用 `FormatTimeDifference` 显示观测时间距离当前时间的差值。温度、体感温度与露点使用 °C，风速 km/h，能见度 km，气压 hPa，降水量 mm，湿度与云量使用百分比。

- Weather 背景使用稳定的天气配色：晴天暖色、雨天冷色、阴云灰蓝、雪天浅蓝、雾霾沙尘灰褐。曲线和颜色根据城市与天气生成，观测时间更新但天气相同时不重新随机生成。曲线按 Background Moving Speed 缓慢平移：Slow、Medium、Fast 的运动相位速度分别为 0.006、0.03、0.09 弧度/秒，默认 Medium；速度切换时保持当前相位，背景隐藏或选择 Color 时暂停移动。天气变化时，背景以 1000 毫秒交叉淡入淡出，不改变配置的不透明度。Color 模式保持所选颜色。

- 天气数据沿用 WeatherInfo 的数据源、城市与接口设置。自动定位结果有误时，可在 WeatherInfo 中指定城市。
- 天气缓存有效期为一小时；获取失败时继续使用有效缓存，缓存失效且无法获取数据时隐藏 HUD。
- 空气质量每 30 分钟更新。缺少对应城市数据时隐藏 AQI 与 Air Quality，其他天气信息照常显示。
- 开启 Weather Consider AQI 后，晴、阴或多云天气会根据轻度、中度、重度污染显示相应雾霾图标和背景。

- 勾选 Weather Icon 显示天气图标，图标首次使用时自动下载。下载完成前仍可查看天气文字。
- 天气或时段变化时，图标以一秒淡入淡出切换。
- Card、Compact 和 Table 样式会根据背景亮度调整图标明暗，提高辨识度。

- 晴天、多云和阴天可根据昼夜切换图标；晴天还提供日出、日落及晨昏过渡效果。
- 时段优先参考当前城市的日出日落时间，查询失败或城市不受支持时使用默认本地时段。
- 开启 Weather Consider AQI 且存在相应污染数据时，优先使用雾霾图标。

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
