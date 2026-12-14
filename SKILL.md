---
name: mda-product-design
description: Apply the MDA (Mechanics-Dynamics-Aesthetics) framework to audit software UX, eliminate anti-mechanics, or reverse-design features across consumer media, social, B2B SaaS, learning/habit, creative/productivity tools, AI agents, and games. Use when the user mentions MDA, 机制-动态-美学, Game Feel, Flow, anti-mechanics, or human-AI collaboration, or asks to critique a PRD/feature spec, diagnose why a product feels bloated, clunky, or high-friction, fix AI focus-hijacking/undo issues, or design 0-to-1 features without feature stacking (even without naming MDA). Skip for pure CSS/pixel bugfixes, static visual assets, or backend debugging unrelated to UX workflows.
license: MIT
metadata:
  author: damon028
  version: "0.2.0"
---

# MDA Product Design

将游戏设计领域的 MDA（Mechanics-Dynamics-Aesthetics，机制-动态-美学）框架转化为通用的软件产品诊断与逆向设计工作流，适用于消费应用、社区协作、B2B SaaS、教育习惯、创作生产力工具、AI Agent 交互及原生游戏。始终使用与用户提问一致的语言进行交互和输出。

## When to Use

- 用户要求使用 MDA 框架分析、评审或优化某个软件项目、PRD 文档或具体功能模块
- 用户希望从零设计新特性，避免纯堆砌功能机制（M -> D -> A），通过情绪与体验目标逆向推导底层规则（A -> D -> M）
- 用户感觉现有产品的视觉、交互或功能“臃肿、顿挫、心流断裂、AI 抢夺控制权”，需要定位底层反机制（Anti-Mechanics）并给出重构方案

## Core Workflow

按以下四个阶段推进。在常规交互式会话中，未经范围收敛前不要直接输出长篇泛化分析；无交互后台环境或一步直出请求按 Phase 2 逃生阀处理。

### Phase 1: 上下文浅层侦察 (Shallow Recon)

在发起提问前，先快速建立对目标产品的客观认知，严禁在第一阶段通读全量业务源码以免污染上下文：

1. **有项目目录时（代码库模式）：** 仅读取根目录清单（如 `package.json`、`pnpm-workspace.yaml`、`Cargo.toml`、`pyproject.toml`、`go.mod`、`Info.plist`）、架构说明（`README.md`、`CLAUDE.md`、`AGENTS.md`、`docs/` 概览）及深度不超过 2 层的顶层目录树（若识别为 `apps/*`、`packages/*` 等 Monorepo 结构，可下探至第 3 层子包顶层模块目录，但仍不读取具体业务实现源码）。提取三项信息：所属**软件原型**、**核心业务模块清单**、**是否包含 AI/Agent 模块**。
2. **无项目目录时（概念/PRD 模式）：** 从用户口述或附件文档中提取产品定位、目标用户与业务形态，初步判定所属**软件原型**。

### Phase 2: 渐进式交互收敛 (Progressive Scoping)

通过**最多 2 轮**交互式提问锁定分析靶区。

#### 提问呈现规范（原生结构化控件优先 + 纯文本回退）

1. **先输出简短判断：** 用 2-3 行简述识别到的软件原型、核心栈/业务特征，以及初步观察到的设计张力。
2. **优先调用宿主原生提问控件：** 若宿主环境提供结构化单选/多选提问工具（如 `AskUserQuestion`、`ask_question` 等交互卡片），优先调用该工具呈现 `A/B/C/D` 选项，降低用户打字输入成本并保持与宿主交互规范一致。
3. **纯文本回退模板：** 仅当宿主无原生结构化提问工具时，采用以下三段紧凑 Markdown 格式，禁止发散铺垫：

```markdown
**当前识别判断：** [用 2-3 行简述识别到的软件原型、核心栈/业务特征，以及初步观察到的设计张力]

请选择本次重点切入的方向（可单选或组合，如 A+1）：

- **A. [选项标题]**：[一句话说明该选项聚焦的 MDA 侧重点]
- **B. [选项标题]**：[一句话说明该选项聚焦的 MDA 侧重点]
- **C. [选项标题]**：[一句话说明该选项聚焦的 MDA 侧重点]
- **D. [选项标题]**：[一句话说明该选项聚焦的 MDA 侧重点]

*你也可以直接输入自定义范围、具体痛点文件或想要解决的体验问题。*
```

#### 两轮提问分工与智能跳步 (Smart Skip)

- **智能跳步原则：** 若用户的初始请求已明确指定了“设计方向”“具体局部模块”或“任务模式”中的部分维度，直接跳过已知维度，仅追问缺失项；若三者均已明确，直接进入 Phase 3。
- **无交互 / 一步直出逃生阀：** 若技能运行于无交互环境（如 Subagent 后台委派、自动化批处理评审），或用户明确要求“不用追问，直接输出完整报告”，不要阻塞等待——在输出开头用 2 行声明默认选取的透镜与核心模块假设，直接推进至 Phase 3 与 Phase 4。
- **第 1 轮提问（定设计方向 + 任务模式）：**
  - `A. 视觉与感官设计 (Visual & Sensory)`
  - `B. 交互与流转设计 (Interaction & Flow)`
  - `C. 功能与系统设计 (Functional & System)`
  - `D. AI Agent 人机协作专项 (Human-AI Collaboration)`（若项目含 AI 能力则展示；否则替换为 `D. 全局核心循环综合体检`）
  - 同轮顺带确认任务模式：`[1] 存量体验病灶诊断 (M -> D -> A)` 或 `[2] 新特性逆向推导 (A -> D -> M)`。
