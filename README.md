# hivescale-cli

HiveScale CLI 综合运维技能（Agent Skill）：让 AI Agent（Claude Code、Codex 等支持 `SKILL.md` 约定的编排器）
通过 `hivescale` CLI 完成**网络/设备/权限管理与文件、目录、服务共享及 SSH 运维**：

- **文件与共享**：Taildrop 文件收发（`file cp/get`）、目录共享（`drive`）、静态目录与本地服务共享（`serve` / `funnel`）、SCP 拷贝；
- **远程运维**：`hivescale ssh` / 系统 `ssh` 远程命令、受控设备（watchdog）管理与 SSH 网关票据、WOL 远程开机；
- **网络与权限管理**：`net`、`machine`、`key`（设备授权码）、`acl`、`route`、`dns-record`、`nat`、`derp`、`device`、`app`、`audit`；
- **本机网络管理**：`up` / `down` / `set`、`status`、`ping`、`ip`、`netcheck`、`dns`、`exit-node` 等。

它**不包含** AI 屏幕观测、键鼠点击或浏览器自动化——那些能力属于另一个独立技能
[`hivescale-agent`](../hivescale-agent/SKILL.md)。两个技能可以同时安装、互不冲突。

## 目录结构

```
hivescale-cli/                     # 标准 skill 目录（SKILL.md 直接位于根下）
├── SKILL.md                       # 主技能：分工边界 / 两套身份 / 安全铁律 / 任务路由 / 高频速查
├── README.md                      # 本说明与安装指引
└── references/
    ├── auth-and-safety.md         # 认证优先级、auth sync、退出码 0~5 与自愈、dry-run/yes 规则
    ├── file-and-sharing.md        # file cp/get、drive、serve/funnel、SCP、ACL 前提与排错
    ├── management.md              # 控制面管理命令速查（net/machine/key/acl/route/dns/nat/device 等）
    └── local-and-ssh.md           # 本机网络命令（up/set/status/ping/wol 等）与 SSH 用法细节
```

## 安装（推荐从文档站下载）

技能源码托管在 GitHub，但**下载安装统一走文档站**（`docs.hivescale.cn` 静态分发，国内网络更稳定，无需访问 GitHub）。

### Claude Code（从文档站一键下载）

用户级安装（所有项目可用）：

```bash
SKILL_DIR="$HOME/.claude/skills/hivescale-cli"
mkdir -p "$SKILL_DIR/references"
BASE="https://docs.hivescale.cn/skills/hivescale-cli"
curl -fsSL "$BASE/SKILL.md" -o "$SKILL_DIR/SKILL.md"
for f in auth-and-safety file-and-sharing management local-and-ssh; do
  curl -fsSL "$BASE/references/$f.md" -o "$SKILL_DIR/references/$f.md"
done
```

- **项目级安装**：把上述 `SKILL_DIR` 改为 `<项目>/.claude/skills/hivescale-cli`。

### Codex / 其他编排器

- Codex 等同样识别 `SKILL.md` 目录约定的工具：把上面的下载目录 `SKILL_DIR` 改为对应的 skills 目录（如 `~/.codex/skills/hivescale-cli`）即可。
- 不支持本地 skill 目录的环境：让 Agent 直接在线阅读 `https://docs.hivescale.cn/skills/hivescale-cli/SKILL.md` 及按需引用的 `references/*.md`。

### 备选：从 GitHub 克隆

仅在能稳定访问 GitHub 的环境中使用（仓库根目录即为标准 skill 目录，`SKILL.md` 直接在根下）：

```bash
git clone https://github.com/hivescale-net/hivescale-cli-skill.git ~/.claude/skills/hivescale-cli
```

## 在线版本与源码

- 技能主文件（文档站分发，推荐）：https://docs.hivescale.cn/skills/hivescale-cli/SKILL.md
- 源码仓库（GitHub）：https://github.com/hivescale-net/hivescale-cli-skill
- 全量文档（LLM 优化纯文本）：https://www.hivescale.cn/llms-full.txt

## 前置条件

- 已安装 `hivescale` CLI：
  - Linux / macOS：`curl -fsSL https://web.hivescale.cn/hsinstall.sh | sudo bash`
  - Windows / 桌面端：安装 HiveScale 客户端（内含 CLI 与本机守护进程）。
- 凭证（按场景选一种）：
  - 本机已登录 HiveScale 桌面客户端：Agent 运行 `hivescale auth sync` 复用登录态（只读客户端状态，不改动客户端文件）；
  - 纯 CLI / 服务器环境：由用户本人在终端运行 `hivescale login`（交互输入密码，AI 不代填），或预先设置 `HIVESCALE_API_TOKEN`。

## 安全边界

- 所有修改类管理命令先 `--dry-run` 审阅，确认后再执行（`--dry-run` 与 `--yes` 互斥）。
- 删除设备/成员、吊销授权码、ACL 发布/回滚、删除 DNS/NAT 映射等破坏性操作，以及 `funnel`/`nat` 公网暴露，必须先向用户说明影响并得到明确同意后才执行（CLI 在非交互环境缺 `--yes` 会拒绝）。
- AI 不代填用户密码、不打印 token 或设备授权码明文、不执行 `hivescale logout`（注销本机节点）除非用户明确要求。
- 涉及付费购买的命令（如 `domain port purchase`）AI 绝不擅自执行，必须先询价并经用户确认。
