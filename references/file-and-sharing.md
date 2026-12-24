# 文件传输与共享

HiveScale 有四种互补的文件/目录/服务共享方式，按场景选择：

| 方式 | 适用场景 | 前提 | 文件落点 / 访问方式 |
|---|---|---|---|
| **Taildrop**（`file cp/get`） | 点对点推送文件、批量分发安装包/日志 | 两端在线、ACL 允许 Taildrop，无需 sshd | 进入对端 **Taildrop 收件箱**，由接收方 `file get` 或客户端取出 |
| **SSH / SCP**（`ssh` 或系统 `scp`） | 直接写入目标机指定路径、拉取远端文件 | 目标机运行 sshd、ACL 放行 22、有 SSH 登录权限 | **直接写入目标文件系统路径** |
| **`serve`** | 共享本地目录（只读浏览/下载）或本地 HTTP/TCP 服务给网络内成员 | 本机已入网；macOS 沙盒版不支持路径共享 | 生成 `https://<本机MagicDNS>/` 内网链接 |
| **`drive`**（ALPHA） | 持续共享一个可读写目录（WebDAV） | 需配置 `nodeAttrs` 与 ACL grants | WebDAV：`http://100.100.100.100:8080/<网络>/<机器>/<共享名>` |

公网用户（不在 HiveScale 网络内）需要访问时，只有在用户**明确同意暴露到公网**后才使用 `funnel` 或 `nat port` 端口映射。

---

## 1. Taildrop 文件收发（`file cp` / `file get`）

### 发送：`file cp`

```bash
hivescale file cp --targets                            # 列出可接收文件的节点
hivescale file cp ./report.pdf office-pc:               # 目标必须以英文冒号结尾（节点名或 IP 均可）
hivescale file cp a.log b.log 100.64.0.12:              # 一次发多个文件
hivescale file cp --name custom.cfg ./local.cfg pc-a:   # 重命名后发送（仅单文件有效；也可用于 stdin "-"）
cat ./local.cfg | hivescale file cp --name out.cfg pc-a:
```

注意：
- `file cp` 只负责把文件送进对端收件箱，**不会自动落到对端的某个指定目录**。发送后提醒用户/对端接收，或在接收端执行 `file get`。
- 不支持直接发目录；要传目录先打包（如 `tar -czf backup.tar.gz -C /parent dir`）再发压缩包。
- 发送参数：`--targets`、`--name`、`--verbose`。flags 写在文件路径之前。

### 接收：`file get`

```bash
mkdir -p ~/Downloads/hs
hivescale file get --conflict=rename ~/Downloads/hs          # 默认 --conflict=skip；rename 自动加序号不覆盖
hivescale file get --wait --conflict=skip ~/Downloads/hs     # 收件箱为空时阻塞等待文件到达
hivescale file get --loop --conflict=rename ~/Downloads/hs   # 持续循环接收（长驻进程，放后台并记录 PID）
```

`--conflict` 三种取值：
- `skip`（默认）：跳过同名文件，文件留在 Taildrop 收件箱并打印错误，只取无冲突文件；
- `overwrite`：直接覆盖目标目录同名文件——**有覆盖风险，执行前必须征得用户同意**；
- `rename`：写入新增数字后缀的文件名（AI 自动接收时最安全的默认选择）。

`--wait` 是单次阻塞等待；`--loop` 会无限循环，用工具后台执行时记下进程并在任务结束后清理，不要留下无人管理的常驻进程。

### Taildrop 排错

- `--targets` 为空或 `cp` 报找不到目标：先用 `hivescale status` 确认本机在线、对端在线（`hivescale ping -c 3 <对端IP>`）。
- 对端是他人共享给你的节点或跨网络节点：Taildrop 可能受 ACL / 节点共享限制，改用 `serve` 共享目录让对方拉取。
- 对端 `file get` 报冲突：提示用户选择 `rename` 还是换目录，不要擅自 `overwrite`。

---

## 2. 用 SSH / SCP 直接读写远端路径

目标机开启 SSH（`hivescale set --ssh=true` 允许 HiveScale 网络内 SSH 到本机，或目标机自身 sshd 已对虚拟网段放行）且 ACL 允许访问 22 端口时：

```bash
# 直连 HiveScale IP 或 MagicDNS 名
scp ./dist.tar.gz user@100.64.0.12:/home/user/
scp user@100.64.0.12:/var/log/app.log ./app.log
ssh user@100.64.0.12 'systemctl status myapp'

# 或使用 hivescale ssh 包装器（自动 MagicDNS 解析、userspace 模式 ProxyCommand、校验节点 SSH 主机密钥）
hivescale ssh user@office-pc 'uname -a'
```

与 `file cp` 的选择：需要精确落到 `/opt/app/` 等指定目录时优先 `scp`/`ssh`；没有 SSH 服务或只装客户端的桌面电脑之间互传用 `file cp/get`。

