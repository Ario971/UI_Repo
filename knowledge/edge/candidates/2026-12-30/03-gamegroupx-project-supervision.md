---
id: "gamegroupx/project-supervision"
name: "gamegroupx/Project-Supervision"
url: "https://github.com/gamegroupx/Project-Supervision"
date: "2026-12-30"
source: "GitHub Search API"
category: "github_discovery"
kind: "mcp_server"
compatibility: 80
momentum: 45
risk: 24
integration_effort: 48
expected_gain: 87
composite: 71
replacement_target: ""
related_articles: [{"title":"aswin-kevin/orchestrix","date":"2026-11-18","topic":"AI dev tools","similarity":0.304,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-11-18/13-aswin-kevin-orchestrix.md"},{"title":"Show HN: Agent Threads","date":"2026-12-16","topic":"AI agents","similarity":0.292,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI agents/2026-12-16/06-show-hn-agent-threads.md"},{"title":"dgtlchika/trace-leftover","date":"2026-12-15","topic":"AI dev tools","similarity":0.287,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-12-15/10-dgtlchika-trace-leftover.md"}]
pros: ["Recently updated (2026-12-30)","MIT license","GitHub Actions/CI detected","README mentions tests or validation"]
cons: ["No obvious v1 warning, still review upstream code before use"]
readme_quality: 100
has_ci: true
has_tests: true
setup_steps_count: 3
dependency_files: [{"name":"pyproject.toml","summary":"python project; deps requires, build-backend, name, version, description, requires-python, dependencies, supervision"}]
install_commands: ["git clone <本仓库> && cd Project-Supervision   # 或下载 Release 源码包","pip install -e .                                # 安装 supervision 命令（也可 pipx install . / python -m supervision）","pip install -e . pytest","pip install -e .","pip install"]
risk_flags: []
status: "new"
---

# gamegroupx/Project-Supervision

任意工程化代码的监理平台， 专门用来给Agent AI 开发守门用的

URL: https://github.com/gamegroupx/Project-Supervision

## Why it matters
You saved an article on 2026-11-18 about AI dev tools; this candidate overlaps with "aswin-kevin/orchestrix" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-30)
+ MIT license
+ GitHub Actions/CI detected
+ README mentions tests or validation

## Cons
- No obvious v1 warning, still review upstream code before use

## Repository Inspection
README quality: 100/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 3

Dependency files:
- pyproject.toml: python project; deps requires, build-backend, name, version, description, requires-python, dependencies, supervision

Install commands found:
- git clone <本仓库> && cd Project-Supervision   # 或下载 Release 源码包
- pip install -e .                                # 安装 supervision 命令（也可 pipx install . / python -m supervision）
- pip install -e . pytest
- pip install -e .
- pip install

Risk flags:
- none detected

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# Project Supervision（`supervision`）

**本地监理工作台** —— 把「工程 / 监理方法论」变成可执行的门禁：给任意本地项目登记后，用规则包 / 方法论模板声明「审什么、怎么审、什么级别」，AI 每改完一次文件**自动检查**、拦截问题回传给 AI 修，发布前用「发布前验收」（gate）把关——不通过不放行。

本地单机运行（Python 3.10+，**仅标准库**，不依赖 git、不要服务器）。三种用法：**localhost 网页看板** · **CLI `supervision`** · **MCP**（给 AI 编程助手直接调用）。

[![状态页](docs/screenshots/home.png)](docs/OPERATIONS.md)

[配置项目](docs/CONFIGURE.md) · [操作手册](docs/OPERATIONS.md) · [架构说明](docs/ARCHITECTURE.md) · [MCP 接入](docs/mcp.md) · [Rulepack 规范](docs/rulepack-spec.md) · [方法论库](docs/methodology/) · [参与贡献](CONTRIBUTING.md) · [治理与发布](GOVERNANCE.md)

---

## 给 AI Agent 的阅读指南（先看这一段）

> **如果你是 AI 编程助手 / 自动化代理**：这份 README 就是给你的操作说明。按下面顺序做：

1. **确认安装**：`supervision --version`。没有 → 在仓库根执行 `pip install -e .`（或直接用 `python3 -m supervision ...` 免安装）。
2. **接上平台**：优先用 **MCP**（`supervision mcp-config` 输出的配置，或仓库自带 `.mcp.json`）或本仓库的 **`supervision` Skill**（`skills/supervision/SKILL.md`，4 个入口自动发现）。MCP 的 `initialize.instructions` 已内置全部硬规则，连上即生效。
3. **先看现状**：`supervision_status`（或 CLI `supervision list`）；还没有项目就问用户要监理哪个目录。
4. **主动提议建立监理门禁规则**（不要等用户自己提）：对还没绑任何规则包 / 方法论的项目，先看项目类型，从 [docs/rules-catalog.md](docs/rules-catalog.md) 挑 2-3 条具体建议——每条都要说清**查什么、拦还是提醒、是「通用级」还是「项目级」**；等用户确认后再 import / create / attach。详见下文《接通后：Agent 主动提议建立监理门禁规则（说清通用级 / 项目级）》。
5. **每次写完 / 改完项目文件**：立刻 `supervision_check` → 按每条 `findings[].fix` 修到没有未豁免的拦截（block）→ 要交付时用 `supervision_gate`（**check 通过 ≠ gate 通过**）。
6. **硬规则**：未豁免 block 清零前不得声称可出包 / 可发布；`review` 项由用户本人签核（`supervision signoff`）；`waive` / `signoff` 必须先经用户同意；不要改用户项目的脚本来凑绿，也不要把项目专属规则写成通用级。
7. **需要更多细节**：下文《核心概念》《自带通用规则与方法论》《接通后：Agent 主动提议建立监理门禁规则》 · [自带通用规则总览](docs/rules-catalog.md) · [MCP 接入](docs/mcp.md) · [操作手册](docs/OPERATIONS.md) · [Rulepack 规范](docs/rulepack-spec.md) · [配置](docs/CONFIGURE.md) · [架构](docs/ARCHITECTURE.md)。

---

## 它解决什么问题

用 AI 写代码时，「规范写在了文档里」和「代码真的守规矩」之间缺一层：

- 没人记得每次改完去跑检查脚本；
- 检查发现问题，AI 不知道、也不一定修；
- 发布前「应该没问题吧」——没有可核对的出口。

Project Supervision 补的就是这一层：**写时自动查 → 按「怎么改」修到清零 → 出口验收才放行**。规则来自可导入的**规则包**与**方法论**（仓库自带通用方法论，见下），平台本身领域中立、不假设语言或项目类型。

## 核心概念：方法论 → 规则 → 规则包 → 项目

- **规则** = 最小单元（查文件、查内容、跑命令 / 脚本）。同一条规则可被多个规则包**引用复用**（`ref`，不复制定义）。
- **规则包** = 把若干规则打成一包，是**唯一绑到项目上的单位**。分两级：
  - **通用级**（`scope: generic`，缺省）：任何项目都能绑；
  - **项目级**（`scope: project` + `project: <项目 id>`）：只属于那个项目——查的是它自己的文档 / 脚本 / 命令；别的项目不能绑定、不能引用，组合包引用它也会继承归属。
- **组合规则包**：从已有规则里挑出来打成一包（引用复用），可把某条「提醒」升级为「拦截」、可要求发布前验收时本人确认——用于**同一项目内合并 + 调严**。
- **方法论** = 一整套做法（门禁描述 + 检查程序 + 规则文件）的**导入来源**：`methodology import` 后产出规则并自动打成一个规则包（`<id>.gates`），可绑到任意项目；`methodology apply` 把自带检查程序复制进项目并加命令白名单。

## 特性

- **自动监理（不靠人点）**：Agent 钩子（AI 每次写完文件自动检查；有「拦截」→ 退出码 2 把问题 + 怎么改回传给 AI；拦截未清零不让结束回复）· 看板 / 守护进程盯文件（改完几秒内自动复查）· MCP 状态自动补检。支持 Qoder CN / Claude Code / WorkBuddy / CodeBuddy / Trae / Codex，自动识别本机已装的。
- **三种级别、说人话**：拦截（必须修）/ 提醒 / 待确认（要本人确认）；每条发现都给「怎么改」；临时接受可登记限时豁免；待确认项人工签核。
- **发布前验收（gate）**：回答「现在能不能交付」——校验最近一次检查是否过期、block 是否清零、要求人工确认的是否签核；CLI 退出码 0/1 可接 pre-push 钩子与 CI。
- **指导型方法论（不是门禁，是「怎么做」的指南）**：用户说「我想做一个 RPG 但不会」时，AI 调 `supervision_guidance {query: "RPG"}`（或 `supervision guide RPG`）按主题取指南，照着带用户一步步做——按需取用、不占上下文；自带示例 `rpg-design`（世界观 / 地图 / 角色 / 数值…）。检查/拦截仍由规则包负责——配套的可选**底线规则包 `rpg.design-baseline`** 只把最硬的 5 份设计文档列为提醒（warn，不拦发布）：跑偏会被点名，补齐即转绿。
- **存量基线（只减不增）**：老项目的历史问题可一键记成基线（`supervision baseline update`）——基线内不再阻断、**新增照常拦截**；基线只允许收紧（扩大要 `--force` 并写理由）。
- **项目目录搬走 / 改名**：`supervision relocate <id> <新路径>` 一条命令重新定位；`supervision doctor` 会提示孤儿状态目录。
- **规则包自证**：导入时自动试跑内附的 fixtures（good 全部通过、bad 至少一条失败），通过才标「已验证」（verified）；没有 fixtures 的会降级为提醒。
- **自带通用规则目录（自动生成）**：[docs/rules-catalog.md](docs/rules-catalog.md) 列出全部自带规则包（5 个 · 23 条规则）、方法论（4 个 · 门禁 / 红线 / 程序）与 11 个内置原子的每条细节、级别、修复建议和选用建议；由 `scripts/gen_rules_catalog.py` 从清单生成，CI 校验同步；**全部显式 `scope: "generic"`、不含任何项目信息**。
- **接通后主动提议建立门禁（说清通用级 / 项目级）**：MCP `initialize.instructions`、`supervision` Skill、设置页「复制给 AI 助手」的话术都要求 AI 接通后先看项目，**主动建议 2-3 条监理门禁规则**（自带通用规则包 / 方法论，或为该项目建设项目级规则），每条说清**「通用级」还是「项目级」**，经用户确认后再导入 / 绑定。
- **规则即数据**：Rulepack v0（JSON + `schemas/rulepack.schema.json`）；11 个内置原子（`naming` `forbidden_regex` `exists` `file_size` `png_size` `png_palette` `glob_count` `json_schema` `manifest_refs` `text_contains` `asset_refs`）+ `command`（白名单 + 超时 + 输出截断；还能直接读外部检查工具的标准报告格式 SARIF，不用自己写适配）/ `script`（规则包自带脚本，需信任）/ `llm`（可选，仅建议，默认关）/ `prompt`（**提示词规则**：不是检查，是写给 AI 的指引——规则包要跟 AI 互动才写，不写就没有；需要时随简报交给 Agent）。
- **方法论导入**：解析 Skill 目录 / `methodology.json` / Markdown 表格（`G-*` 门禁、`R*` 红线）/ `scripts/` 程序 / 规则文件 → 生成规则包 + 审计清单。
- **小白工作台**（localhost 网页，5 页）：我的项目（Agent 连接 + 漏斗：检查次数 / 发现问题 / 已解决 / 验收次数）· 项目详情（当前问题 / 发布前验收 / 自动监理控制台（实时）· 这个项目在查什么 / 历史报告 / 监理日志）· 登记新项目 · 监理库（规则包 / 方法论 两级 tab）· 设置。中文界面，规则详情用大白话解释每条规则。
- **MCP 31 工具**：平台全部功能都能只靠对话完成（登记、绑规则包 / 方法论、检查、验收、豁免、日志、钩子、导入导出…）；MCP 规则写在 `initialize.instructions`。**可选**：`supervision_brief` 一页项目简报（状态 / 在查什么 / 当前问题与怎么改 / 上次验收）＋ MCP resources / prompts——按需拉取，不自动注入上下文。
- **多项目 · 多通道**：`--lane` 独立通道（default + 每个绑定的方法论）；组合规则包；`insights` 跨项目统计；`daemon install` 常驻服务（macOS launchd / Linux systemd）。
- **零第三方依赖**：纯 Python 标准库；数据都在 `~/.supervision/`，**不修改被监理项目的源码**（只写它自己的 `.supervision/project.json` 与钩子配置）。

## 安装与快速开始

需要 **Python 3.10+**。

```bash
git clone <本仓库> && cd Project-Supervision   # 或下载 Release 源码包
pip install -e .                                # 安装 supervision 命令（也可 pipx install . / python -m supervision）
supervision start --demo                        # 生成示例工作区 + 启动看板（http://127.0.0.1:9211/）
```

- 不想先 `pip install`：仓库根直接 `./start.sh`（macOS 可双击 `start.command`；Windows 双击 `start.bat`）——自动找 Python 3.10+、补齐缺的运行环境，然后启动看板。
### 让 AI 帮你安装

在能读取文件、运行终端的 AI 工具里打开本仓库根目录，把下面这段发给它：

```text
请在这台电脑上安装并启动 Project Supervision。在仓库根目录执行 pip install -e . 安装 supervision 命令；
运行 supervision demo 生成示例工作区并启动看板（确认 http://127.0.0.1:9211/api/v1/health 返回 ok）；
运行 supervision agent-hooks install --scope global 给本机所有 AI 编程工具装好自动监理钩子，并告诉我哪些 Agent 还需要我在 /hooks 面板确认一次；
最后告诉我看板地址和怎么对一个项目跑 check 和 gate。
```

装完自检：`supervision doctor`（逐项 ✓/!/✗ 并给修复命令）。

## 自带的通用规则与方法论（全部通用级）

仓库自带 **5 个通用规则包 + 4 个通用方法论**（3 个门禁型 + 1 个指导型），**全部显式 `scope: "generic"`、不含任何具体项目的数据 / 路径 / 脚本 / 私有信息**。每条规则、门禁、红线、检查程序、修复建议与选用建议的完整明细见 **[docs/rules-catalog.md](docs/rules-catalog.md)**（由 `scripts/gen_rules_catalog.py` 从清单自动生成，CI 校验同步）。

**规则包（5 个）**

| 规则包 | 规则数 | 查什么 | 来源 |
| --- | --- | --- | --- |
| `common.anti-patterns` | 4 | 调试输出 / 硬编码密钥（拦截）· 无主 TODO / 缺 PRD（提醒） | [`examples/rulepacks/common.anti-patterns/`](examples/rulepacks/common.anti-patterns/) |
| `prd.docs` | 5 | PRD 验收清单 + 真值表三态（提醒） | [`examples/rulepacks/prd.docs/`](examples/rulepacks/prd.docs/) |
| `art.pixel-basics` | 4 | 素材命名 / 尺寸 / 体积 / 代码引用存在（2 拦截 · 2 提醒） | [`examples/rulepacks/art.pixel-basics/`](examples/rulepacks/art.pixel-basics/) |
| `art.export-budget` | 3 | 导出数量 / 色板 / 清单引用（1 拦截 · 2 提醒） | [`examples/rulepacks/art.export-budget/`](examples/rulepacks/art.export-budget/) |
| `rpg.design-baseline` | 7 | RPG 5 份设计文档（概念含核心循环 / 世界观 / 地图 / 角色 / 数值）→ 6 提醒 + 1 条提示词，不拦发布 | [`examples/rulepacks/rpg.design-baseline/`](examples/rulepacks/rpg.design-baseline/) |

**方法论（4 个）**

| 方法论 | 类型 | 内容 | 来源 |
| --- | --- | --- | --- |
| `steel-frame` v1.0.0 | 门禁型 | 9 条门禁（G-SF-1~9：文档指针 / 文档治理 / 不变量反模式 / i18n 对齐 / 分层方向 / 模块归属 + 测试 / 真实流程 / 变更分级）、10 条红线、1 个零依赖门禁程序（六段 CONFIG 按项目启用） | [`examples/methodologies/steel-frame/`](examples/methodologies/steel-frame/) · [详解](examples/methodologies/steel-frame/docs/规则与脚本详解.md) |
| `game-engineering-methodology` v2.0 | 门禁型 | 26 条门禁（G-*，含真实物理可玩性 BFS、确定性回放、旧数据兜底、美术尺寸契约、音频 QA、触屏优先…）、10 条红线（R1–R10）、1 个零依赖门禁程序（`governance-gates.mjs`）+ 2 个配套脚本模板（`audio-qa.py` / `playability-bfs.mjs`）、踩坑复盘手册 | [`docs/methodology/`](docs/methodology/) · [详解](docs/methodology/规则与脚本详解.md) |
| `export-kit` v1.0.0 | 门禁型（示例） | 2 条门禁 + 2 条红线 + 1 个检查程序模板（演示「方法论自带程序 → `apply` 复制进项目」） | [`examples/methodologies/export-kit/`](examples/methodologies/export-kit/) |
| `rpg-design` v1.0.0 | **指导型**（不是门禁） | RPG 游戏设计指南：世界观 / 地图场景 / 角色 / 剧情任务 / 战斗数值 / 经济 / 美术音频 / 引导 / 存档 / 测试发布；AI 用 `supervision_guidance` 按主题取用；配套可选底线规则包 `rpg.design-baseline` | [`examples/methodologies/rpg-design/`](examples/methodologies/rpg-design/) |

导入自带方法论：

```bash
supervision methodology import examples/methodologies/steel-frame
supervision methodology import docs/methodology            # 游戏方法论 v2.0（26 门禁 / 10 红线 / 1 程序）
supervision methodology import examples/methodologies/export-kit
supervision methodology import examples/methodologies/rpg-design   # 指导型：用 supervision guide 取用
supervision methodology use steel-frame --project <你的项目> --json
supervision methodology apply steel-frame --project <你的项目>   # 复制检查程序进项目 + 命令白名单
```

> 方法论也可以是「项目级」（`scope: "project"` + `project`）——只属于某个项目、其它项目不能绑定；MCP 与 CLI 的导入接口都接受 `scope` / `project`（由调用方 / AI 自行判断）。详见 [docs/rulepack-spec.md §22.4](docs/rulepack-spec.md)。

## 用你自己的项目做监理

1. **登记项目**：看板点「＋ 登记新项目」→ 选文件夹 → 勾选要绑的规则包 / 方法论（可留空）→ 自动生成 `.supervision/project.json`、首次检查并默认装好自动监理钩子；或 `supervision quickstart /path/to/project --examples`。也可以用 MCP / Skill 让 AI 替你登记、绑、查。
2. **自动检查 → 按「怎么改」修**：AI 每改完一次自动跑（钩子 / 盯文件 / MCP 状态补检）；拦截项未清零，钩子会拦住 AI 不让结束回复。看板 / 项目详情实时显示当前问题、检查次数、已解决数。
3. **发布前验收**：项目详情点「做一次验收」或 `supervision gate --project <id> --stage pack|release|export --verify-only`（退出码 0 放行 / 1 拒绝）。**检查通过 ≠ 可以交付**。

## 接入 AI 工具（Skill + MCP）

- **Agent Skill**：仓库内置 `supervision` Skill 的 4 个入口：`.agents/skills/supervision/`（Codex）· `.claude/skills/supervision/`（Claude Code）· `.codebuddy/skills/supervision/`（CodeBuddy）· `.workbuddy/skills/supervision/`（WorkBuddy）——内容同一份，源 `skills/supervision/SKILL.md`，`python3 scripts/sync_agent_skills.py --check` 校验一致。把仓库根目录交给 AI 工具即可发现。
- **MCP**：网页「设置 → AI 助手接入」两步复制（MCP 配置 + 一句话提示词）；仓库根自带 `.mcp.json`；`supervision mcp-config` 输出其它客户端格式。31 个工具覆盖平台全部功能（项目 / 规则包 / 方法论 / 绑定 / 检查 / 验收 / 豁免签核 / 钩子 / 日志…），详见 [docs/mcp.md](docs/mcp.md)。
- 钩子与 MCP 的自动通道、各 Agent 的确认事项（WorkBuddy / Codex 的 `/hooks` 信任、Trae 的本地自动运行）见 [docs/OPERATIONS.md](docs/OPERATIONS.md)。

## 接通后：Agent 主动提议建立监理门禁规则（说清通用级 / 项目级）

接通（MCP 或 Skill）之后，Agent **不要等用户自己提「要查什么」**：先看项目、主动给 2-3 条具体建议、说清层级、用户确认后再动手。这条规则同时写在三处（连上即生效）：MCP `initialize.instructions`（5c / 5d）、`supervision` Skill、设置页「复制给 AI 助手」的话术。

**Agent 的标准动作**

1. **看项目**：`supervision_status`（没项目就问用户要监理哪个目录）；看目录里有什么（docs / 源码 / 素材 / 导出物…），信息不够只问 1-2 个关键问题。
2. **主动给建议**（2-3 条，别一口气全装）：按项目类型从 [docs/rules-catalog.md](docs/rules-catalog.md) 的「怎么选」挑——任意软件默认 `common.anti-patterns` + `prd.docs` 或方法论 `steel-frame`；游戏用 `art.pixel-basics` / `art.export-budget` + `game-engineering-methodology`；做 RPG 没头绪用指导型 `rpg-design`（± `rpg.design-baseline`）；只查这个项目自己的文档 / 脚本 / 命令 → 新建项目级规则包。
3. **每条建议必须带 4 件事**：名字 · 查什么 · 级别（拦 / 提醒 / 待确认）· **层级：通用级 还是 项目级**（以及为什么）。用户没确认前不要 `import` / `create` / `attach`。
4. **动手时在调用里声明层级**：通用级 `scope: "generic"`（缺省）；项目级 `scope: "project"` + `project: "<项目 id>"`。工具返回里的 `scope_label` 就是「通用级」/「项目级」，回复用户时直接复述。
5. **绑完、查完也复述层级**：此后凡是提到规则包 / 方法论，都带上「通用级 / 项目级」。

| | 通用级 `scope: "generic"` | 项目级 `scope: "project"` + `project: "<项目 id>"` |
| --- | --- | --- |
| 放什么 | 跨项目可复用的规范（命名 / 禁用词 / 体积 / 文档 / 素材约定…） | 只查某个项目自己的文档 / 脚本 / 命令 |
| 谁能绑 | 任何项目 | 只有归属的那个项目；别的项目绑定 / 引用会被拒 |
| 自带示例 | 上面 5 个规则包 + 4 个方法论全是通用级 | 无——由 Agent / 用户本地新建（不进仓库） |
| 怎么建 | 导入自带 / 已有规则包；`supervision_rulepack_create` 不传 scope | `supervision_rulepack_create {manifest, fixtures, scope: "project", project: "<项目id>"}` |

**给用户的话术示例**（照这个说）：

> 我给这个项目建议 2 条**通用级**规则（任何项目都能绑）：①《common.anti-patterns》：调试输出 / 硬编码密钥 → 拦截；TODO 无主 / 缺 PRD → 提醒。②《prd.docs》：PRD 验收清单 + 真值表 → 提醒。另外可以给这个项目单独建一条**项目级**规则（只属于本项目）：`docs/API.md` 必须存在 → 拦截。要装哪些？确认后我再绑定。

> 工具实现：MCP `supervision_import_rulepack` / `supervision_rulepack_create` / `supervision_import_methodology` 都接受 `scope` / `project`；`supervision_rulepack_list` / `supervision_methodology_list` 每行带 `scope` / `scope_label` / `project`。详见 [docs/mcp.md §2](docs/mcp.md) 与 [docs/rules-catalog.md](docs/rules-catalog.md)。

## 自己立规矩：规则类型、内置原子与项目级规则包

- **先想清楚层级**：只查这个项目自己的东西 → **项目级**（`scope: "project"` + `project`，只属于它）；跨项目能复用 → **通用级**（`scope: "generic"`，可以进仓库 / 分享）。不要为了「能用」把项目专属规则硬塞进通用级。
- **规则怎么写**（Rulepack v0 的最小例子，项目级）：

```json
{
  "schema": "rulepack/v0",
  "id": "my-app.checks",
  "scope": "project",
  "project": "my-app",
  "name": "my-app 项目检查",
  "version": "1.0.0",
  "targets": ["prd"],
  "rules": [
    {
      "id": "my-app.checks.api_doc",
      "title": "API 文档存在",
      "severity": "block",
      "kind": "builtin",
      "check": { "type": "exists", "paths": ["docs/API.md"] },
      "message": "缺少 docs/API.md",
      "fix": "补 docs/API.md：接口清单 + 字段说明"
    }
  ],
  "fixtures": { "good": ["fixtures/good"], "bad": ["fixtures/bad"] }
}
```

- **选哪种规则类型**（5 种，详见 [docs/rulepack-spec.md](docs/rulepack-spec.md)）：

| kind | 是什么 | 什么时候用 |
| --- | --- | --- |
| `builtin` | 内置原子（11 个：`exists` `text_contains` `forbidden_regex` `naming` `file_size` `png_size` `png_palette` `glob_count` `json_schema` `manifest_refs` `asset_refs`） | 能判就用它——确定性、零依赖、fixtures 会试跑 |
| `command` | 跑项目里一条命令（要 `commands.allow` 白名单；支持 `exit_code` / `json` / `json_file` / `sarif`） | 项目已有检查脚本 / 外部 linter（eslint / semgrep / ruff 的 SARIF 直接读） |
| `script` | 跑规则包自带脚本（需信任） | 规则自带检查程序，跟着规则包走 |
| `llm` | 模型审阅（只给 `warn` / `review`，永不 `block`，默认关） | 只能主观判的项；只作建议 |
| `prompt` | 提示词规则（不是检查；`check.prompt` 写正文，按需出现在 brief） | 要跟 AI 交代「怎么做」的注意事项 / 指引 |

- **带 fixtures 才会 `verified`**：`fixtures/good` 必须 0 条 block 失败且 0 条 error，`fixtures/bad` 至少 1 条失败；没带 fixtures 的 block 规则导入后会自动降级为提醒。
- **建与绑**：MCP `supervision_rulepack_create {manifest, fixtures, scope?, project?}`（或写好目录 `supervision rulepack import <目录|zip>`）→ `supervision_attach {project, rulepacks: ["..."]}` → `supervision_check`。要「整套做法跨项目复用」才写方法论（见 [CONTRIBUTING.md](CONTRIBUTING.md) / [docs/rulepack-spec.md](docs/rulepack-spec.md)）。

## 界面

| 我的项目 `/`（Agent 连接 + 项目卡片与漏斗） | 项目详情 `/project/<id>`（问题 / 发布前验收 / 控制台 / 在查什么 / 日志） |
| --- | --- |
| ![看板](docs/screenshots/home.png) | ![项目详情](docs/screenshots/project.png) |
| **登记新项目 `/register`** | **监理库 `/rulepacks`**（规则包 / 方法论 · 通用级 / 项目级） |
| ![登记](docs/screenshots/register.png) | ![监理库](docs/screenshots/library.png) |
| **设置 `/settings`** | 首次引导（一键体验示例） |
| ![设置](docs/screenshots/settings.png) | ![引导](docs/screenshots/onboarding.png) |

## 常用命令

```bash
supervision demo                       # 示例工作区（~/.supervision/demo）
supervision add <path> [--rulepacks a,b] / remove / list / quickstart [--examples]
supervision check [--project P] [--lane id|--all] [--json]
supervision gate  [--project P] [--stage pack|release|export] [--verify-only] [--json]
supervision report / insights / doctor / waive / signoff / journal / baseline show|update|clear / relocate <id> <新路径> / brief [--full] / guide [query|--id <id>]
supervision rulepack test|import|export|list|show|remove|share|browse|pull
supervision methodology import|list|show|apply|use|unuse|matrix|remove
supervision start / serve [--watch] / watch [--all] / daemon install|uninstall|status
supervision hooks install|uninstall / ci-template / agent-hooks install|status|uninstall
supervision mcp / mcp-config / config / keygen
```

全部子命令支持 `--json`。命令全集与排障见 [docs/OPERATIONS.md](docs/OPERATIONS.md)。

## 仓库结构

```
supervision/            # Python 包（cli / engine / gate / rulepack / methodology / watcher / server + pages / mcp_server / checks / llm …）
schemas/                # Rulepack v0 JSON Schema（包里有一份同字节副本）
examples/               # 示例规则包（5）+ 示例方法论（steel-frame / export-kit / rpg-design 指导）+ 示例项目（pixel-quest / tiny-farm）
docs/methodology/       # 通用游戏研发方法论 v2.0（同时是 Agent Skill）
docs/                   # rules-catalog（通用规则总览，自动生成）/ CONFIGURE / OPERATIONS / mcp / rulepack-spec / ARCHITECTURE / screenshots
skills/supervision/     # supervision Skill 源文件（同步到 .agents / .claude / .codebuddy / .workbuddy）
scripts/                # gen_rules_catalog.py · check_examples.py · sync_agent_skills.py · check_repo_hygiene.py · smoke_mcp.py · bench.py
tests/                  # pytest：原子 / 协议 / 工作台 API / 浏览器走查 / 自动监理 / 端到端
.github/                # CI（ubuntu 3.10/3.11/3.12 + macos + windows）· Issue / PR 模板 · Release 打包
start.sh / start.bat / start.command   # 启动脚本（找 Python → 预检 → 启动看板）
```

## 开发与测试

```bash
pip install -e . pytest
python -m pytest -q -m "not slow"          # CI 同款（三平台矩阵见 .github/workflows/ci.yml）
python scripts/smoke_mcp.py                # MCP 协议自测
python scripts/sync_agent_skills.py --check  # 4 个 Agent Skill 入口一致
python scripts/check_examples.py           # 自带通用规则包 / 方法论验收（通用级 / 无项目字段 / 规则完整 / fixtures）
python scripts/gen_rules_catalog.py --check  # docs/rules-catalog.md 与仓库同步
python scripts/check_repo_hygiene.py       # 仓库卫生门禁（无本机绝对路径 / 密钥模式 / 私密信息）
```

## 参与贡献与治理

- 怎么贡献（提 Issue / 提规则包或方法论 / 改代码 / 跑门禁）：[CONTRIBUTING.md](CONTRIBUTING.md)
- 维护机制（维护者职责、审核标准、合并条件、发版与版本号规则）：[GOVERNANCE.md](GOVERNANCE.md)
- 安全问题私下报告：[SECURITY.md](SECURITY.md) · 社区准则：[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- 变更记录：[CHANGELOG.md](CHANGELOG.md)

**贡献门禁（每次 PR 都会跑）**：三平台测试矩阵 · 示例规则包 / 方法论验收 · 通用规则目录同步（`gen_rules_catalog.py --check`）· 仓库卫生检查 · Skill 入口一致性。规则包 / 方法论类贡献额外要求：带 fixtures、写清版本号与适用级别（通用级 / 项目级）。

## 设计边界

- 方法论导入是结构化解析（表格 `G-*` / `R*`、`scripts/`、规则文件）；纯散文只进审计清单（可选 LLM 抽草稿，标注待确认）。模板脚本需按项目改 CONFIG。
- LLM 评审只给建议（`warn` / `review`），默认关闭，不能单独作为拦截。
- `review` 默认不阻断验收（规则包可设 `gate.require_review` 分段启用）。
- 分享签名是本地 HMAC（非 PKI）；规则包只收 JSON。
- 浏览器走查测试依赖 Playwright + 本机 Chrome（缺失自动 skip）；`daemon` 常驻服务支持 macOS / Linux（Windows 无 daemon，但 CLI / 看板 / 钩子跨平台可用）。
- 只读被监理项目：除登记时写 `.supervision/project.json` 与（可选的）钩子配置外，不修改项目任何文件。

## License

[MIT](LICENSE)