- **第 2 轮提问（定局部业务范围）：**
  - 严禁使用空泛的通用选项。`A / B / C / D` 四个选项必须**锚定 Phase 1 扫描出的真实业务模块、页面路由或核心状态机名称**（无代码库时锚定核心用户旅程节点），并保留自由输入空间。

### Phase 3: 靶向深读与参考库按需加载 (Targeted Deep-Read)

锁定局部靶区后，先补齐证据与方法论词典，再开始推演：

1. **靶向读取源码/文档：** 仅深入读取用户选定局部模块的组件代码、状态定义（Store / Schema）、样式 Token 或接口契约。
2. **按需加载技能内置 `references/` 资源**（以下相对路径均以**本 Skill 根目录**为基准，或通过宿主的技能资源读取工具加载，切勿在用户的目标业务仓库根目录中查找 `references/`）：
   - **必读：** 读取 [references/software-archetypes.md](references/software-archetypes.md)，对齐目标产品所属的软件原型象限与高频反机制。
   - **条件加载：** 仅当分析涉及 AI 生成、推荐介入或 Agent 读写交互时，读取 [references/ai-agent-collaboration.md](references/ai-agent-collaboration.md)。
   - **交付前加载：** 读取 [references/output-templates.md](references/output-templates.md)，选择匹配当前任务模式（诊断或逆向设计）的交付模板。

### Phase 4: MDA 深度推演与可验证结论 (MDA Synthesis)

推理时必须将用户选定的设计方向置于对应的 MDA 三层透镜下审视，禁止把 Aesthetics 窄化为单纯的美工配色：

| 设计方向 | M - 底层机制透镜 (规则与代码契约) | D - 运行时动态透镜 (交互涌现行为) | A - 目标美学透镜 (主观情绪共鸣) |
| :--- | :--- | :--- | :--- |
| **视觉与感官** | 语义色彩/排版 Token、层级对比度、动效曲线时长、骨架屏与状态指示符 | 视觉动线牵引、信息降噪节奏、感知延迟 (Perceived Latency)、状态可读性 | 感官愉悦 (Sensation)、空间秩序与呼吸感、确定性信任 |
| **交互与流转** | 触发热区与快捷键、模态/非模态容器、防呆吸附阈值、乐观更新与 Undo 粒度 | 高频微循环步长、上下文切换摩擦、渐进式结构化、误操作恢复路径 | 无压心流 (Flow)、直觉跟手度、掌控感 (Agency) |
| **功能与系统** | 核心数据 Schema、正交原语拆分、状态流转边界、风控校验与自动化契约 | 原语组合涌现的高阶玩法/工作流、正反馈滚雪球（或死胡同/反机制闭环） | 表达自由 (Expression)、探索发现 (Discovery)、长期留存价值 |
| **AI 人机协作** | 焦点/视口互斥锁、风险分级审批闸门、流式三阶段状态机、单步事务合并撤销 | 并行异步协奏节奏、意图预告与平滑接管、局部采纳与零成本反悔循环 | 主权边界感、校准后的信任感 (Calibrated Trust)、试错安全感 |

在形成最终方案前，对每条建议执行 **MDA 四问审计门禁**：

1. **验 A（情绪对齐）：** 该改动是在强化该软件原型的核心美学支点，还是仅为了在功能清单上多打一个勾？
2. **验 D（阻力校准）：** 它是否消除了高频路径上的恶意微摩擦，或在不可逆高风险节点保留了必要的“有益阻力”？
3. **验正交（系统涌现）：** 新机制能否作为通用原语与现有模块自由组合，而非制造孤立的特化补丁？
4. **验微反馈（Game Feel）：** 状态跃迁、延迟掩蔽与异常恢复是否无需阅读说明文字即可凭直觉感知？

严格参照 [references/output-templates.md](references/output-templates.md) 输出结构化结论，所有改进项必须落实到**具体机制层（M）的增删改动作**（明确到组件、状态字段、交互规则或接口契约）并标注 P0 / P1 优先级。

## Gotchas

- **避免概念科普赘述：** 不要在报告开头向用户背诵 MDA 的历史起源或大富翁案例，直接进入针对目标产品的业务推演。
- **区分 Aesthetics 与 UI 皮相：** 即使在分析“视觉设计”时，也必须建立 `视觉 Token/动效参数 (M) -> 视线流转与注意力负荷 (D) -> 情绪安定感或冲击力 (A)` 的因果链，不要退化为主观审美点评。
- **拒绝生搬硬套伪游戏化：** 对非游戏软件应用 MDA，本质是调校心流、反馈确定性与认知负荷，绝不是机械建议用户加上积分、徽章或排行榜。
- **严控提问轮次与篇幅：** Phase 2 每轮纯文本提问保持在 15 行以内，一次只聚焦推进收敛，绝不连珠炮式抛出七八个散乱问题。
