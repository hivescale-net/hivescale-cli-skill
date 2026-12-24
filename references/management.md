# 管理命令参考（控制面）

以下命令直接操作 Master 控制面，需先完成认证（见 [auth-and-safety.md](./auth-and-safety.md)）。通用规则：
- 支持 `--json`；修改类支持 `--dry-run`（与 `--yes` 互斥）；破坏性操作加 `--yes` 前必须获得用户明确同意。
- flags 写在位置参数之前；`<netCode>` 是网络编号（用 `hivescale net list --json` 查询，不是网络名称或 CIDR）。
- 标 **[破坏性]** 的命令在非交互环境必须 `--yes` 才执行，AI 不得未经用户确认自行加上。

在线完整版：`https://docs.hivescale.cn/docs/installation/cli/management`（或运行 `hivescale <子命令> --help` 查看实时帮助）。

## 账号 login / whoami / auth

```bash
hivescale login [--account <账号>] [--api-url <地址>]   # 交互输入密码；AI 不代填
hivescale login --forget                                # 仅清除 CLI 管理面凭证缓存
hivescale auth sync [--json]                            # 复用本机桌面客户端登录态
hivescale whoami [--json]                               # 查看当前管理身份
```

## 网络 net

| 命令 | 说明 |
|---|---|
| `hivescale net list [--keyword <kw>] [--json]` | 我的网络列表 |
| `hivescale net create --name <名称> [--ipv4-pool <CIDR>] [--dry-run] [--json]` | 创建网络 |
| `hivescale net show [--json] <netCode>` | 网络详情 |
| `hivescale net update --name <名称> [--dry-run] [--json] <netCode>` | 修改网络名称/地址池 |
| `hivescale net overview [--json] <netCode>` | 资源与用量概览 |
| `hivescale net config [--json] <netCode>` | 网络配置（DNS 等） |
| `hivescale net groups [--json]` | 网络分组列表 |
| `hivescale net users [--page N] [--page-size N] [--json] <netCode>` | 成员列表 |
| `hivescale net user-update --role owner\|manager\|user [--dry-run] [--json] <netCode> <成员编号>` | 修改成员角色/名称（提权变更先经用户确认） |
| `hivescale net user-remove [--dry-run] [--yes] [--json] <netCode> <用户ID>` | 移除成员 **[破坏性]** |
| `hivescale net machine-remove [--dry-run] [--yes] [--json] <netCode> <设备编号>` | 从网络移除设备 **[破坏性]** |

## 设备 machine（已入网的 HiveScale 客户端节点）

注意区分：`machine` 是加入了虚拟网络的客户端设备；`device` 是通过 watchdog 托管的受控服务器资产（见下文），编号体系不同，不能混用。

| 命令 | 说明 |
|---|---|
| `hivescale machine list --net <netCode> [--mine] [--keyword <kw>] [--page N] [--page-size N] [--json]` | 网络内设备列表（分页可能漏目标，必要时加大 `--page-size` 或用 `--keyword`） |
| `hivescale machine show [--net <netCode>] [--json] <机器编号>` | 设备详情 |
| `hivescale machine rename --name <名称> [--dry-run] [--json] <机器编号>` | 设备改名 |
| `hivescale machine remove [--dry-run] [--yes] [--json] <机器编号>` | 删除设备 **[破坏性]** |
| `hivescale machine last-net [--json] <机器编号>` | 设备最近所在网络 |

局域网唤醒（远程开机）：见 [local-and-ssh.md](./local-and-ssh.md) 的 `wol` 命令。

## 授权码 key（设备预授权码，供 `hivescale up --auth-key` 使用）

| 命令 | 说明 |
|---|---|
| `hivescale key create [--expire-type none\|time --expire-at <unix秒>] [--limit N] [--confirm] [--dry-run] [--json] <netCode>` | 签发授权码 |
| `hivescale key list [--net-id N] [--page N] [--json]` | 我的授权码列表 |
| `hivescale key update [--expire-type time --expire-at <ts>] [--limit N] [--dry-run] [--json] <授权码编号>` | 修改授权码属性（注意：永不过期码不能直接改成限时，需先吊销再新建） |
| `hivescale key revoke [--dry-run] [--yes] [--json] <授权码编号>` | 吊销授权码 **[破坏性]** |
| `hivescale key confirm --machine <设备编号> [--reject] [--dry-run] [--json] <网络编号>` | 批准/拒绝待接入设备（`--reject` 为拒绝接入，先确认） |

安全提醒：`key create --json` 输出包含明文 `authKey`，它是可直接入网的凭证。只把它交付给需要在新设备上执行 `up` 的用户/环境，不要打印到汇报摘要、公开日志或写入代码仓库；展示给用户时提示妥善保管。

