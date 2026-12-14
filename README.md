<div align="center">

# mda-product-design

**An Agent Skill for Software UX Diagnosis, Anti-Mechanics Auditing, and Human-AI Workflow Reverse Design**

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-0A66C2?style=flat-square)](./SKILL.md)
[![Architecture](https://img.shields.io/badge/Context-Progressive_Disclosure-10B981?style=flat-square)](#repository-structure)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square)](https://opensource.org/licenses/MIT)

**English** | [简体中文](./README.zh-CN.md)

</div>

---

## Why `mda-product-design`?

Most software teams fall into **forward feature stacking (`Mechanics -> Dynamics -> Aesthetics`)**: copying competitor controls, exposing raw database schemas as forms, or bolting on AI agents that hijack user focus. The result is feature bloat, broken flow, and cognitive overload.

Adapted from the classic game design **MDA Framework** (Robin Hunicke, Marc LeBlanc, Robert Zubek), `mda-product-design` equips coding and product agents with a structured, context-aware workflow to:

1. **Reverse-Design New Features (`A -> D -> M`)**: Define the target emotional state first, engineer the runtime feedback loops second, and specify minimal orthogonal primitives last.
2. **Audit Existing Products (`M -> D -> A`)**: Trace UX friction back to underlying code rules, state machines, and anti-mechanics, outputting verifiable P0/P1 refactoring tasks.
3. **Tame AI Agent Collaboration**: Enforce viewport/focus mutexes, semantic placement, risk-tiered approval gates, and turn-scoped atomic undo (`Cmd+Z`) across AI interfaces.

---

## Key Highlights

- **Codebase & Monorepo-Aware Shallow Recon**: Scans manifests, docs, and top-level directory trees first (up to depth 3 for `apps/*` / `packages/*` monorepos, without reading full business source upfront) to ground options in your actual modules—or degrades gracefully to PRD/concept mode.
- **Compact 2-Round Scoping (`Smart Skip` + One-Shot Escape Hatch)**: Never dumps generic essays upfront. Prefers the host agent's native structured question UI when available (falling back to a crisp `2-3 line diagnosis + A/B/C/D options` Markdown block) in at most 2 turns, with automatic smart-skip and a non-interactive one-shot escape hatch.
- **Cross-Archetype Calibration**: Distinguishes between eliminating micro-friction (Creative/Productivity tools) and preserving **productive friction** (Fintech/B2B SaaS confirmation gates, Learning mastery loops).
- **Progressive Disclosure Token Economy**: Keeps the core `SKILL.md` around 100 lines and loads domain dictionaries (`references/`) strictly on demand from the skill root.

---

## How It Works

```mermaid
flowchart LR
    P1["Phase 1: Shallow Recon<br/>Identify Archetype & Modules"] --> P2["Phase 2: Scoping (<= 2 Turns)<br/>A/B/C/D Lens & Target Module"]
    P2 --> P3["Phase 3: Targeted Deep-Read<br/>Module Source + On-Demand Refs"]
    P3 --> P4["Phase 4: MDA Synthesis<br/>4-Question Gate & P0/P1 Spec"]
```

### The Four Design Lenses

Classic MDA defines *Aesthetics* as **emotional resonance**, not superficial UI styling. Regardless of which entry direction you pick, the skill enforces a strict causal chain:

| Design Lens | M - Mechanics (Rules & Code) | D - Dynamics (Runtime Behavior) | A - Aesthetics (User Experience) |
| :--- | :--- | :--- | :--- |
| **A. Visual & Sensory** | Semantic tokens, contrast hierarchy, easing curves, skeletons | Eye-tracking flow, noise reduction, perceived latency | Tactile **Sensation**, spatial breathing room, trust |
| **B. Interaction & Flow** | Hitboxes, hotkeys, modal/non-modal containers, optimistic updates | Micro-loop step count, progressive formalization, error recovery | Effortless **Flow**, responsiveness, user **Agency** |
| **C. Functional & System** | Data schemas, orthogonal primitives, state boundaries | Emergent high-order workflows vs. dead-end anti-mechanics | Creative **Expression**, **Discovery**, long-term retention |
| **D. Human-AI Collaboration** | Focus/viewport locks, risk gates, 3-phase streaming, atomic undo | Parallel async co-op, intent preview, zero-cost rollback | Spatial sovereignty, **Calibrated Trust**, safe experimentation |

---

## Repository Structure

```text
mda-product-design/
├── SKILL.md                                 # Core engine: 4-phase workflow, lens routing & 4-question gate
├── references/                              # Loaded strictly on demand from skill root during Phase 3
│   ├── software-archetypes.md               # 6 software archetypes (Media, Social, SaaS, Learning, Creative, Games)
│   ├── ai-agent-collaboration.md            # 4 AI modalities (Inline Copilot, Chat/Artifact, Spatial Canvas, Background)
│   └── output-templates.md                  # Standardized M->D->A Audit Report & A->D->M Reverse Spec templates
├── evals/                                   # Trigger & output quality benchmarks (not loaded at runtime)
│   ├── eval_queries.json                    # 20 positive & near-miss negative trigger evaluation queries
│   └── evals.json                           # End-to-end workflow test cases with verifiable assertions
├── README.md                                # English documentation (not loaded into agent runtime context)
└── README.zh-CN.md                          # Simplified Chinese documentation
```

---

## Installation

### Option 1: Universal `skills` CLI (Recommended — 75+ Coding Agents)

Works out of the box across **Claude Code, OpenAI Codex, Cursor, Gemini CLI, GitHub Copilot, Windsurf, OpenCode, Cline, Roo Code**, and more:

```bash
# Interactive project-level install (prompts you to pick target agents)
npx skills add damon028/mda-product-design

# Global install across all projects (-g), optionally targeting a specific agent (-a)
npx skills add damon028/mda-product-design -g
npx skills add damon028/mda-product-design -g -a claude-code
```

### Option 2: Gemini CLI (Native Commands)

```bash
# Install globally for your user account (default) or restrict to current workspace
gemini skills install https://github.com/damon028/mda-product-design.git
gemini skills install https://github.com/damon028/mda-product-design.git --scope workspace

# Or link a local checkout via symlink for live edits
gemini skills link /path/to/mda-product-design
```

### Option 3: Direct Git Clone / Symlink per Coding Agent

Because `mda-product-design` follows the open [Agent Skills Specification](https://agentskills.io), you can clone or symlink the folder directly into any agent's skill directory:

| Coding Agent | Project Path (Repo-Scoped) | Global Path (User-Scoped) |
| :--- | :--- | :--- |
| **Claude Code** | `.claude/skills/mda-product-design` | `~/.claude/skills/mda-product-design` |
| **OpenAI Codex** | `.agents/skills/mda-product-design` *(or `.codex/skills/...`)* | `~/.agents/skills/mda-product-design` *(or `~/.codex/skills/...`)* |
| **Cursor** | `.cursor/skills/mda-product-design` *(also reads `.agents/skills/` & `.claude/skills/`)* | `~/.cursor/skills/mda-product-design` |
| **GitHub Copilot / VS Code** | `.github/skills/mda-product-design` *(also reads `.agents/skills/` & `.claude/skills/`)* | `~/.copilot/skills/mda-product-design` |
| **Gemini CLI** | `.gemini/skills/mda-product-design` *(or `.agents/skills/...`)* | `~/.gemini/skills/mda-product-design` *(or `~/.agents/skills/...`)* |
| **Windsurf** | `.windsurf/skills/mda-product-design` | `~/.codeium/windsurf/skills/mda-product-design` |
| **OpenCode** | `.opencode/skills/mda-product-design` *(or `.agents/skills/...`)* | `~/.config/opencode/skills/mda-product-design` |
| **Cline / Roo Code** | `.cline/skills/mda-product-design` / `.roo/skills/mda-product-design` | `~/.agents/skills/mda-product-design` |

> **Tip:** Installing once into `~/.agents/skills/mda-product-design` (global) or `.agents/skills/mda-product-design` (project) automatically serves **Codex, Cursor, GitHub Copilot, Gemini CLI, OpenCode, and Cline** simultaneously. Expose it to Claude Code via a symlink into `~/.claude/skills/`.

```bash
# Example: Global Git clone (replace ~/.claude/skills with any target directory above)
mkdir -p ~/.claude/skills
git clone https://github.com/damon028/mda-product-design.git ~/.claude/skills/mda-product-design

# Or symlink a single local checkout across multiple agents
ln -sfn /path/to/mda-product-design ~/.claude/skills/mda-product-design
ln -sfn /path/to/mda-product-design ~/.agents/skills/mda-product-design
```

---

## Updating

- **Via `skills` CLI:**
  ```bash
  # Check for upstream updates, then upgrade project-scoped or global (-g) installs
  npx skills check
  npx skills update mda-product-design
  npx skills update -g mda-product-design
  ```
- **Via Gemini CLI:**
  ```bash
  # Re-run install from GitHub (or `git pull` inside ~/.gemini/skills/mda-product-design, then run `/skills reload` in session)
  gemini skills install https://github.com/damon028/mda-product-design.git
  ```
- **Via Git Clone or Symlink:**
  ```bash
  # Direct Git clone (point -C to your agent's skill folder)
  git -C ~/.claude/skills/mda-product-design pull --ff-only
  git -C ~/.agents/skills/mda-product-design pull --ff-only

  # Symlinked local checkout: pull once in the source repo to update all linked agents
  git -C /path/to/mda-product-design pull --ff-only
  ```

---

## Uninstallation

- **Via `skills` CLI:**
  ```bash
  # Remove from current project or globally (-g)
  npx skills remove mda-product-design
  npx skills remove -g mda-product-design
  ```
- **Via Gemini CLI:**
  ```bash
  gemini skills uninstall mda-product-design
  ```
- **Via Manual Directory / Symlink Removal:**
  ```bash
  # Remove global skill folder or symlink for your specific agent(s)
  rm -rf ~/.claude/skills/mda-product-design
  rm -rf ~/.agents/skills/mda-product-design
  rm -rf ~/.codex/skills/mda-product-design
  rm -rf ~/.cursor/skills/mda-product-design
  rm -rf ~/.copilot/skills/mda-product-design
  rm -rf ~/.codeium/windsurf/skills/mda-product-design
  rm -rf ~/.config/opencode/skills/mda-product-design

  # Or remove project-scoped folders from your repository root
  rm -rf .claude/skills/mda-product-design .agents/skills/mda-product-design
  ```

---

## Usage Examples

Once installed, trigger the skill naturally in your agent session inside any project repository or design chat:

### 1. Audit an Existing Codebase
> *"Run an MDA audit on this project. Users say creating and organizing items feels clunky and heavy."*

The agent will inspect your top-level project structure, identify your software archetype, and present a compact `A/B/C/D` prompt anchored to your real folders/components before deep-reading code.

### 2. Diagnose Human-AI Agent Friction
> *"Use MDA to diagnose our AI sidebar and canvas integration—right now the AI overwrites active edits and `Cmd+Z` takes 30 presses to undo."*

### 3. Reverse-Design a 0-to-1 Feature (`A -> D -> M`)
> *"Use `mda-product-design` to reverse-design a daily practice loop for a language learning app without falling into cheap points-and-leaderboards gamification."*

---

## License

Released under the [MIT License](https://opensource.org/licenses/MIT).
