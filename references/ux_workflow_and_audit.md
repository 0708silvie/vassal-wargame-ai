# Human-vs-AI UX, Workflow Automation & Verification Audit (Layer 6 & QA)

A technically accurate AI still fails at the table if players constantly fight popups, lose track of manual captures, double-advance turns, or ship subtle rule bugs. This guide covers human-centric UX, dual auditing, and real `Vengine.jar` testing.

## 1. Bidirectional Human-vs-AI Interactive UX

Treat solo play as a **symmetrical two-way conversation**, not just "AI moves its own pieces":

### Flow A: AI Attacks Human
1. **Pre-Popup Flush**: Call `bridge.commitToModule()` (with Chatter cursor deduplication) so the human sees the attacker's actual live board position before deciding.
2. **Defense Commitment Modal** (only when `interactive && !switchToAuto`):
   - Summarize attacker/defender hex, terrain/weather, base odds, current shifts, and remaining defender pool points (artillery, HQ, air/CAS, reaction reserves).
   - Provide `JSpinner` / checkboxes for optional support commitments.
   - **Critical Swing Trap**: Always call `spinner.commitEdit()` inside a `try/catch (ParseException)` **before** calling `spinner.getValue()`, otherwise typed numbers not followed by Enter are silently ignored!
   - Always include a **"Switch Rest of Turn to Auto"** button/checkbox (`switchToAuto = true`) so tired players can fast-forward mop-up battles without closing 15 popups.
3. **Outcome & Elastic Choice**: Log exact dice, shifts, and CRT result code; if the CRT offers a player choice (e.g., take step loss to hold ground vs retreat), present a clear modal with exact legality/loss previews.

### Flow B: Human Attacks AI (Defense Assistant)
Players frequently get stuck wondering "how much artillery/CAS would the AI spend defending against *my* attack?" Provide a dedicated **"AI Defense Assistant"** menu action:
- Human selects target hex(es) + declared attacking force / initial odds (or clicks a quick dialog listing enemy-occupied frontline hexes).
- AI computes whether defending the hex is worth spending pooled support (weighting VP value, encirclement risk, and remaining turn/pool budget).
- AI deducts committed points **immediately via physical chip writeback** (`syncPoolChips`).
- After the human resolves (or lets the assistant roll) the CRT result, the assistant applies the exact defender result code (step loss, disruption, retreat priority, overflow, or elimination) directly to the live board via `BoardBridge`.

## 2. Bookkeeping Eliminators & Edge-Case Workflows

Eliminate tedious solo admin without removing meaningful player decisions:

- **One-Click Next-Turn Admin Phase**: Rolls weather (updates weather marker via 0-based `Embellishment` + persists consecutive-weather `GlobalProperty`), flips/clears turn markers (disrupted recovery, moved/fought flags, temporary bridges), unlocks scheduled reinforcements, computes VP income / passive tracks, and checks `TurnTracker` double-advance guard (`trackerAlreadyAdvancedTurn`).
- **One-Click Player Supply Check**: Runs the exact same supply BFS as the AI on the human's units, toggles visual OOS markers, and prints a concise Chatter report listing *every* OOS unit with exact failure reason and nearest relay hex/distance.
- **Automatic Manual-Capture Reconciliation (`syncManualBoardState`)**:
  - Human players move counters manually and often forget to flip small city/town/VP control markers.
  - Before any VP tally, supply check, admin step, or AI turn, scan all control-marked hexes: if occupied exclusively by one faction's combat units and the marker belongs to the opponent, flip the marker automatically and log it.
  - **Mandatory Safety Guard**: Strictly **skip mixed-faction hexes** (leave marker unchanged until combat resolves the hex). Never flip a marker just because a lone non-combatant or transient raid passed through if your rulebook requires combat units.
- **Adaptive Phase-Order Split Mode**:
  - When a game's turn sequence changes dynamically based on a strategic metric (e.g., readiness/initiative flips which sub-phases run first or splits an AI turn into Part 1 + Part 2 around a human reaction move), expose matching split menu entries (`AI Phase A`, *Human Reaction*, `AI Phase B`) AND clearly print the next expected action in Chatter at the end of every sub-phase.
- **Automated Endgame & Sudden-Death Verdict**:
  - Evaluate all victory conditions (instant sudden death, final-turn multi-tier thresholds such as Major/Minor/Draw/Minor/Major, VP penalties) using live reconciled board state plus `GlobalProperty` event flags.

## 3. Six-Pillar Dual Audit Checklist (Rulebook + Implementation)

Before bumping a release version or packaging a `.vmod`, perform a disciplined side-by-side audit of **both** the rulebook and the Java code:

1. **Rulebook Fidelity**
   - Every CRT column, shift cap, die range, and result code matches the printed table.
   - Supply BFS matches exact road/relay/distance/EZOC/negation/weather clauses.
   - Reinforcement/dead-pool rules match capacity vs consumption, step costs, max-delay persistence, and entry disruption.
   - Range limits (artillery/HQ/air) measure from the correct hex (participating unit hex, not arbitrary stack).
   - Multi-tier victory thresholds, turn caps, and dynamic phase sequences match the rulebook verbatim.
2. **Board-State Invariants**
   - `0` mixed-faction hexes after every phase, landing, overrun, and retreat.
   - Stacking limits respected everywhere (excluding non-stacking leaders/HQs), including post-retreat overflow.
   - Off-map → on-map advances blocked unless legally permitted by landing/airborne rules.
   - No unit double-moves or double-overruns via companion/stack actions (`movedThisPhase`).
   - Initial setup (`.vsav`) has `0 px` snap drift and `0 unintended OOS` units on Turn 1.
