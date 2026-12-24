# 文件传输与共享

HiveScale 有四种互补的文件/目录/服务共享方式，按场景选择：

| 方式 | 适用场景 | 前提 | 文件落点 / 访问方式 |
|---|---|---|---|
| **Taildrop**（`file cp/get`） | 点对点推送文件、批量分发安装包/日志 | 两端在线、ACL 允许 Taildrop，无需 sshd | 进入对端 **Taildrop 收件箱**，由接收方 `file get` 或客户端取出 |
| **SSH / SCP**（`ssh` 或系统 `scp`） | 直接写入目标机指定路径、拉取远端文件 | 目标机运行 sshd、ACL 放行 22、有 SSH 登录权限 | **直接写入目标文件系统路径** |
| **`serve`** | 共享本地目录（只读浏览/下载）或本地 HTTP/TCP 服务给网络内成员 | 本机已入网；macOS 沙盒版不支持路径共享 | 生成 `https://<本机MagicDNS>/` 内网链接 |
| **`drive`**（ALPHA） | 持续共享一个可读写目录（WebDAV） | 本机已入网；同用户未打 tag 设备默认可读写，跨用户需 ACL `grants` | WebDAV：`http://100.100.100.100:8080/<网络域名>/<机器名>/<共享名>` |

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

适合长期共享一个文件夹让多人读写（区别于一次性 `file cp` 或只读浏览/下载为主的 `serve` 目录）。`drive` 管理的共享与桌面/Web 客户端的**「共享空间」**是同一套数据：CLI 创建的共享会出现在客户端里，客户端里已配置的共享也能用 `drive list` 看到。

### 共享端操作

```bash
hivescale drive share docs /Users/me/Documents   # <共享名> <本机目录路径>
hivescale drive list                             # 输出文本表格（name / path / as）
hivescale drive rename docs documents            # <旧共享名> <新共享名>
hivescale drive unshare docs                     # <共享名>
```

- **没有 flags**：`drive` 各子命令都不支持 `--json`、`--yes` 等 flag，传了会触发 flag 解析报错退出；位置参数直接跟在子命令后面。`drive list` 只输出文本表格，机器解析时可按固定空白分列或改用客户端。
- **共享名规则**：统一转小写并去掉首尾空格（`share`/`rename`/`unshare` 在 CLI 侧都会先规范化传入的名字，因此大小写不敏感）。支持中文等 Unicode 字母、数字、空格、下划线 `_`、短横线 `-`、英文括号 `()` 和中文括号 `（）`；其它字符（如 `/`）会被拒绝并报错。
- **路径要求**：`drive share` 的路径在 daemon 侧必须是**已存在的目录**（可以是相对路径，CLI 会转成绝对路径再提交；不存在或是普通文件会返回 400）。
- **安全边界**：`rename` 和 `unshare` 只停止或修改暴露名称，**绝不删除磁盘文件**。但 `unshare` **立即生效、没有任何交互确认或 `--yes` 参数**，会中断正在读写该共享的用户——AI 执行 `unshare` 前必须先说明共享名与影响，并取得用户明确同意。

### 访问权限（不需要 nodeAttrs）

**不要在 ACL 策略里配置 `nodeAttrs`（`drive:share` / `drive:access`）**：HiveScale 的 daemon 已取消这两个属性检查（入网即允许共享与访问），而 managed ACL 校验会把 `nodeAttrs` 当作未知字段拒绝（`unknown field "nodeAttrs"`）。

真正的访问控制分两层：

1. **同一用户、双方都未打 tag（untagged）的机器之间**：默认可互相读写对方已共享的目录（权限为读写），**不需要额外配置 ACL `grants`**，只要普通网络 ACL 允许两台机器互通（默认策略 `acls` 为 `*:*` 时天然满足）。
2. **跨用户（不同成员账号）或涉及 tag 机器**：默认会被拒绝（对端访问返回 `403 taildrive not permitted`），需要在策略 `grants` 中授予 `app` capability **`tailscale.com/cap/drive`**。

配置 `grants` 的规则：

