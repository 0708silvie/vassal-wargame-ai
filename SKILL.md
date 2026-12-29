---
name: vassal-wargame-ai
description: Game-agnostic engineering guide for designing, building, integrating, auditing, and verifying embedded Java solo-play AI, automa/bot opponents, human-vs-AI interactive workflows, CRT/supply/subsystem automation, and Vengine.jar regression tests inside any VASSAL 3.8.x hex-and-counter or operational wargame module. Use whenever the user asks to add solo play, build an AI opponent, automate phases/combat/supply/air-naval subsystems, eliminate bookkeeping friction, fix VASSAL AI bugs, or audit an embedded Java plugin inside a .vmod. Companion to vassal-vmod-builder.
---

# VASSAL 3.8.x Wargame AI & Solo-Play Automation

Build maintainable, rule-faithful, `Ctrl+Z`-undoable solo-play AI plugins embedded directly inside any `.vmod` archive — without hardcoding game-specific logic into the architecture.

## Companion Skill Boundary

- Use **`vassal-vmod-builder`** for `.vmod` / `.vsav` assembly, maps, hex grids, counter artwork, traits, and `buildFile.xml` scaffolding.
- Use **`vassal-wargame-ai`** (this skill) when adding or upgrading embedded **Java solo-play AI opponents**, automated rules adjudication (CRT, supply, retreats, reinforcements, air/naval pools), bidirectional human-vs-AI popups, workflow automation, and `Vengine.jar` verification harnesses.

## 6-Layer Modular Architecture

Keep game-specific rules cleanly isolated from VASSAL plumbing and tactical heuristics:

```text
+-------------------------------------------------------------------+
| 6. UX & Workflow Layer   CombatDialog / TurnWorkflowHelper        |
|    Interactive popups, Defense Assistant, Turn Admin, Supply Btn  |
+-------------------------------------------------------------------+
| 5. Tactical AI Engines   Game-Specialized Faction Engines           |
|    Rulebook baseline -> user review -> sandbox-tuned doctrine     |
+-------------------------------------------------------------------+
| 4. Resolution Core       CombatResolver / SubsystemResolver       |
|    Exact Supply BFS, CRT, shifts, retreats, stacking overflow     |
+-------------------------------------------------------------------+
| 3. Live VASSAL Bridge    BoardBridge                              |
|    Map/Stack scan, atomic Commands, GlobalProperty, chip sync     |
+-------------------------------------------------------------------+
| 2. Static Data Manifest  AiMapData  <-- data/ai_map.txt in .vmod  |
|    Hexes, terrain, edges, roads, slots, VP & rule tables          |
+-------------------------------------------------------------------+
| 1. Plugin Entry          SoloAiPlugin extends AbstractConfigurable|
|    Toolbar JButton + JPopupMenu + public seeded headless API      |
+-------------------------------------------------------------------+
```

## 7-Stage Build Playbook

1. **Rulebook & Scope Audit**: Extract the exact sequence of play, supply rules, ZOC/negation, CRT columns/DRMs, stacking limits, retreat priorities, reinforcement/replacement pool rules, subsystem pools (air/naval/off-map fire), and victory tiers. Explicitly mark any rule-book ambiguity before coding.
2. **Export Static Data Manifest (`data/ai_map.txt`)**: Generate a compact UTF-8 pipe-delimited resource at `.vmod` build time from the same source files that construct the map and `.vsav`. Never duplicate map coordinates in Java literals.
3. **Build `BoardBridge` & Plugin Entry**: Register `<pkg.SoloAiPlugin/>` in `buildFile.xml`, expose one clean toolbar button + popup menu, implement property-based piece scanning, hex/slot snapping, atomic `Command` buffering (`gm.sendAndLog`), and `GlobalProperty`-backed cross-turn state.
4. **Implement Shared Resolution Core**: Write one deterministic `CombatResolver` (and optional subsystem resolvers such as `AirPhaseResolver`) used by **both** AI-vs-Human and Human-vs-AI flows so neither side can drift from the rulebook.
5. **Specialize & Sandbox-Tune Tactical AI Strategy**: **Never copy a fixed tactical recipe across games.**
   - Derive a **provisional best-effort strategy** directly from the target game's rulebook (VP drivers, CRT/attrition math, tempo, force asymmetry, logistics, and terrain friction).
   - **Consult the user** before locking in AI behavior: present each faction's proposed doctrine, risk posture, key priorities, and tunable knobs, and adjust according to user requirements.
   - Run **headless sandbox tests** (multi-seed simulations plus inspectable battle reports / KPI telemetry) and iteratively refine the specialized strategy with the user before finalizing VASSAL integration.
