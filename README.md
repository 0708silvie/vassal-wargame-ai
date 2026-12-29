# vassal-wargame-ai

A **game-agnostic** Antigravity skill for designing, building, sandbox-tuning, integrating, auditing, and verifying embedded Java solo-play AI / automation plugins inside **VASSAL 3.8.x** hex-and-counter and operational wargame modules.

一套**通用、不特化于任何单一兵棋**的 Antigravity Skill，用于在任意 **VASSAL 3.8.x** 兵棋模组（`.vmod`）中设计、构建、沙箱调优、集成、审计并验证嵌入式 Java 单人 AI 与自动化插件。

---

## Core Philosophy / 核心原则

- **Plumbing ≠ Strategy（底层框架与战术策略解耦）**: Reusable VASSAL engineering plumbing (`AbstractConfigurable`, `ai_map.txt`, atomic `Command` / `ChangeTracker`, `GlobalProperty`, physical denomination-chip writeback, `Vengine.jar` verification) is separated from tactical AI doctrine.
- **Game-Specialized AI Co-Design（按棋特化 + 沙箱共创）**: Never stamp a fixed tactical script onto every wargame. For each new title:
  1. Derive a provisional best-effort doctrine from the rulebook;
  2. Consult the user before locking in faction posture, priorities, and tunable knobs;
  3. Run headless sandbox simulations with multi-seed KPIs and inspectable battle reports;
  4. Iteratively tune the specialized strategy with the user before final integration.

---

## Repository Structure / 文件结构

```text
vassal-wargame-ai/
├── README.md
├── SKILL.md                               # Main skill manifest & 7-stage playbook
├── references/
│   ├── architecture_and_bridge.md         # Layers 1–3: Plugin entry, ai_map.txt, BoardBridge, VASSAL 3.8.x traps
│   ├── tactical_ai_and_combat.md          # Layers 4–5: Supply BFS, CRT, strategy co-design loop, pattern toolbox
│   └── ux_workflow_and_audit.md           # Layer 6 & QA: Interactive dialogs, Defense Assistant, 6-pillar audit, VerifyVmod
└── vassal-wargame-ai-skill.zip            # Ready-to-extract skill bundle
```

---

## Installation / 安装方法

### Option 1: Clone directly / 直接克隆

```bash
git clone https://github.com/0708silvie/vassal-wargame-ai.git ~/.gemini/config/skills/vassal-wargame-ai
```

On Windows PowerShell:

```powershell
git clone https://github.com/0708silvie/vassal-wargame-ai.git "$HOME\.gemini\config\skills\vassal-wargame-ai"
```

### Option 2: Extract ZIP / 解压安装包

Download [`vassal-wargame-ai-skill.zip`](vassal-wargame-ai-skill.zip) and extract it into `~/.gemini/config/skills/` so `SKILL.md` lives at `~/.gemini/config/skills/vassal-wargame-ai/SKILL.md`.

---

## Companion Skill / 配套说明

- Pair with a `.vmod`/`.vsav` assembly skill (`vassal-vmod-builder`) for map, counter, trait, and `buildFile.xml` scaffolding.
- Use **`vassal-wargame-ai`** when adding embedded Java solo-play AI opponents, rules adjudication, interactive human-vs-AI workflows, bookkeeping automation, and real `Vengine.jar` verification harnesses.