---

## 3. `serve` 与 `funnel`：共享目录、文件或本地服务

### `serve`（仅在 HiveScale 网络内共享，优先使用）

`<target>` 支持：
- **绝对路径**（必须以 `/` 开头；相对路径会被当成代理目标而不是目录）：共享静态目录或单个文件；
- **端口 / 地址**：`3000`、`localhost:3000`、`http://127.0.0.1:8080`、`https+insecure://localhost:8443`（自签证书后端）；
- `text:你好`：直接返回固定文本。

常用命令：

```bash
# 后台共享一个本地目录（HTTPS 443 默认入口）；路径必须是绝对路径
hivescale serve --bg "$(pwd)/dist"
hivescale serve --bg /data/public-share

# 把本地 3000 端口服务以 HTTPS 分享出去，或指定 HTTP 端口 8080
hivescale serve --bg 3000
hivescale serve --bg --http=8080 localhost:3000

# 挂载子路径（访问 https://<机器域名>/public/）
hivescale serve --bg --set-path=/public /data/public-share

# 前台临时共享（当前终端保持占用，中断即停止）
hivescale serve 3000

# 查看与重置
hivescale serve status --json
hivescale serve reset
```

注意事项：
- `--bg` 会把配置持久化到本机 ServeConfig，机器重启后仍生效；`serve reset` 会**清空本机全部 serve 配置**，执行前先 `serve status --json` 查看是否已有别的共享，并向用户确认。
- 路径共享要求绝对路径，且 macOS App Store / 系统扩展版因沙盒限制不支持 `serve <路径>`（会返回不支持提示，可改用 `--bg <本地HTTP端口>` 起一个静态服务再代理）。
- 访问地址可从 `serve --bg` 输出或 `hivescale status` 中的本机 MagicDNS 域名获得；对方也需要已加入该 HiveScale 网络（或被 ACL 允许访问本机对应端口）。

### `funnel`（暴露到公网互联网，高风险！）

- `funnel` 与 `serve` 参数类似（`--bg`、`--https`、`--tcp`、`--tls-terminated-tcp`、`--set-path`、`--yes`），但**只支持 HTTPS/TLS，不支持明文 `--http`**，且要求节点具备 Funnel 能力（若报节点无权限，说明 ACL 策略未给该节点开启 funnel nodeAttr，不要强行绕过）。
- 任何 `funnel` 命令执行前，AI 必须向用户明确说明：「这将使该服务对**公网任何人**可访问（而非仅虚拟内网成员）」，获得用户明确同意后再执行；用完提醒用户关闭或 `funnel reset`（同样先确认 `funnel status` 影响范围）。

---

## 4. `drive`：持续目录共享（WebDAV，ALPHA）

适合长期共享一个文件夹让多人读写（区别于一次性 `file cp` 或只读下载为主的 `serve` 目录）。

### 共享端操作

```bash
hivescale drive share docs /Users/me/Documents   # <name> <目录路径>
hivescale drive list
hivescale drive rename docs documents
hivescale drive unshare docs
```

- 共享名会被强制转为小写；只能包含字母 `a-z`、下划线 `_`、括号 `()` 或空格（首尾空格被忽略）。
- 取消共享（`drive unshare`）只是停止暴露目录，不删除磁盘文件，但会影响正在使用的人，执行前与用户确认。

### 权限前提（必须配置，否则对端访问不到）

1. 节点属性 `nodeAttrs`：共享方节点需要 `drive:share`，访问方节点需要 `drive:access`。例如在 ACL 策略中加入（改 ACL 必须走 `acl validate` → `acl publish --dry-run` → 用户确认 → `acl publish --yes` 流程）：

   ```json
   "nodeAttrs": [
     {
       "target": ["autogroup:member"],
       "attr": ["drive:share", "drive:access"]
     }
   ]
   ```

2. 访问授权 `grants`（按需收敛，避免默认全员可写）：例如给 `group:home` 对 `mylaptop` 上 `docs` 共享的只读权限：

   ```json
   {
     "src": ["group:home"],
     "dst": ["mylaptop"],
     "app": {
       "tailscale.com/cap/drive": [
         { "shares": ["docs"], "access": "ro" }
       ]
     }
   }
   ```
   `access` 为 `ro`（只读）或 `rw`（读写）。授予 `rw` 前提醒用户：访问者是以**共享方本机用户的身份和文件权限**访问该目录的，新建文件也归该用户所有。

### 访问端使用

在本机（访问方）通过 WebDAV 访问：

```
http://100.100.100.100:8080/<网络名或域名>/<共享方机器名>/<共享名>
```

例如用 `curl` 下载文件：
`curl -fsSL "http://100.100.100.100:8080/mynet/mylaptop/docs/readme.txt" -o readme.txt`