6. **Add Interactive UX & Bookkeeping Eliminators**: Wire bidirectional dialogs (AI-attacks-Human commitment/outcome popups + Human-attacks-AI Defense Assistant), one-click Turn Admin, one-click Player Supply Check, automatic manual-capture reconciliation, and adaptive phase-order splits when turn sequence depends on game state.
7. **Dual Audit & `Vengine.jar` End-to-End Verification**: Run a structured Rulebook + Code audit, then execute a real `BasicModule` verification harness (not mocks) against the packaged `.vmod` and `.vsav` covering archive checks, 0 px snap drift, full CRT equivalence, multi-scenario seeded AI runs, board invariants, and edge-case regressions.

## Top 10 Non-Negotiable VASSAL 3.8.x Invariants

| # | Invariant / Trap | Required Pattern |
|---|---|---|
| 1 | `Embellishment` index mismatch | `getValue()` / `setValue(int)` are **0-based** (`0` = Level 1); `*_Level` expression properties are **1-based**. Verify with `javap` on `Vengine.jar`. |
| 2 | `ChangeTracker` vs `Command` execution | Trait mutations happen in-place: record via `ChangeTracker` + `appendCmdOnly()`. Unexecuted commands (`Map.placeOrMerge`, `MutableProperty.setPropertyValue`, `Chatter.DisplayText`) use `appendAndExec()`. |
| 3 | Duplicate Chatter on mid-turn flush | Track a `committedLogIdx` cursor whenever flushing `commitToModule()` before showing Swing dialogs. |
| 4 | Lost state on `.vsav` reload / Undo | Persist all cross-turn flags (delays, consecutive weather, first-capture flags, surrender states) in `GlobalProperty` nodes in `buildFile.xml`, never Java memory alone. |
| 5 | Physical chip double-spend | Whenever spending pooled points represented by denomination chips on an auxiliary map, immediately write exact minimal-chip change back to reserve slots. |
| 6 | `TurnTracker` double-advance | If players may manually advance the toolbar `TurnTracker` before clicking an AI "Next Turn Admin" button, guard with a `trackerAlreadyAdvancedTurn` check. |
| 7 | Zero mixed-faction hexes | Unopposed entry, landing, overrun, or breakthrough onto lone enemy HQs/leaders/non-combatants must displace or capture them immediately. |
| 8 | Stacking & off-map advance guards | Enforce combat stacking limits (excluding non-stacking leaders/HQs) after movement and retreat (with overflow), and block illegal off-map→on-map advances. |
| 9 | Swing spinner stale value | Always call `spinner.commitEdit()` before reading `spinner.getValue()` inside modal dialogs, and offer a `switchToAuto` escape hatch. |
| 10 | Real GUI-capable verification | Never run `VerifyVmod` with `-Djava.awt.headless=true` (breaks VASSAL Swing init). Always test real `BasicModule` loading the packaged `.vmod` + `.vsav`. |
| 11 | Plumbing ≠ Strategy | Reuse VASSAL bridge/command/audit plumbing across games, but **always specialize AI strategy per game** via rulebook analysis, user consultation, and sandbox iteration. |

## Detailed Reference Guides

Read the relevant reference file when implementing or auditing each layer:

- [architecture_and_bridge.md](references/architecture_and_bridge.md) — Layers 1–3: `AbstractConfigurable` plugin setup, `data/ai_map.txt` schema, `BoardBridge` scanning & `Command` atomicity, `Embellishment` 0-based API, `GlobalProperty` persistence, physical chip writeback, `TurnTracker` sync, and `javac --release 17` packaging.
- [tactical_ai_and_combat.md](references/tactical_ai_and_combat.md) — Layers 4–5: Rulebook-first strategy co-design loop (provisional baseline → user consultation → sandbox simulation → iterative tuning), optional tactical pattern toolbox, supply/CRT/retreat/pool resolution patterns, and autonomous subsystem resolvers.
- [ux_workflow_and_audit.md](references/ux_workflow_and_audit.md) — Layer 6 & QA: Bidirectional Human-vs-AI dialogs, Defense Assistant, Turn Admin & Supply Check, manual-capture reconciliation, adaptive phase-order splits, 6-pillar Dual-Audit Checklist, `VerifyVmod.java` blueprint, and Windows PowerShell 5.1 verification commands.
