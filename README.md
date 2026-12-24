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

## 安装

### 一键脚本（推荐：默认优先 GitHub，失败自动回退文档站）

安装脚本托管在文档站（获取脚本本身不需要访问 GitHub），脚本内部会先用带超时限制的 `git clone --depth 1` 从 GitHub 源仓库拉取，若 GitHub 不可达、超时或本机没有 `git`，自动回退从文档站下载文件：

```bash
# 默认安装到 ~/.claude/skills/hivescale-cli
curl -fsSL https://docs.hivescale.cn/skills/install.sh | bash -s -- --dir ~/.claude/skills hivescale-cli
```

常用参数：

- `--dir ~/.codex/skills`（或 `--dir .claude/skills` 做项目级安装）：指定 skills **父目录**；也可用环境变量 `HIVESCALE_SKILLS_DIR` 指定。
- `all`（或省略技能名）：同时安装 `hivescale-agent` 和 `hivescale-cli` 两个技能。
- `--from-docs`：强制只从文档站下载（完全不碰 GitHub）。
- `--from-github`：强制只从 GitHub 下载（失败不回退）。

### 手动安装（二选一）

方式 A：从 GitHub 克隆（能稳定访问 GitHub 时优先；仓库根目录即 `SKILL.md` 所在目录）：

```bash
git clone --depth 1 https://github.com/hivescale-net/hivescale-cli-skill.git ~/.claude/skills/hivescale-cli
```

方式 B：从文档站下载（GitHub 不可达时的备选）：

```bash
SKILL_DIR="$HOME/.claude/skills/hivescale-cli"
mkdir -p "$SKILL_DIR/references"
BASE="https://docs.hivescale.cn/skills/hivescale-cli"
curl -fsSL "$BASE/SKILL.md" -o "$SKILL_DIR/SKILL.md"
for f in auth-and-safety file-and-sharing management local-and-ssh; do
  curl -fsSL "$BASE/references/$f.md" -o "$SKILL_DIR/references/$f.md"
done
```

- 不支持本地 skill 目录的环境：让 Agent 在线阅读 `https://docs.hivescale.cn/skills/hivescale-cli/SKILL.md` 及按需引用的 `references/*.md`（或阅读 GitHub 上的同名文件）。

## 在线版本与源码

- 技能主文件（文档站分发，推荐）：https://docs.hivescale.cn/skills/hivescale-cli/SKILL.md
- 源码仓库（GitHub）：https://github.com/hivescale-net/hivescale-cli-skill
- 全量文档（LLM 优化纯文本）：https://docs.hivescale.cn/llms-full.txt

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
