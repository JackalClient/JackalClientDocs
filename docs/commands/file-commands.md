# 文件命令

> 本页由 `test/COMMANDS.txt` 自动拆分生成。

## 音视频处理与音乐转换

`/ffmpeg [arguments...]`、`/ffprobe [arguments...]`、`/ffplay [arguments...]` 使用 [FFmpeg 模块](../modules/FFmpeg.md)配置的程序路径。可以填写本机程序，或安装 ffmpeg 扩展后自动填充。参数原样传递，路径含空格时加双引号。

```text
/ffmpeg -i "D:\Music\input.wav" "D:\Music\output.mp3"
/ffprobe -show_format -show_streams "D:\Music\input.mp3"
/ffplay "D:\Music\input.mp3"
```

安装并启用对应扩展后，可运行：

```text
/ncmdump "D:\Music\song.ncm"
/ncmdump -d "D:\Music" -r
/qmcdump "D:\Music\song.qmcflac" "D:\Music\song.flac"
/kgm-decoder -k "D:\Music\song.kgm"
/kgmdecoder -r -k "D:\Music"
```

qmcdump 支持旧版 qmcflac、qmc0、qmc3；省略输出路径时写入输入所在目录，目录模式不递归，保留已有输出文件。kgm-decoder 的 `-k` 保留源文件，使用前请先备份源文件。更多 ncmdump、kgm-decoder 参数可通过各自的 `--help` 查看。

## 枚举当前目录文件（`/ls`）

```bash
/ls
```

::: details 点击查看说明
枚举当前目录文件。
:::

## 同步解释执行一个客户端批处理文件(（`/interpret <path...>`）

```bash
/interpret <path...>
```

::: details 点击查看说明
同步解释执行一个客户端批处理文件(.jbat)或者宏文件(.jm)。
:::

## 异步解释执行一个客户端批处理文件(（`/perform &lt;path...&gt;`）

```bash
/perform <path...>
```

::: details 点击查看说明
异步解释执行一个客户端批处理文件(.jbat)或者宏文件(.jm)。
:::

## 输出当前工作目录（`/pwd`）

```bash
/pwd
```

::: details 点击查看说明
输出当前工作目录。
:::

## 切换当前工作目录（`/cd [path...]`）

```bash
/cd [path...]
/chdir [path...]
```

::: details 点击查看说明
切换当前工作目录。注意，不需要指定/d参数，如果有会自动去除。后面的路径可以不加双引号。支持 `/cd D:` 这类盘符写法，会切换到对应盘符根目录。如果要切换到上一个目录，可以使用 /chdir .. 命令。/chdir 命令成功执行后，会输出当前工作目录，而 /cd 不会。
:::

## 删除文件或目录（`/rm &lt;path...&gt;`）

```bash
/rm <path...>
/remove <path...>
/rmcom <path...>
/removecom <path...>
```

::: details 点击查看说明
删除文件或目录。后两个使用COM接口（支持撤销）。前两者如果目标为文件夹，则必须保证文件夹为空。
:::

## 十六进制查看指定文件（`/hexviewfile &lt;filepath...&gt;`）

```bash
/hexviewfile <filepath...>
```

::: details 点击查看说明
十六进制查看指定文件。
:::

## 十六进制查看进程并输出到文件（`/hexviewproc <pid/hprocess/hwnd>`）

```bash
/hexviewproc <pid/hprocess/hwnd>
```

::: details 点击查看说明
十六进制查看进程并输出到文件。
:::

## 清空客户端崩溃转储文件 (crashlog\*（`/cleardumps`）

```bash
/cleardumps
/clearcrashlogs
```

::: details 点击查看说明
清空客户端崩溃转储文件 (crashlog\*.dmp)
:::

## 根据文件内容辨别文件类型，较为基础，只能判断一小…（`/file &lt;path...&gt;`）

```bash
/file <path...>
```

