# 本机网络与 SSH 命令参考

以下命令作用于**本机 `hivescaled` 守护进程 / 本地网络栈**（走本地 socket 或控制面本地封装），与 `net`/`acl` 等云端管理命令不同。除 `status`/`ip` 等只读命令外，修改本机网络配置前同样建议先向用户说明影响（例如改出口节点会改变本机全部上网出口、改 `accept-routes` 可能改变内网路由走向）。

## 连接与状态

| 命令 | 说明 |
|---|---|
| `hivescale status [--active] [--json]` | 本机与对等节点连接状态、在线情况、Tailscale/HiveScale IP |
| `hivescale ip [-1] [-4] [-6] [节点名或IP]` | 查询 IP 地址（`-4` IPv4，`-6` IPv6，`-1` 只输出一个） |
| `hivescale ping [-c 次数] [--timeout 5s] [--until-direct] <主机名或IP>` | 测试到对端连通性（默认先发 DERP/中继，打通直连后停止） |
| `hivescale netcheck [--format=json]` | 检查 NAT 类型、UDP/DERP 中继延迟等网络环境诊断 |
| `hivescale whois <IP或节点ID>` | 根据 IP/ID 查对端节点归属信息 |
| `hivescale nc <主机> <端口>` | 测试 TCP 端口连通性 |
| `hivescale dns status [--all]` / `hivescale dns query <域名> [a\|aaaa\|cname\|mx\|ns\|ptr\|srv\|txt]` | 本机 DNS 转发器状态与解析测试 |

诊断连通性推荐顺序：`hivescale status --json`（本机是否 Running）→ `hivescale ping -c 3 <对端>`（隧道是否通）→ `hivescale netcheck`（直连打洞/UDP 是否受限）→ `hivescale nc <对端> <端口>`（业务端口/ACL 是否放行）。

## 入网、配置与断开（up / set / down / logout）

```bash
# 入网（设备授权码来自控制台或 hivescale key create）
hivescale up --auth-key='<授权码>' [--hostname <名称>] [--accept-routes] [--accept-dns]
hivescale up --advertise-routes=192.168.1.0/24        # 本机宣告子网路由（需控制面启用后生效）
hivescale up --advertise-exit-node                    # 本机宣告为互联网出口节点（需控制面启用）

# 修改已入网节点的偏好（不必重新 up 全部参数）
hivescale set --accept-routes=true --accept-dns=true
hivescale set --exit-node=<出口节点IP> --exit-node-allow-lan-access=true
hivescale set --exit-node=                            # 取消使用出口节点
hivescale set --ssh=true                              # 允许通过 HiveScale 网络 SSH 到本机
hivescale set --advertise-routes=192.168.1.0/24

# 断开连接但保留节点授权（hivescale up 可恢复）
hivescale down
```

常用参数说明与注意：
- `--auth-key`：机密凭证，不要写进公开日志或回显；生产环境由用户/CI 安全注入。若交互式 `hivescale up` 输出浏览器认证链接，把链接交给用户本人打开登录，AI 不代替扫码/登录。
- `--accept-routes`：Linux 下开启后若网络内子网路由覆盖当前真实内网网段，可能改变访问路径（文档注明可能导致当前真实 IP 不可达）。开启前提醒用户。
- `--advertise-routes` / `--advertise-exit-node`：本机只是**宣告/申请**，还需要管理员在控制面批准（`hivescale route enable` / `route exit-node-status` 或客户端开关）才生效；接收方还需 `--accept-routes`。
- `hivescale logout`：**会把本机节点注销下线**（吊销本机入网 key），属于破坏性操作。只想断开临时连接用 `hivescale down`；只想清除管理面 token 缓存用 `hivescale login --forget`。

## 出口节点 exit-node

```bash
hivescale exit-node list                 # 列出可用出口节点
hivescale exit-node suggest              # 推荐当前最优出口节点
hivescale set --exit-node=<IP>           # 设置本机使用某出口节点（跨平台通用方式）
hivescale set --exit-node=               # 断开出口节点
```

`exit-node connect/disconnect` 子命令需要 WIP 特性开关，日常使用优先 `hivescale set --exit-node=...`。设置出口节点会接管本机公网流量，执行前征得用户同意。

## SSH 远程登录与远程命令

### `hivescale ssh` 包装器

`hivescale ssh` 是对系统 `ssh` 的包装：
- 自动用 MagicDNS 解析目标主机名（即使 `--accept-dns=false`）；
- 在 userspace-networking 模式下通过 `hivescaled` 建立代理连接；
- 根据控制面下发的节点 SSH 主机密钥自动校验 `known_hosts`（防伪造）。

语法与参数位置（**容易踩坑**）：

```bash
hivescale ssh [user@]<host> [args...]

# 正确：第一个参数就是目标（[user@]<host>），远程命令或 OpenSSH 选项写在它之后
hivescale ssh root@pc-aaa
hivescale ssh user@office-pc ls -la /var/log
hivescale ssh user@office-pc 'systemctl status nginx && df -h'

# 如需 OpenSSH 原生选项（如 BatchMode=yes 禁止交互卡住），放在 host 之后
hivescale ssh user@office-pc -o BatchMode=yes -o ConnectTimeout=10 -- ls -la
```