```bash
# 签发 24 小时后过期、最多用 5 次的授权码
hivescale key create --expire-type time --expire-at $(($(date +%s)+86400)) --limit 5 --dry-run net-abc
```

## 访问策略 acl

| 命令 | 说明 |
|---|---|
| `hivescale acl show [--structured] [--json] <netCode>` | 当前生效策略 |
| `hivescale acl validate (--file <路径> \| --document <内容>) [--json] <netCode>` | 服务端校验策略，不发布 |
| `hivescale acl publish (--file <路径> \| --document <内容>) [--expected-revision N] [--dry-run] [--yes] [--json] <netCode>` | 发布新版本 **[破坏性]**（`--dry-run` 调真实服务端校验但不写入） |
| `hivescale acl history [--json] <netCode>` | 版本历史 |
| `hivescale acl rollback --revision N [--dry-run] [--yes] [--json] <netCode>` | 回滚到指定版本 **[破坏性]** |

标准流程：
1. `hivescale acl show --json net-abc > backup.json`（本地留档，便于出错回滚）。
2. 在备份基础上做最小修改（注意别误删原有放行规则把自己/SSH 锁在外面）。
3. `acl validate` → `acl publish --dry-run` → 向用户展示变更点 → 用户同意后 `acl publish --yes`（多人同时维护时加 `--expected-revision`）。

## 路由 route（控制面子网路由与出口节点审批/启停）

| 命令 | 说明 |
|---|---|
| `hivescale route list [--page N] [--page-size N] [--json] <netCode>` | 子网路由列表（`id` 供启停命令使用） |
| `hivescale route enable --node-id N [--enable id,id] [--disable id,id] [--dry-run] [--json] <netCode>` | 批量启停某设备广播的路由 |
| `hivescale route status --route-id N --status on\|off\|client-off [--dry-run] [--json] <netCode>` | 设置单条路由状态 |
| `hivescale route exit-nodes [--page N] [--json] <netCode>` | 出口节点列表 |
| `hivescale route exit-node-status --exit-id N [--enable=true\|false] [--dry-run] [--json] <netCode>` | 启停出口节点 |

注意分工：本机用 `hivescale set --advertise-routes=192.168.1.0/24` **宣告**路由（申请），管理员用这里的 `route enable` 在控制面**批准启用**，其他客户端再开启 `--accept-routes` 接收。改变路由/出口节点会影响全网流量走向，先向用户说明影响范围。

## 云端 DNS 记录 dns-record

| 命令 | 说明 |
|---|---|
| `hivescale dns-record list [--json] <netCode>` | 记录列表 |
| `hivescale dns-record create --domain <域名> --ip <地址> [--dry-run] [--json] <netCode>` | 新增记录 |
| `hivescale dns-record update --id N --domain <域名> --ip <地址> [--dry-run] [--json] <netCode>` | 修改记录 |
| `hivescale dns-record remove --id N [--dry-run] [--yes] [--json] <netCode>` | 删除记录 **[破坏性]** |
| `hivescale dns-record status --id N [--on=true\|false] [--dry-run] [--json] <netCode>` | 启停记录 |
| `hivescale dns-record config [--magic-dns=true\|false] [--servers 8.8.8.8,1.1.1.1] [--dry-run] [--json] <netCode>` | 网络全局 DNS 配置（改全局 `--servers` 前提示用户影响全网域名解析） |

本机 DNS 状态排查用本地命令 `hivescale dns status --all` / `hivescale dns query <域名> [类型]`，与上面的 `dns-record` 不是同一命令。

## 公网穿透 nat（公网端口映射）

```bash
hivescale nat server list --json net-abc                 # 穿透服务入口列表
hivescale nat port options --json net-abc                # 可绑定节点与可用公网端口范围
hivescale nat port list --json net-abc                   # 映射列表
```

| 命令 | 说明 |
|---|---|
| `hivescale nat server create --name <名称> --addr <地址> [--srv-path <路径>] [--dry-run] [--json] <netCode>` | 创建穿透服务入口 |
| `hivescale nat server update --name <名称> --addr <地址> [--dry-run] [--json] <netCode> <serverId>` | 更新入口 |
| `hivescale nat server start\|stop [--dry-run] [--json] <netCode> <serverId>` | 启停入口 |
| `hivescale nat port create --server-port N --dst-ip <ip> --dst-port N [--bind-node N] [--dry-run] [--json] <netCode>` | 创建公网端口映射（**把内网端口暴露到公网**，创建前明确告知用户安全风险并取得同意） |
| `hivescale nat port update --dst-ip <ip> --dst-port N [--dry-run] [--json] <netCode> <portId>` | 修改映射目标 |
| `hivescale nat port start\|stop [--dry-run] [--json] <netCode> <portId>` | 启停映射 |
| `hivescale nat port remove [--dry-run] [--yes] [--json] <netCode> <portId>` | 删除映射 **[破坏性]** |