3. **VASSAL Engine Hygiene**
   - Every `Embellishment` call uses 0-based `getValue()/setValue(int)` (no 1-based leaks).
   - All in-place trait edits go through `ChangeTracker` + `appendCmdOnly()`; all unexecuted commands go through `appendAndExec()`.
   - `committedLogIdx` prevents duplicate Chatter lines on mid-turn `commitToModule()`.
   - All cross-turn flags are stored in `GlobalProperty` nodes (not Java heap fields only).
   - Pool chip writeback executes immediately after every spend/generation.
4. **Human-AI Loop Completeness**
   - Both AI-attacks-Human and Human-attacks-AI Defense Assistant work cleanly end-to-end.
   - `JSpinner.commitEdit()` called before reading every numeric dialog input.
   - `switchToAuto` escape hatch present in multi-battle interactive loops.
   - `TurnTracker` cannot be double-advanced by clicking toolbar + Admin button.
   - `syncManualBoardState` handles manual captures and safely ignores mixed hexes.
5. **Sandbox Strategy Sign-Off**
   - Tactical AI doctrine was derived specifically for the target game's rulebook (not blindly copied from another wargame).
   - Multi-seed headless sandbox simulations and readable battle reports were generated and reviewed.
   - Faction doctrines, pacing, risk posture, and key heuristics were discussed with and adjusted per the user's feedback, with before/after metrics verified.
6. **Documentation & Menu Parity**
   - Toolbar menu labels match the user manual and in-module `Intro.html` verbatim.
   - Module `version` in `buildFile.xml`, embedded AI version constant, and manual filename/header match identically.
   - Run a final packaging/text audit confirming zero stale draft names or broken links.

## 4. Real `Vengine.jar` Verification Blueprint (`VerifyVmod.java`)

Mock unit tests miss real VASSAL bugs (stack removal semantics, 0-based `Embellishment`, `MutableProperty` serialization, `snapTo` drift, Swing component init). Build a single standalone `VerifyVmod.java` test runner executed against the real `Vengine.jar`:

### 5-Tier Verification Pyramid

1. **Tier 1 — Archive, XML & Coordinate Integrity**
   - `.vmod` opens cleanly; `buildFile.xml` parses with zero missing attributes or broken class refs.
   - Every `.vsav` decodes cleanly; all placed pieces resolve valid prototypes and `snapTo` returns `drift == 0`.
2. **Tier 2 — Complete Rule-Table Parity**
   - Exhaustively iterate every `(oddsColumn, dieRoll)` cell in `CombatResolver` against expected rulebook codes.
   - Assert supply/terrain/weather/flak helper edge cases directly.
3. **Tier 3 — Turn 1 Baseline Sanity**
   - Boot live `.vsav` and run exact supply BFS for **both** sides; assert `0 unintended OOS`.
   - Assert `0` mixed-faction hexes and valid initial stacking / VP / pool chip counts.
4. **Tier 4 — Seeded Multi-Scenario Live AI Runs**
   - Across every scenario and multiple deterministic seeds, invoke every public plugin action (Admin, Subsystem Resolver, AI Turn phases, Defense Assistant, Supply Check, Endgame Verdict) with `interactive = false`.
   - Assert `0` exceptions, `0` mixed-faction hexes, stacking invariants, non-negative pool counts, and matching physical chip totals vs logical pools.
   - Reload saved state / run Undo sanity where applicable.
5. **Tier 5 — Targeted Edge-Case Regressions**
   - Add one focused test per historical bug discovered:
     - `Embellishment` 0-based marker transitions (weather/disrupted/control flip);
     - Manual capture reconciliation skipping a mixed-faction hex;
     - `TurnTracker` double-advance guard;
     - Lone HQ displacement/capture on unopposed entry/landing;
     - Post-retreat stacking overflow;
     - Companion unit `movedThisPhase` anti-double-overrun;
     - Max-1-turn delayed reinforcement persistence across reload;
     - Dead-pool capacity vs consumption and exact chip change-making.

### Compile & Run Commands (Windows PowerShell 5.1)

> Remember: Do **not** pass `-Djava.awt.headless=true` when running `VerifyVmod`, and use `;` (not `&&`) in PowerShell 5.1.

```powershell
# Compile AI plugin classes (JDK 17 target for VASSAL 3.8.x compatibility)
javac --release 17 -encoding UTF-8 -cp "C:\Path\To\VASSAL\lib\Vengine.jar" -d build\classes src\pkg\*.java; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

# Compile verification harness against Vengine.jar + built classes
javac --release 17 -encoding UTF-8 -cp "C:\Path\To\VASSAL\lib\Vengine.jar;build\classes" -d build\verify verify\VerifyVmod.java; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

# Execute real Vengine.jar verification against packaged .vmod and .vsav (NO headless flag!)
java -cp "C:\Path\To\VASSAL\lib\Vengine.jar;build\verify" VerifyVmod "dist\Module_vX.Y.vmod" "dist\Setup.vsav"
```

When booting `BasicModule` programmatically inside `VerifyVmod`:
- Create a fresh `DataArchive` pointing at the packaged `.vmod` (not just raw `build\classes`), so you test the exact archive players open.
- Load the `.vsav` via `GameModule.getGameModule().getGameState().decodeSavedGame(...)` (or `setup(true)` + load command stream).
- Run assertions inside a clean `try/finally` that prints total `checks` and `failures`, exiting with code `0` only when `failures == 0`.
