# 认证、退出码与安全规则

## 控制面凭证优先级

管理面命令（`net`、`machine`、`key`、`acl`、`route`、`dns-record`、`nat`、`device`、`app` 等）按以下顺序取凭证：

1. `--token <token>`（以及 `--api-url <url>`）命令行参数
2. 环境变量 `HIVESCALE_API_TOKEN`、`HIVESCALE_API_URL`
3. `hivescale login` 缓存的凭证（`~/.config/hivescale/credentials.json`，权限 0600，支持 refresh token 静默续期与失败时自动从本机客户端重同步一次）

```bash
# 场景 A：AI 与桌面客户端在同一台机器上（最省事、非交互）
hivescale auth sync                 # 把桌面客户端当前登录态复制到 CLI 缓存并校验
hivescale whoami --json

# 场景 B：无桌面客户端的服务器 / 纯 CLI 环境（推荐让用户交互输入密码）
hivescale login --account user@example.com   # 不带 --password 时会交互式提示输入密码
# 或由用户在 shell 中预先 export HIVESCALE_API_TOKEN=...，AI 直接调用命令、不读取也不打印该变量

# 清除 CLI 缓存的管理面凭证（不会影响本机节点入网状态）
hivescale login --forget
```

### 临时凭证模式（用户要求时必须遵守）

用户可以要求你**不使用本机登录缓存，只用其临时下发的 `HIVESCALE_API_TOKEN`**（短期有效，用后由用户吊销/换发）。此时：

- 环境变量优先级高于登录缓存，正常执行命令即自动使用该临时凭证，无需额外 flag；
- 不要运行 `auth sync`，也不要引导用户 `login`——那会把共享登录态写回本机，违背用户意图；
- 认证失败（退出码 3）时不要按通用自愈流程重试，直接告知用户临时凭证已失效，等待换发新 token。

### 认证禁忌与注意

- **AI 不代填密码**：绝不向用户索要明文密码后拼进 `--password` 或环境变量；引导用户本人在终端运行 `hivescale login`，或使用 `auth sync` / `HIVESCALE_API_TOKEN`。
- **不要把 token 放进命令行参数**：`--token` 会留在 shell history 和进程列表里，日常优先用 `HIVESCALE_API_TOKEN` 或登录缓存。
- **绝不手工编辑凭证文件**：不要直接改 `~/.config/hivescale/credentials.json` 或桌面客户端的状态文件。
- **区分 `logout` 与 `login --forget`**：
  - `hivescale logout`：上游保留语义，**注销本机节点的虚拟网络授权**（节点掉线、需重新认证才能 `up`）。属于影响连通性的破坏性操作，未经用户明确要求绝不执行。
  - `hivescale login --forget`：仅删除 CLI 的管理面凭证缓存，不影响本机入网。

## 本机 daemon 与网络入网（数据面）

本地命令（`status`、`up`、`set`、`file`、`drive`、`serve`、`ssh`）连接本机 `hivescaled` socket。如果报「无法连接本地 daemon / socket」：

1. 检查 `hivescale status` 与系统服务状态（Linux `systemctl status hivescaled` 或发行版对应服务名）。
2. 未入网时需 `hivescale up`：设备授权码来自 `hivescale key create` 或用户在控制台「用户中心 → 设备授权码」生成，或用交互式 `hivescale up`（需要浏览器登录时把登录 URL 交给用户本人完成）。
3. 不要把 `hivescale login`（用户身份）与 `hivescale up --auth-key`（设备入网）混为一谈：能跑 `net list` 不代表本机节点已 `up` 在线。

## 通用执行约定

- **flag 顺序**：所有 flag 写在位置参数之前；`hivescale key create --limit 5 net-abc` 正确，`hivescale key create net-abc --limit 5` 可能报参数个数错误。
- **`--json`**：管理命令支持 `--json`，stdout 只输出 JSON 数据，错误输出到 stderr（含 `{"code":...,"msg":...}`）。**建议优先加 `--json` 并用结构化解析读取字段**，不要解析人类可读的中文表格文本。
- **`--dry-run` 与 `--yes`**：
  - 修改类命令几乎都支持 `--dry-run`，输出将请求的 HTTP 方法、端点、变更摘要与受影响资源；退出码与真实执行一致（例如权限不足在 dry-run 阶段也会返回 5）。
  - 部分命令（如 `acl publish --dry-run`）的演练会真实调用服务端校验接口，但仍不写入配置。
  - `--dry-run` 与 `--yes` 互斥（同传返回退出码 2）。
  - 破坏性命令在非交互环境（stdin 非 TTY，AI 工具调用的常态）**必须显式传 `--yes`** 才会执行，否则返回退出码 2。传 `--yes` 前必须先获得用户对该具体操作的同意。

## 退出码与自愈策略

| 退出码 | 含义 | AI 正确处理姿势 |
|---|---|---|
| 0 | 成功 | 读取结果（优先 `--json`），继续下一步 |
| 1 | 通用错误（网络失败、后端未知错误、本地 socket 错误） | 看 stderr 的 `msg`；网络超时可间隔重试一次；本地 socket 错误先查 daemon/客户端是否在运行，不要盲目循环重试 |
| 2 | 用法错误（参数缺失/冲突、flag 顺序错、目标歧义、非交互缺 `--yes`、dry-run 与 yes 同用） | **不要原样重试**；按报错修正参数、补全完整编号，或在缺确认时先向用户请求授权 |
| 3 | 认证失败（token 缺失、过期、被吊销） | 本机有桌面客户端先跑 `hivescale auth sync` 后重试一次；仍失败则停下，请用户运行 `hivescale login` 或更新 `HIVESCALE_API_TOKEN`（临时凭证模式下除外：直接告知用户换发 token，见上节） |
| 4 | 资源不存在（网络/设备/记录编号无效或已删除） | 先用对应的 `list` / `--keyword` 重新查找资源编号，确认目标是否已被删除；绝不猜测新编号硬写 |
| 5 | 权限不足（如非 Owner/Manager 发布 ACL、查看 `audit logs`） | 如实告知用户当前账号（`hivescale whoami --json`）权限不够，需要网络 Owner/Manager 授权或更换账号；不尝试绕过 |

## 其他防错机制（CLI 已内置，了解其行为可避免误判）

- **目标歧义保护**：模糊匹配命中多个资源时会拒绝并列出候选（退出码 2）；删除类只接受完整编号。遇到候选列表时向用户确认是哪一个。
- **参数预校验**：CIDR、IP、MAC、枚举值等在本地校验，非法立即报退出码 2。
- **幂等/并发保护**：部分写接口（如 `appstore instance install/action`）要求 `--request-id`（可用 UUID），`acl publish` 支持 `--expected-revision`；遇到版本冲突（如「策略版本已改变」）先重新 `acl show` 读取最新版本，基于新版本合并修改后再发布，不要强行覆盖。
