# AutoStart
开机自启
分类：Combat
描述：通过注册表、登录计划任务或自动启动服务启动本客户端。

## 需求
- 安全级别：常规模块
- 权限需求：Registry 无；Scheduled Task、Service 需要管理员
- 驱动依赖：否
- 联网需求：否
- 开发状态：稳定/常规
- 版本属性：普通可用

## 介绍
- AutoStart（开机自启）支持注册表、计划任务、服务三种方式，并会定期检测登记状态，同步模块开关与方法显示。Registry 适合普通自启；希望登录后尽早启动时可选 Scheduled Task；Service 可在登录前就绪，等待登记用户登录后启动界面。

## 配置项
- Async（异步）
  - 类型：布尔；默认：true
  - 说明：异步执行开关操作，减少界面阻塞；重复触发时等待当前操作完成。
- Check Cooldown (ms)（检查冷却 (毫秒)）
  - 类型：数值；默认：30000L
  - 说明：自动检测系统自启动状态的周期。模块会按该周期同步显示真实启用状态。
- Method（方法）
  - 类型：枚举；默认："Registry"
  - 说明：自启动实现方式：注册表、服务或计划任务。模块会自动探测系统中真实生效的方式并回写到此项。
  - 可选：Registry（注册表）；Service（服务）；Scheduled Task（计划任务）
- Registry Value Name（注册表值名称）
  - 类型：文本；默认："JackalClient"
  - 说明：注册表自启动值名称（`HKCU\\...\\Run`）。改名会影响旧项识别与清理。
- Registry View（注册表视图）
  - 类型：枚举；默认："Native"
  - 说明：写入注册表启动项所用视图；检测及删除会检查各视图。
  - 可选：Native（原生）；32-bit（32 位）；64-bit（64 位）
- Service Description（服务描述）
  - 类型：文本；默认："Jackal Client Auto Start Service"
  - 说明：服务模式下的服务描述文本，仅在 `Method=Service` 时生效。
- Service Display Name（服务显示名称）
  - 类型：文本；默认："Jackal Client Service"
  - 说明：服务模式下显示名称，仅在服务方式生效。
- Service Stopping Timeout (s)（停止服务的超时时间 (秒)）
  - 类型：数值；默认：10
  - 说明：关闭服务时的最长等待时间。超时会报错并中止当前操作。
- Scheduled Task Name（计划任务名称）
  - 类型：文本；默认："JackalClient"
  - 说明：计划任务方式下的任务名称。名称变更会影响后续检测/删除旧任务。
- Extra Arguments（额外参数）
  - 类型：文本；默认：""
  - 说明：追加到自启动命令行的参数。建议只填稳定、可长期使用的参数。

## 历史更新
- 修复服务方式开机后无法启动及中文、空格路径启动失败；计划任务支持电池供电下启动与持续运行，改善状态误报及重复操作。
- 43. 将 AutoStart 开机自启默认项改为 Registry.
- 6. 添加模块 AutoStart，开机自启。

## 备注
- Registry 在当前用户登录后由 Windows 安排执行，可能受到“启动应用”开关或系统延迟影响。Scheduled Task 使用当前用户的零延迟登录触发，允许电池供电下运行。Service 以非延迟自动服务等待登记用户登录，界面使用该用户的权限。

- 更新后建议先关闭旧方式，再重新启用所需方式，让新的任务设置及服务用户绑定生效。三种登记分别管理，切换前应先关闭旧方式，避免重复启动。服务模式需要保护程序及依赖目录的写入权限；推荐部署到受保护的安装目录。

- 服务可以在登录前运行，桌面界面需要用户登录。启动项触发后，客户端仍需加载配置、在线数据和图形资源，系统负载及网络情况会影响显示时间。

## 相关命令
- /autostart
- 切换该模块。

- /autostart check
- 检查注册表启动项、已启用的计划任务及自动启动服务；注册表项还需结合 Windows“启动应用”开关判断。

- /autostart enable [method]
- /autostart add [method]
- 开启指定方式的开机自启，method 为 Registry、"Scheduled Task" 或 Service；省略时使用模块所选方式。Registry 无需管理员权限，另两种方式需要管理员。再次启用可更新现有启动项。

- /autostart disable [method]
- /autostart remove [method]
- 关闭指定方式的开机自启，method 同上。Registry 无需管理员权限，另两种方式需要管理员。不同方式分别管理。

## 相关模块
无

## 相关资料
无
