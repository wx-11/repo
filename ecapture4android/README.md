# eCapture 旁观者 · Magisk 模块

把 [eCapture](https://github.com/gojue/ecapture) 的 Android 版封装成「开关式」模块：
模块「操作」按钮点一次开始采集、再点一次停止；WebUI 里配置远程端口与探针；
[eCaptureQ](https://github.com/gojue/ecaptureQ) 通过 WebSocket（Protobuf v2）连接手机，
在电脑上查看解密后的 TLS 明文消息。

- 采集端：eCapture `--stream-listen ws://0.0.0.0:<端口>/`
- 分析端：eCaptureQ Desktop / eCaptureQ Web，添加数据源 `ws://<手机IP>:<端口>/`
- 本模块只打包**采集端**。eCaptureQ 官方没有 Android 产物，请装在电脑上。

## 功能

- **一个按钮启停**：模块卡片「操作」按钮 = `ecapture.sh toggle`
- **远程端口可配置**：WebUI 数字输入框，保存后自动重启采集生效，默认 `28256`
- **监听范围可选**：`0.0.0.0`（局域网直连）或 `127.0.0.1`（配 `adb reverse` 用）
- **探针可选**：`tls`（OpenSSL / BoringSSL）、`gotls`（Go 程序）、`bash`
- **PID 过滤**：只抓指定进程，避免整机流量把 perf buffer 打满
- **状态实时显示**：模块描述显示 `[🟢 监听 28256]` / `[⚪ 已停止]` / `[⚠️ 已退出]`
- **开机自动恢复**：按上次开关状态决定是否拉起
- **日志与排错**：WebUI 展示日志尾部，并把 eBPF / 端口占用 / 找不到 libssl 翻成人话
- **自动更新与打包**：GitHub Actions 每周同步 eCapture 官方 Android 二进制，
  有更新就提交并触发打包；Release 同时发布到可配置的公共分发仓库

## 安装要求

| 项目 | 要求 |
| --- | --- |
| 架构 | `arm64` 或 `x86_64`（eCapture 官方只提供 android-arm64 / android-amd64） |
| 系统 | Android 13+ 建议；上游 Android E2E 以 Android 13 的 Conscrypt/BoringSSL 为基线 |
| 内核 | 支持 eBPF 与 BTF；aarch64 一般要求 5.5+，Android 建议 GKI 5.10+ |
| Root | Magisk ≥ 20.4 / KernelSU / APatch，需能加载模块并执行 root 命令 |
| 客户端 | eCaptureQ Desktop 或 eCaptureQ Web（macOS / Windows / Linux） |

> 内核不支持 eBPF/BTF 时，eCapture 会在加载字节码阶段失败，日志里是
> `operation not permitted` / `failed to load eBPF` / BTF 相关报错，模块本身无法绕过。

## 安装与使用

1. 下载 Release 里的 `ecapture4android-<版本>_<时间>.zip`。
2. 在 Magisk / KernelSU / APatch / MMRL 中安装。
3. 打开模块 WebUI：
   - 确认「远程端口」（默认 `28256`），需要时改「监听范围」；
   - 选择探针（一般用 `TLS`）；
   - 点「开始采集」。
4. 在电脑上打开 eCaptureQ → 右上角「数据源」→「添加数据源」，
   填 WebUI 上显示的地址，例如 `ws://192.168.1.23:28256/`，点「添加并连接」。
5. 在 eCaptureQ 切到「实时」，在手机上产生 TLS 流量，即可看到请求/响应。

也可以直接用命令行：

```sh
# 启停（等价于模块「操作」按钮）
adb shell su -c 'sh /data/adb/modules/ecapture4android/ecapture.sh toggle'
adb shell su -c 'sh /data/adb/modules/ecapture4android/ecapture.sh start'
adb shell su -c 'sh /data/adb/modules/ecapture4android/ecapture.sh stop'
adb shell su -c 'sh /data/adb/modules/ecapture4android/ecapture.sh status'
adb shell su -c 'sh /data/adb/modules/ecapture4android/ecapture.sh url'

# 改端口（WebUI 保存时也是走这条）
adb shell su -c 'sh /data/adb/modules/ecapture4android/ecapture.sh set port 28256'
```

### 仅本机监听 + adb reverse

不想把端口暴露到局域网时：

```sh
# 手机 WebUI 里把「监听范围」改成「仅本机」，或：
adb shell su -c 'sh /data/adb/modules/ecapture4android/ecapture.sh set bind 127.0.0.1'

# 电脑上建立反向端口转发
adb reverse tcp:28256 tcp:28256
```

之后 eCaptureQ 填 `ws://127.0.0.1:28256/`。`adb reverse` 断开后需要重新执行。

## 通过 Cloudflare Tunnel 转发

可以。Cloudflare Tunnel 默认转发 WebSocket，不需要额外开关；公网侧是 HTTPS，
所以 eCaptureQ 填 `wss://` 地址。订阅协议 `ecapture.v2` 会随升级请求一起透传。

### 已有 cfd4magisk / 令牌隧道

在 Cloudflare Zero Trust → Networks → Tunnels → 选中隧道 → Public Hostname 添加：

| 字段 | 值 |
| --- | --- |
| Subdomain / Domain | `ecap.example.com` |
| Service Type | `HTTP` |
| URL | `127.0.0.1:28256` |

模块 WebUI 的「监听范围」改成「仅本机」，eCaptureQ 添加
`wss://ecap.example.com/`。如果 cloudflared 跑在另一台机器上，URL 填手机的局域网地址
（如 `192.168.1.23:28256`），模块保持「局域网」。

### 本机 cloudflared

```yaml
# ~/.cloudflared/config.yml
tunnel: <TUNNEL_UUID>
credentials-file: /root/.cloudflared/<TUNNEL_UUID>.json
ingress:
  - hostname: ecap.example.com
    service: http://127.0.0.1:28256
  - service: http_status:404
```

```sh
cloudflared tunnel route dns <隧道名> ecap.example.com
cloudflared tunnel run <隧道名>
```

临时试用可以直接开 quick tunnel，地址每次启动都会变：

```sh
cloudflared tunnel --url http://127.0.0.1:28256
# 输出 https://xxxx.trycloudflare.com
# eCaptureQ 填 wss://xxxx.trycloudflare.com/
```

### 注意事项

- 地址要带结尾 `/`；模块里改过 `path` 时，eCaptureQ 的完整 URL 必须一致。
- eCaptureQ 会发 `Sec-WebSocket-Protocol: ecapture.v2` 和 `Origin: http://localhost`，
  Cloudflare 正常透传。若模块日志出现 `valid WebSocket Origin is required`，
  说明链路把 `Origin` 去掉了，改用 SSH 隧道。
- eCapture 每 15 秒发一次心跳，低于 Cloudflare 约 100 秒的 WebSocket 空闲超时，
  长连接不会被静默回收。
- 这个端口没有认证。放到公网等于把解密流量交给任何知道地址的人；至少用随机子域，
  并在 Cloudflare 侧加 WAF IP 规则。eCaptureQ 不支持自定义请求头，Access 的
  Service Token 用不上。
- 公网转发会消耗隧道带宽，建议用 PID 过滤只抓目标进程。

## 配置项

配置文件：`/data/adb/modules/ecapture4android/config.conf`（权限 0600）。
WebUI 通过 `ecapture.sh set <key> <value>` 修改，带严格校验；也可以手动编辑后重启采集。

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `port` | `28256` | WebSocket 监听端口，1–65535 |
| `bind` | `0.0.0.0` | `0.0.0.0` 局域网可连；`127.0.0.1` 仅本机 |
| `path` | `/` | 订阅路径，eCaptureQ 填的 URL 必须完全一致 |
| `probe` | `tls` | `tls` / `gotls` / `bash` |
| `pid` | `0` | 只抓指定 PID，`0` 为全部 |
| `uid` | `0` | 只抓指定 UID，`0` 为全部 |
| `libssl` | 空 | 手动指定 BoringSSL 路径；空则自动找 conscrypt |
| `ssl_version` | 空 | 如 `boringssl_a_14`；空则按系统版本推断（13–17） |
| `elfpath` | 空 | `gotls` 探针必填，目标 Go ELF 的绝对路径 |

实际启动命令（`tls` 探针）：

```sh
ecapture tls \
  --libssl /apex/com.android.conscrypt/lib64/libssl.so \
  --ssl_version boringssl_a_14 \
  --model text --text-source hook \
  --stream-listen ws://0.0.0.0:28256/
```

`--text-source hook` 直接读 TLS 函数调用的明文，是 Android 上最稳的模式；
`pcapng` 文本源依赖 libpcap，Android 产物不保证可用。

## 数据目录

所有数据都在模块目录内，不使用 `/sdcard`。升级时 Magisk 会整体替换模块目录，
`customize.sh` 会把 `config.conf` 与 `state` 搬到新目录。

| 路径 | 内容 | 升级保留 |
| --- | --- | --- |
| `config.conf` | 用户配置 | ✅ |
| `state` | `enabled` / `disabled` | ✅ |
| `run/ecapture.pid` | 进程号 | ❌ |
| `logs/ecapture.log` | 运行日志 + 捕获的文本事件 | ❌ |
| `logs/service.log` | 开机启动日志 | ❌ |

> `ecapture.log` 会包含解密后的明文和运行日志。不要把整份日志直接发到公开渠道；
> 分享前先脱敏。日志在每次启动时清空，运行期间不自动切割。

## 模块结构

| 文件 | 职责 |
| --- | --- |
| `ecapture.sh` | 全部业务逻辑：读配置、拼参数、启停、端口检测、状态与描述 |
| `action.sh` | 「操作」按钮入口，委托 `ecapture.sh toggle` |
| `service.sh` | 等 `sys.boot_completed=1`，按 `state` 恢复 |
| `customize.sh` | 按架构安装二进制、迁移用户数据、创建默认配置 |
| `uninstall.sh` | 卸载时停止进程并清理运行目录 |
| `webroot/index.html` | 单文件 WebUI，不起服务、不加载外部资源 |
| `binary/` | eCapture 官方 Android 二进制，由同步工作流维护 |

## 构建与发布

### 本地打包

```sh
# 先把两个官方二进制放到 binary/
#   binary/ecapture-android-arm64
#   binary/ecapture-android-amd64
./build.sh
# 产物: dist/ecapture4android-<版本>_<北京时间>.zip
```

`build.sh` 会：

- 校验源码与二进制；
- 把 `versionCode` 改成当前北京时间 `yyMMddHHmm`，保证每次构建都能被模块管理器检测到；
- 按更新渠道向包内 `module.prop` 注入 `updateJson`；
- 不把 `config.conf` / `state` 打进包。

### 自动更新（设备端）

模块使用 Magisk / KernelSU / APatch 通用的 `updateJson`：管理器读取远端清单里的
`versionCode`，比本地大就提示更新。按仓库情况自动选择渠道：

| 仓库情况 | 更新渠道 | 需要配置 |
| --- | --- | --- |
| 公开仓库（推荐） | 本仓库 `gh-pages` 分支，`<模块-id>/update.json` + 固定名 ZIP | 无 |
| 另有公共分发仓库 | `PUBLIC_REPO` 的 `<模块-id>/update.json` | `PUBLIC_REPO`、可选 `PUBLIC_REPO_TOKEN` |
| 想用自建镜像 | 直接注入你给的清单地址 | Variable `UPDATE_JSON_URL` |
| 私有仓库且未配置上面两项 | 不注入，手动下载安装 | 无 |

公开仓库时，`release.yml` 每次构建都会：

1. 生成 `<模块-id>/update.json`，`zipUrl` 指向固定文件名 `<模块-id>.zip`；
2. 用一次性的 `gh-pages` 分支提交并 force push（只放分发产物，不保留历史）；
3. 打包时把 `updateJson` 注入 ZIP 内的 `module.prop`。

### 需要填写的 Actions 配置

全部在仓库 `Settings → Secrets and variables → Actions` 里设置。名称区分
Variable 与 Secret 两个标签页，不能填反。

| 名称 | 类型 | 何时需要 | 填什么 |
| --- | --- | --- | --- |
| `PUBLIC_REPO` | Variable | 使用独立分发仓库时 | `owner/repo`，不要带 `https://` |
| `PUBLIC_REPO_BRANCH` | Variable | 可选 | 分发仓库分支，默认 `main` |
| `PUBLIC_REPO_TOKEN` | Secret | 配了 `PUBLIC_REPO` 时必填 | 细粒度 PAT，对该分发仓库有 `Contents: Read and write` |
| `UPDATE_JSON_URL` | Variable | 使用自建镜像时 | 完整 `update.json` URL |
| `GITHUB_TOKEN` | 自动 Secret | 永远不需要手动创建 | GitHub 每次运行自动注入 |

用 `gh` 设置：

```sh
# 独立分发仓库（可选）
gh variable set PUBLIC_REPO --body "owner/repo"
gh variable set PUBLIC_REPO_BRANCH --body "main"
gh secret set PUBLIC_REPO_TOKEN        # 粘贴 github_pat_... 后回车

# 自建更新镜像（可选）
gh variable set UPDATE_JSON_URL --body "https://mirror.example.com/ecapture4android/update.json"

# 查看
gh variable list
gh secret list
```

公开仓库走默认 `gh-pages` 渠道时，以上一个都不用填，只需要 workflow 有
`contents: write` 权限。

设备端在模块管理器里点「检查更新」即可。`sync-binaries.yml` 只有在上游
eCapture 真的发新正式版时才提交并派发打包；`release.yml` 每次构建都会换新的
`versionCode`，所以只改脚本也能被检测到。

> `updateJson` 使用 `raw.githubusercontent.com`。网络不可达时可以设置
> Variable `UPDATE_JSON_URL` 指向自己的镜像清单，打包时会直接注入该地址；
> 这个地址对应的 `update.json` 与 ZIP 需要你自己同步发布。

### GitHub Actions

| 工作流 | 触发 | 作用 |
| --- | --- | --- |
| `sync-binaries.yml` | 每周一 UTC 00:00 / 手动 / 自身改动 | 查 `gojue/ecapture` 最新正式版，下载 Android 二进制，更新 `version`，提交并派发打包 |
| `release.yml` | push `main` / `repository_dispatch` / 手动 | 调 `build.sh` 打包，创建 Release，并按渠道发布更新清单 |

跨仓库发布相关配置：

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `PUBLIC_REPO` | Variable | 否 | 公共分发仓库，如 `wx-11/repo` |
| `PUBLIC_REPO_BRANCH` | Variable | 否 | 公共仓库分支，默认 `main` |
| `PUBLIC_REPO_TOKEN` | Secret | 配置了 `PUBLIC_REPO` 时必填 | 对该仓库有 Contents: Read and write 的 PAT |
| `UPDATE_JSON_URL` | Variable | 否 | 自定义更新清单地址，优先级最高 |

分发路径按模块 ID 隔离：`<模块-id>/update.json`、`<模块-id>/<模块-id>.zip`、
`<模块-id>/README.md`。这个路径一旦随包发出去就不能再改。

`repository_dispatch` 是 `GITHUB_TOKEN` 能触发其它 workflow 的少数例外，
所以同步工作流不需要 PAT；跨仓库发布仍然必须用 PAT。

## 故障排查

| 现象 | 排查 |
| --- | --- |
| 状态「已退出」 | 看 WebUI 日志；多为内核不支持 eBPF/BTF，或端口被占用 |
| 端口未监听 | 进程在但加载慢；超过几秒仍如此，看日志里探针初始化报错 |
| 找不到 BoringSSL | 确认 `/apex/com.android.conscrypt/lib64/libssl.so` 存在；旧系统可手动填 `libssl` |
| eCaptureQ 连不上 | 确认手机与电脑同网段、端口未被防火墙拦；或改用 `127.0.0.1` + `adb reverse` |
| 连上但没记录 | eCaptureQ 切到「实时」；确认探针类型与目标进程匹配（TLS / GoTLS / Bash） |
| 抓不到 Go 程序 | 用 `gotls` 并填写目标进程的 ELF 绝对路径 |
| 重启后没恢复 | `cat /data/adb/modules/ecapture4android/state` 应为 `enabled` |

## 安全说明

- `--stream-listen` 只提供 WebSocket，没有 TLS，也没有应用层认证。
  默认绑定 `0.0.0.0` 是为了让电脑上的 eCaptureQ 直连；只应在可信局域网使用。
- 不要把端口映射到公网。需要远程时优先 `127.0.0.1` + SSH / adb 隧道。
- 采集内容可能包含令牌、Cookie、个人信息；日志与 eCaptureQ 导出文件都要按敏感数据处理。

## 许可

模块脚本可自由修改与再分发；`binary/` 内的 eCapture 二进制来自
[gojue/ecapture](https://github.com/gojue/ecapture)，遵循 Apache-2.0。
`magisk-module-LICENSE-GNU` 为 Magisk 模块模板附带的 GPL 文本。