## 自建 DERP derp

子命令结构：`hivescale derp region <list|create|update|status|remove>` 与 `hivescale derp server <list|create|update|status|priority|install-code|remove>`，均需 `<netCode>`。
- `region create --name <名称> [--address ...] [--lat ... --lng ...]`；`server create --region-id N --name ... --hostname ... --ipv4 ...`。
- `derp server install-code --id N --json <netCode>` 签发一次性安装码（机密，妥善传递）。
- `region remove` / `server remove` 为 **[破坏性]**，且自建 DERP 故障会影响中继回退链路，删除前重点确认。

## 受控设备 device（watchdog 托管的云服务器资产）与远程桌面

`--id` 是**受控资产 ID**（`device list` 返回），不是 `machine` 的编号。

| 命令 | 说明 |
|---|---|
| `hivescale device list [--json] <netCode>` | 受控设备列表 |
| `hivescale device import --name <名称> --address <地址> [--ssh-port 22] [--provider <服务商>]...` 或 `--file batch.json` | 导入资产 |
| `hivescale device update --id <资产ID> [--name ...] [--address ...] [--ssh-user ...] [--ssh-port N] [--dry-run]` | 更新资产（只更新显式传入的字段） |
| `hivescale device delete --id <资产ID> [--yes]` | 删除资产 **[破坏性]** |
| `hivescale device enroll\|revoke --id <资产ID>` | watchdog 注册 / 吊销（`revoke` **[破坏性]**，会让该资产失去托管） |
| `hivescale device metrics --id <资产ID> [--from <unix秒> --to <unix秒> --points N]` / `compare --ids id1,id2 --key <指标>` | 查询/对比监控指标 |
| `hivescale device management --id <资产ID> --fingerprint SHA256:... --auth key\|password\|network [--secret ...]` | 保存 SSH 管理配置（省略 `--secret` 保留原秘密） |
| `hivescale device fingerprint --id <资产ID> [--host --port]` | 探测实时 SSH 指纹（**需带外渠道核对指纹后再保存**，防中间人） |
| `hivescale device collect --id <资产ID>` | 立即采集一次指标 |
| `hivescale device install --id <资产ID> --fingerprint ... --auth ... [--secret ...] [--yes]` | 通过 SSH 远程安装 watchdog **[破坏性]**，必须在用户指定资产上执行并经同意 |
| `hivescale device ssh-ticket --id <资产ID> [--preferred-region N]` | 签发短时效 SSH 网关票据（交给 SSH 客户端/`hivescale ssh` 连接网关） |
| `hivescale remote session --machine <machineCode> <netCode>` | 签发远程桌面（HSR）会话令牌 |

## 应用 app / 自定义域名 domain / 应用商店 appstore

- **应用 `app`**：`app list/create/update/delete <netCode>`，`app domains list/add/verify/remove <netCode> <appId>`（`delete`、`domains remove` 为 **[破坏性]**；`domains add` 走 CNAME + HTTP-01 校验）。
- **自定义域名 `domain`**：`domain overview`、`account`、`zone record ...`、`mapping ...`、`cert ...`、`website ...`、`deploy ...`、`port ...`。
  - **付费红线**：`domain port purchase`（公网端口购买）及任何涉及付费下单的命令，AI **绝不擅自执行**。必须先运行 `domain port quote` 询价并把金额、时长告诉用户，得到用户明确付款确认后才可由用户本人或明确授权执行。
  - `domain account create/update` 需要 `--secret`（DNS 服务商密钥），不要明文回显。
- **应用商店 `appstore`**：
  - `appstore overview/state --json <netCode>` 查看目录与 Agent 状态；
  - `appstore instance install --agent-id N --app-key <包名> --version <版本> --request-id <UUID> [--yes] <netCode>` 安装实例（需要 `--yes`，`--request-id` 保证幂等可重试）；
  - `appstore instance action --id N --action start|stop|restart|upgrade|remove --request-id <UUID> [--yes]`（`remove` 破坏性）；
  - `appstore agent issue` 返回的一次性 Secret 要妥善保存（`--json` 下自动脱敏）。

## 审计 audit

```bash
hivescale audit logs [--page N] [--page-size N] [--json] <netCode>
```

仅网络 Owner/Manager 可用（权限不足返回退出码 5）。用于排查「谁改了网络/ACL/设备」。