::: details 点击查看说明
根据文件内容辨别文件类型，较为基础，只能判断一小部分类型。
:::

## 查看和管理 NTFS 备用数据流（`/ads <subcommand...>`）

> 此命令仅专业版可用。ADS 删除不会删除宿主文件，但被删除的数据流不能进入回收站。

```bash
/ads list <host-path> [--json]
/ads info <host-path> <stream-name> [--json]
/ads read <host-path> <stream-name> [--text|--hex] [--max-bytes <n>]
/ads create <host-path> <stream-name>
/ads import <host-path> <stream-name> <source-file> [--overwrite]
/ads export <host-path> <stream-name> <destination-file> [--overwrite]
/ads copy <source-host> <source-stream> <destination-host> <destination-stream> [--overwrite]
/ads rename <host-path> <old-stream-name> <new-stream-name> [--overwrite]
/ads delete <host-path> <stream-name> --yes
```

::: details 点击查看说明
列出、查看和管理文件或目录的 NTFS 命名 `$DATA` 流。路径或流名包含空格时需要使用英文双引号。`read` 默认使用十六进制并最多读取 64 KiB，可通过 `--text` 切换为安全文本预览；预览硬上限为 1 MiB。导入、导出、复制和重命名覆盖现有目标时必须显式使用 `--overwrite`，永久删除必须显式使用 `--yes`。
:::

## Codex 信息管理（`/codex <args...>`）

```bash
/codex
/codex config
/codex skills
/codex new [params...]
/codex terminate all
/codex sessions
/codex files
/codex running
/codex help
```

::: details 点击查看说明
查看本机 Codex 配置与状态信息。默认 Dashboard 会汇总 Codex 根目录、版本、模型、Provider、推理强度、沙盒、Skills 和 Sessions 数量；`config` 会读取 `C:\Users\WormWaker\.codex\config.toml` 与 `auth.json` 并彩色显示关键配置；`skills` 枚举 `.codex\skills` 与 `.codex\vendor_imports\skills` 中包含 `SKILL.md` 的技能目录，并将较长说明作为单独行显示；`new` 会创建新的 Codex CLI 窗口并把参数追加给 `codex`；`terminate all` 会结束所有 `codex.exe` 及相关子进程并输出详细反馈；`sessions` 显示会话数量、最近会话和 60 字符 Prompt 预览；`files` 列出常用 Codex 本地文件及大小；`running` 输出当前 Codex 进程树。若参数没有命中内置子命令，会预览将要执行的 `codex` 命令行，按 Enter 确认执行，按 Esc 取消。若客户端开启 PrivacyProtect，API Key、Token、Secret、Auth 等敏感值会自动隐藏为星号。
:::
## 快捷方式工具（`/link create <path> [dest=desktop]`）

```bash
/link create <path> [dest=desktop]
/link info <path>
/link stats [dir=desktop]
```

::: details 点击查看说明
创建、解析与统计 Windows 快捷方式。`create` 默认创建到桌面，`dest` 可为目录或完整 `.lnk` 路径；`info` 彩色输出目标、参数、工作目录、图标与有效状态；`stats` 统计目录中的 `.lnk` 与 `.url` 快捷方式有效率、目标路径占比、目标文件类型占比和 URL 协议占比（如 https、steam 等）。路径参数支持双引号和空格，统计目录支持反斜线结尾。
:::

## 通过 Everything 软件搜索指定的文件（`/findfile &lt;keywords...&gt;`）

```bash
/findfile <keywords...>
/findfileb <keywords...>
```

::: details 点击查看说明
通过 Everything 软件搜索指定的文件。 /findfileb 命令只显示文件名， /findfile 显示文件名和绝对路径。
:::

## 切换 Everything 模块（`/everything`）

```bash
/everything
```

::: details 点击查看说明
切换 Everything 模块。
:::

## 查看 Everything 状态（进程、版本、请…（`/everything status`）

```bash
/everything status
```