- **不要在 host 前加 `-p`、`-i`、`-o` 等 ssh 参数**：`hivescale ssh` 把 `args[0]` 当作 `[user@]<host>` 解析（按 `@` 拆分用户和主机），放前面会被当成主机名导致报错。
- 在非交互工具里跑远程命令，加 `-o BatchMode=yes` 和超时参数可避免卡在密码输入提示上；若因此认证失败，说明目标机需要交互密码或密钥未就绪，如实告诉用户，不要代填。
- 端口非默认 22 时，直连系统 `ssh -p <端口> user@<HiveScale-IP>` 更直观（`hivescale ssh` 会追加自己的参数，不推荐在其后覆盖复杂选项）。
- macOS App Store / TestFlight 沙盒版不提供 `hivescale ssh` 子命令，直接改用系统 `ssh`/`scp` 加 HiveScale IP。

### 直连系统 `ssh` / `scp`（同样推荐）

已接入 HiveScale 的机器之间，可以直接用 HiveScale 内网 IP（`100.x.x.x`）或 MagicDNS 名使用标准 OpenSSH：

```bash
ssh -o ConnectTimeout=10 user@100.64.0.12 'hostname'
scp ./build.zip user@100.64.0.12:/tmp/
scp -r user@100.64.0.12:/var/log/myapp ./logs/
```

前提：本机已 `up`（OS 路由或 userspace 代理可达）、目标机运行 sshd 且允许对应用户登录、网络 ACL 允许访问对端 22 端口。找不到 sshd 或没有 SSH 账号时，改用 Taildrop（`file cp/get`）传输文件。

### 受控资产的网关 SSH（`device` 系列）

对于通过 `hivescale device import` 导入并由 watchdog 托管的服务器（可能有防火墙/NAT，不直接暴露 22）：
1. `hivescale device ssh-ticket --id <资产ID> --json <netCode>` 获取短时效网关 SSH 票据（输出含网关连接地址与 ticket）。
2. 按票据返回的连接方式使用 SSH 客户端连接（将票据作为凭证/参数传给网关），**不要**把网关票据写进公开日志。
3. 首次配置管理通道时的标准顺序：`device fingerprint` 探测指纹 → **与用户带外核对指纹** → `device management` 保存认证 → 再连接或 `device install` 安装 watchdog。

## WOL 局域网开机 `wol`

远程唤醒已休眠/关机的同局域网设备（需要网络内有在线的 WOL 发送端机器处于开机状态）：

```bash
hivescale wol readiness <目标> [--net <netCode>]                 # 检查目标与唤醒链路是否就绪（只读，先跑这个）
hivescale wol wake <目标> [--net <netCode>]                     # 唤醒目标设备
hivescale wol config <目标> --show [--net <netCode>]            # 查看目标 WOL 配置与就绪状态
hivescale wol config <目标> --enable --mac <MAC> [--net <netCode>]  # 为目标启用 WOL 并记录 MAC
hivescale wol sender [--net <netCode>] --status                # 查看本机作为发送端的就绪状态
```

`wol wake` 会改变远端物理机器电源状态，执行前确认目标无误。若提示需要 API 认证，设置 `HIVESCALE_API_TOKEN`（或先 `auth sync`）。

## 远程访问配置 `remote-access` 与客户端自更新 `update`

- `hivescale remote-access`：查看本机远程访问（SSH/RDP）状态；`hivescale remote-access --allow-remote=true` 允许同账号设备远程配置本机（开启远程配置能力属于安全相关变更，先征得用户同意）。
- `hivescale update --dry-run`：客户端自更新演练（只读预检，更新前可先跑这个）；实际执行 `hivescale update` 会替换客户端版本并可能重启服务，必须经用户同意。

## 其他网络辅助命令

- `hivescale advertise --services=<服务>`：本机声明为服务目的地（配合服务发现场景）。
- `hivescale web --listen=127.0.0.1:8088`：启动本机 Web 管理界面（默认只监听回环地址；不要建议绑定 `0.0.0.0` 暴露到不可信网络）。
- `hivescale syspolicy list [--json]`：查看本机 `hivescaled` 当前生效的 MDM / 系统策略快照（默认 `Device` scope），纯本地只读，走本机 LocalAPI，不需要控制面连通。表格模式的 `Origin` 列标识设置来自哪个策略源（MDM、策略文件或环境变量等），`Error` 列显示解析错误；`--json` 输出 `Snapshot` JSON（含 `Summary` 与策略项），适合做脚本解析。用于排查“某项客户端设置被本机策略强制或不生效”。
- `hivescale syspolicy reload [--json]`：强制从本机策略源重新读取并合并设置、刷新本机生效快照后打印。只刷新本地策略缓存，不改控制面策略、不重启 daemon。注意它与 `drive` 不同——`syspolicy` 支持 `--json`，但不接受任何位置参数（多传参数会报 `usage:` 错误）。非 root 用户若返回 `policy access denied` / 权限不足，按 CLI 提示加 `sudo` 运行，不要尝试绕过权限。