- `grants` 与 `acls` 是**并集**关系：保留原有 `acls` 网络规则，只**追加** `grants` 项即可。只写 `app` 不写 `ip` 的 `grants` **不会额外开放网络端口**，仍需原有 `acls` 允许访问双方网络。
- `dst` 是 selector：可写 HiveScale 节点 IP（如 `100.64.0.12`）、网段、`hosts` 别名、`group:...`、`tag:...` 或 `autogroup:...`；`group:...` 必须在 `groups` 中定义。**不要直接写裸机器名**（机器名不会被当主机解析，纯字符串会被当作成员 login 解析）。`src` 同理支持成员、`user:<id>`、`group:...`、`tag:...` 等 selector。
- `app` 值格式：`{"shares": ["docs"] 或 ["*"], "access": "ro" 或 "rw"}`。`ro` 只读、`rw` 读写；可以写多个对象叠加权限。
- 访问者以**共享方本机执行共享的用户身份**读写文件（`drive list` 的 `as` 列显示该账号），能读到该账号可读的文件，新建文件也归该用户所有。授予 `rw` 前向用户说明这一点。

例如，给 `group:home`（成员 `bob@example.com`）只读访问 `mylaptop`（HiveScale IP `100.64.0.12`）上名为 `docs` 的共享，策略中需包含以下字段（完整策略还须保留原有 `acls`）：

```json
{
  "groups": { "group:home": ["bob@example.com"] },
  "hosts": { "mylaptop": "100.64.0.12" },
  "grants": [
    {
      "src": ["group:home"],
      "dst": ["mylaptop"],
      "app": {
        "tailscale.com/cap/drive": [
          { "shares": ["docs"], "access": "ro" }
        ]
      }
    }
  ]
}
```

**改 ACL 必须走安全发布流程**（`hivescale acl publish` 发布后即为 managed ACL，`grants` 生效）：

```bash
hivescale acl show net-abc > /tmp/acl-backup.hujson   # 备份当前 document（HuJSON）
# 在备份基础上合并修改：保留原 acls，合并 groups/hosts，追加 drive 的 grants，保存为 policy.hujson
hivescale acl validate --file policy.hujson net-abc
hivescale acl publish --file policy.hujson --dry-run net-abc
# 向用户说明放行对象、共享范围（ro/rw）并获得明确同意后，去掉 --dry-run 发布：
hivescale acl publish --file policy.hujson --yes net-abc
```

### 访问端使用

在访问方本机通过 WebDAV 访问（需对端在线且网络 ACL 允许互通）：

```
http://100.100.100.100:8080/<网络基础域名>/<共享方机器名>/<共享名>
```

- 第一段是 netmap 的**基础域名（BaseDomain）**（示例 `mynet.example` 或网络分配的域名），不是 `netCode` 或中文网络名；共享方机器名为节点显示名（`DisplayName`）。不确定确切目录名时，可用 WebDAV 客户端浏览根地址 `http://100.100.100.100:8080/` 逐级查看。
- URL 中的空格和中文字符需要 percent-encode。例如用 `curl` 下载 `docs` 下的 `readme.txt`：

  ```bash
  curl -fsSL "http://100.100.100.100:8080/mynet.example/mylaptop/docs/readme.txt" -o readme.txt
  ```

### 常见报错排查

- `unknown subcommand: drive`：当前安装的 `hivescale` 版本还没包含 `drive` 子命令（旧构建裁剪了它），提示用户升级 CLI 到包含 `drive` 的版本；临时替代方案是用客户端「共享空间」或 `serve`（只读浏览）。
- `403 taildrive not permitted`：不是「同一用户且双方均未打 tag」的关系，且 ACL 未授予匹配的 `tailscale.com/cap/drive` `grants`；检查 `dst` 是否指向共享方节点 IP（而非其他成员）、`shares` 名字（规范化后的小写名）与 `access` 是否正确。
- `taildrive not enabled` 或 404：共享方未入网、离线或未运行 `hivescaled`；先用 `hivescale status` 和 `hivescale ping <对端IP>` 确认在线与网络可达。