::: details 点击查看说明
【PRO】查看 Everything 状态（进程、版本、请求参数等）。
:::

## 启动 Everything（`/everything start`）

```bash
/everything start
```

::: details 点击查看说明
【PRO】启动 Everything.exe 并初始化接口。
:::

## 关闭 Everything 并清理接口（`/everything exit`）

```bash
/everything exit
```

::: details 点击查看说明
【PRO】关闭 Everything 并清理接口。
:::

## 通过 findfile 搜索指定文件（`/everything search &lt;keywords...&gt;`）

```bash
/everything search <keywords...>
```

::: details 点击查看说明
【PRO】通过 /findfile 搜索指定文件。
:::

## 重置 Everything 搜索状态（`/everything reset`）

```bash
/everything reset
```

::: details 点击查看说明
【PRO】重置 Everything 搜索状态。
:::

## 请求 Everything 重新建立索引数据库（`/everything rebuild`）

```bash
/everything rebuild
```

::: details 点击查看说明
【PRO】请求 Everything 重新建立索引数据库。
:::

## 请求 Everything 更新文件夹索引（`/everything update`）

```bash
/everything update
```

::: details 点击查看说明
【PRO】请求 Everything 更新文件夹索引。
:::

## 保存 Everything 数据库（`/everything savedb`）

```bash
/everything savedb
```

::: details 点击查看说明
【PRO】保存 Everything 数据库。
:::

## 保存 Everything 运行历史（`/everything savehistory`）

```bash
/everything savehistory
```

::: details 点击查看说明
【PRO】保存 Everything 运行历史。
:::

## 清空 Everything 运行历史（`/everything clearhistory`）

```bash
/everything clearhistory
```

::: details 点击查看说明
【PRO】清空 Everything 运行历史。
:::

## 查看或设置匹配路径（Match Path）（`/everything matchpath [on/off]`）

```bash
/everything matchpath [on/off]
```

::: details 点击查看说明
【PRO】查看或设置匹配路径（Match Path）。
:::

## 查看或设置大小写匹配（Match Case）（`/everything matchcase [on/off]`）

```bash
/everything matchcase [on/off]
```

::: details 点击查看说明
【PRO】查看或设置大小写匹配（Match Case）。
:::

## 查看或设置全词匹配（Whole Word）（`/everything wholeword [on/off]`）

```bash
/everything wholeword [on/off]
```

::: details 点击查看说明
【PRO】查看或设置全词匹配（Whole Word）。
:::

## 查看或设置正则匹配（Regex）（`/everything regex [on/off]`）

```bash
/everything regex [on/off]
```

::: details 点击查看说明
【PRO】查看或设置正则匹配（Regex）。
:::

## 查看或设置最大返回数量（`/everything max [number]`）

```bash
/everything max [number]
```

::: details 点击查看说明
【PRO】查看或设置最大返回数量。
:::

## 查看或设置结果偏移（`/everything offset [number]`）

```bash
/everything offset [number]
```

::: details 点击查看说明
【PRO】查看或设置结果偏移。
:::

## 查看或设置排序方式（`/everything sort [type]`）

```bash
/everything sort [type]
```

::: details 点击查看说明
【PRO】查看或设置排序方式。示例：name-asc、name-desc、size-asc、size-desc。
:::

## 查看或设置请求字段（`/everything request [default/all/flags...]`）

```bash
/everything request [default/all/flags...]
```

::: details 点击查看说明
【PRO】查看或设置请求字段。可选：name path full ext size created modified accessed attributes filelist runcount rundate recent hname hpath hfull
:::

## 加载指定位置的DLL（`/load &lt;dllpath...&gt;`）

```bash
/load <dllpath...>
```

::: details 点击查看说明
加载指定位置的DLL。
:::

## 卸载已加载的DLL（`/unload &lt;dllname&gt;`）

```bash
/unload <dllname>
```

::: details 点击查看说明
卸载已加载的DLL。
:::
