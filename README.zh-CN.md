<div align="center">

# mda-product-design

**基于 MDA（机制-动态-美学）框架的软件产品体验诊断、反机制排雷与 AI 人机协作逆向设计 Skill**

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-0A66C2?style=flat-square)](./SKILL.md)
[![Architecture](https://img.shields.io/badge/上下文架构-渐进式披露-10B981?style=flat-square)](#目录结构与上下文经济学)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square)](https://opensource.org/licenses/MIT)

[English](./README.md) | **简体中文**

</div>

---

## 为什么需要 `mda-product-design`？

在软件与 AI 产品开发中，团队极易陷入**“功能驱动的正向堆砌（M -> D -> A）”**：看到竞品有某个配置开关就照搬、把后端数据库表结构直接平铺成前端巨型表单，或是引入一个乱抢视口焦点、难以一键撤销的 AI Agent。最终导致功能越来越多（M 膨胀），工作流处处断流（D 失控），用户只剩下认知过载与焦躁感（A 崩塌）。

本 Skill 将游戏设计领域经典的 **MDA 框架**（Mechanics-Dynamics-Aesthetics，由 Robin Hunicke 等人提出）泛化并工程化，赋予 AI Agent 一套严谨的产品设计与体验审计工作流：

1. **新特性逆向推导 (`A -> D -> M`)**：先锚定情绪与体感宪法（A），再设计运行时的核心反馈循环（D），最后推导最小化的正交底层机制（M）。
2. **存量产品病灶诊断 (`M -> D -> A`)**：顺着用户抱怨的卡顿、臃肿或挫败感，逆向揪出源码、状态机或交互规则中的**反机制（Anti-Mechanics）**，输出可量化验收的 P0 / P1 重构清单。
3. **AI Agent 人机协作专项治理**：内置行内补全、对话双栏、空间多维画布、后台自主任务四大 AI 模态的控制权边界、防碰撞寻址与单步原子撤销（`Cmd+Z`）检核标准。

---

## 核心特性

- **兼容 Monorepo 的浅层侦察（Shallow Recon）**：进入代码库后先轻量扫描清单配置与顶层目录树（遇到 `apps/*`、`packages/*` 等 Monorepo 自动下探至子包模块目录，严控上下文体积不提前读全量源码）；无代码环境自动降级为“概念/PRD 模式”。
- **原生控件优先的两轮收敛提问（`Smart Skip` + 直出逃生阀）**：拒绝一上来输出万字空泛报告。优先调用宿主原生结构化提问卡片（无控件时回退至紧凑 `2-3 行判断 + A/B/C/D 选项` 文本），已知维度自动跳步，同时兼容 Subagent 后台与一步直出指令。
- **全品类软件普适校准**：覆盖 6 大软件原型，精准区分哪些场景必须“消除微摩擦”（如创作与生产力工具），哪些场景必须保留**“有益阻力（Productive Friction）”**（如金融/SaaS 高危操作确认、深度学习心流挑战）。
- **渐进式披露（Progressive Disclosure）**：主控 `SKILL.md` 保持在 100 行左右的高密度指令，3 份领域参考词典（`references/`）仅在 Phase 3 从技能根目录按需挂载，最大化节省 Token 预算并聚焦模型注意力。

---

## 四阶段工作流

```mermaid
flowchart LR
    P1["Phase 1: 浅层侦察<br/>识别软件原型与核心模块"] --> P2["Phase 2: 渐进收敛 (<=2轮)<br/>A/B/C/D 选定透镜与局部靶区"]
    P2 --> P3["Phase 3: 靶向深读<br/>读取局部源码 + 按需挂载参考库"]
    P3 --> P4["Phase 4: MDA 深度推演<br/>四问门禁审计 + P0/P1 落地规格"]
```

### 四大设计维度的 MDA 透镜映射

经典 MDA 中的 Aesthetics 指的是**情绪共鸣与主观体感**，而非单纯的美工配色。无论选择哪个切入方向，Skill 均强制建立严密的三层因果链：

| 切入设计方向 | M - 底层机制透镜 (规则与代码契约) | D - 运行时动态透镜 (交互涌现行为) | A - 目标美学透镜 (主观情绪共鸣) |
| :--- | :--- | :--- | :--- |
| **A. 视觉与感官设计** | 语义色彩/排版 Token、对比度层级、动效阻尼曲线、骨架屏 | 视觉动线牵引、信息降噪节奏、感知延迟、状态可读性 | **感官愉悦 (Sensation)**、空间秩序与呼吸感、专业信任 |
| **B. 交互与流转设计** | 触发热区与快捷键、模态/非模态容器、防呆吸附、乐观更新 | 高频微循环步长、渐进式结构化、误操作恢复路径 | **无压心流 (Flow)**、直觉跟手度、**掌控感 (Agency)** |
| **C. 功能与系统设计** | 核心数据 Schema、正交原语拆分、状态流转边界、风控契约 | 原语组合涌现的高阶工作流 vs. 死胡同/反机制闭环 | **表达自由 (Expression)**、**探索发现**、长期留存动力 |
| **D. AI 人机协作专项** | 焦点/视口互斥锁、风险分级审批闸门、三阶段流式状态机、原子撤销 | 异步并行协奏、意图虚影预告与平滑接管、零成本反悔循环 | 主权边界感、**校准后的信任感**、零防备试错安全感 |

---

## 目录结构与上下文经济学

```text
mda-product-design/
├── SKILL.md                                 # [主控入口] 四阶段推理流、原生提问契约、四问审计红线
├── references/                              # [按需加载] 仅在 Phase 3 命中对应场景时从技能根目录读取
│   ├── software-archetypes.md               # 6 大软件原型映射矩阵（内容媒体/社交协同/B2B SaaS/教育习惯/创作工具/原生游戏）
│   ├── ai-agent-collaboration.md            # 全模态 AI Agent 协作机制库（Copilot/Chat双栏/空间画布/后台自主 Agent）
│   └── output-templates.md                  # 标准化交付模板（《存量体验诊断报告》与《新特性逆向设计规格单》）
├── evals/                                   # [质量基准] 触发与输出回归评测集（不消耗 Agent 运行时上下文）
│   ├── eval_queries.json                    # 20 条中英文正负触发用例（含近义防误触负例）
│   └── evals.json                           # 3 大典型场景端到端评测用例与客观校验断言
├── README.md                                # 英文仓库说明（不消耗 Agent 运行时上下文）
└── README.zh-CN.md                          # 简体中文仓库说明
```

---

## 安装指南

### 方式一：通过 `skills` CLI 跨平台安装（推荐，支持 75+ 编程智能体）

一套命令通配 **Claude Code、OpenAI Codex、Cursor、Gemini CLI、GitHub Copilot、Windsurf、OpenCode、Cline、Roo Code** 等主流工具：

```bash
# 交互式安装到当前项目（可勾选目标智能体）
npx skills add damon028/mda-product-design

# 全局安装（-g，所有项目可用），或通过 -a 指定单个智能体
npx skills add damon028/mda-product-design -g
npx skills add damon028/mda-product-design -g -a claude-code
```

### 方式二：Gemini CLI 原生命令安装

```bash
# 默认安装到当前用户全局，或添加 --scope workspace 仅安装到当前工作区
gemini skills install https://github.com/damon028/mda-product-design.git
gemini skills install https://github.com/damon028/mda-product-design.git --scope workspace

# 本地开发软链接模式（实时生效）
gemini skills link /path/to/mda-product-design
```

### 方式三：按智能体目录直接 Git 克隆或软链接

本仓库严格遵循开放的 [Agent Skills 规范](https://agentskills.io)，可直接克隆或软链接至各主流编程智能体的技能目录：

| 编程智能体 | 项目级路径（仅当前仓库生效） | 全局路径（本机所有项目生效） |
| :--- | :--- | :--- |
| **Claude Code** | `.claude/skills/mda-product-design` | `~/.claude/skills/mda-product-design` |
| **OpenAI Codex** | `.agents/skills/mda-product-design` *(或 `.codex/skills/...`)* | `~/.agents/skills/mda-product-design` *(或 `~/.codex/skills/...`)* |
| **Cursor** | `.cursor/skills/mda-product-design` *(同时兼容读取 `.agents/skills/` 与 `.claude/skills/`)* | `~/.cursor/skills/mda-product-design` |
| **GitHub Copilot / VS Code** | `.github/skills/mda-product-design` *(同时兼容读取 `.agents/skills/` 与 `.claude/skills/`)* | `~/.copilot/skills/mda-product-design` |
| **Gemini CLI** | `.gemini/skills/mda-product-design` *(或 `.agents/skills/...`)* | `~/.gemini/skills/mda-product-design` *(或 `~/.agents/skills/...`)* |
| **Windsurf** | `.windsurf/skills/mda-product-design` | `~/.codeium/windsurf/skills/mda-product-design` |
| **OpenCode** | `.opencode/skills/mda-product-design` *(或 `.agents/skills/...`)* | `~/.config/opencode/skills/mda-product-design` |
| **Cline / Roo Code** | `.cline/skills/mda-product-design` / `.roo/skills/mda-product-design` | `~/.agents/skills/mda-product-design` |

> **多工具共用技巧：** 将本仓库放入 `~/.agents/skills/mda-product-design`（全局）或 `.agents/skills/mda-product-design`（项目级），即可同时被 **Codex、Cursor、GitHub Copilot、Gemini CLI、OpenCode 与 Cline** 自动识别；再向 `~/.claude/skills/` 建一条软链接即可实现全平台单一真源。

```bash
# 示例：Git 克隆安装（可将 ~/.claude/skills 替换为上表任意目录）
mkdir -p ~/.claude/skills
git clone https://github.com/damon028/mda-product-design.git ~/.claude/skills/mda-product-design

# 或从本地检出目录建立多智能体软链接（一处更新，全局同步）
ln -sfn /path/to/mda-product-design ~/.claude/skills/mda-product-design
ln -sfn /path/to/mda-product-design ~/.agents/skills/mda-product-design
```

---

## 升级指南

- **通过 `skills` CLI 升级：**
  ```bash
  # 检查上游更新，并升级当前项目或全局（-g）已安装的技能
  npx skills check
  npx skills update mda-product-design
  npx skills update -g mda-product-design
  ```
- **通过 Gemini CLI 升级：**
  ```bash
  # 重新执行安装覆盖（或在 ~/.gemini/skills/mda-product-design 内执行 git pull，随后在会话中输入 /skills reload）
  gemini skills install https://github.com/damon028/mda-product-design.git
  ```
- **通过 Git 克隆或软链接升级：**
  ```bash
  # 直接克隆目录拉取最新提交（将路径替换为你实际安装的智能体目录）
  git -C ~/.claude/skills/mda-product-design pull --ff-only
  git -C ~/.agents/skills/mda-product-design pull --ff-only

  # 软链接模式：只需在本地源仓库拉取一次，所有关联智能体即刻同步
  git -C /path/to/mda-product-design pull --ff-only
  ```

---

## 卸载指南

- **通过 `skills` CLI 卸载：**
  ```bash
  # 卸载项目级或全局（-g）安装的技能
  npx skills remove mda-product-design
  npx skills remove -g mda-product-design
  ```
- **通过 Gemini CLI 卸载：**
  ```bash
  gemini skills uninstall mda-product-design
  ```
- **手动移除目录或软链接：**
  ```bash
  # 按实际安装的全局目录删除（软链接与克隆目录均适用）
  rm -rf ~/.claude/skills/mda-product-design
  rm -rf ~/.agents/skills/mda-product-design
  rm -rf ~/.codex/skills/mda-product-design
  rm -rf ~/.cursor/skills/mda-product-design
  rm -rf ~/.copilot/skills/mda-product-design
  rm -rf ~/.codeium/windsurf/skills/mda-product-design
  rm -rf ~/.config/opencode/skills/mda-product-design

  # 或从业务仓库根目录清理项目级技能目录
  rm -rf .claude/skills/mda-product-design .agents/skills/mda-product-design
  ```

---

## 使用示例

安装完成后，在任意项目根目录或产品讨论会话中直接用自然语言唤起即可：

### 场景 1：对现有代码库进行体验病灶排查
> *“用 MDA 框架帮我诊断一下当前项目的设计，目前用户反馈新建和整理内容的操作太重、容易打断思路。”*

Agent 会自动执行浅层目录扫描，并用紧凑的 `A/B/C/D` 选项列出你项目中真实存在的模块供你点选，随后深入对应源码定位反机制。

### 场景 2：治理 AI Agent 接入后的控制权冲突
> *“请启动 `mda-product-design`，重点排查我们编辑器里 AI 实时写入节点时的交互机制——现在 AI 经常抢视口焦点，而且按 `Cmd+Z` 要撤回几十次。”*

### 场景 3：从 0 到 1 逆向推导新特性 (`A -> D -> M`)
> *“我想为一款语言学习 App 设计‘每日练习与持续激励’模块，不想做成俗套的积分打卡排行榜，请用 MDA 逆向设计法带我推导。”*

---

## 开源协议

基于 [MIT License](https://opensource.org/licenses/MIT) 协议开源。
