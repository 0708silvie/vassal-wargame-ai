# Tactical AI Co-Design, Supply & Rule-Faithful Resolution (Layers 4–5)

This guide separates **universal resolution mechanics** from **game-specialized AI strategy**. VASSAL plumbing and rule-resolution discipline are reusable across wargames, whereas **tactical AI doctrine is never one-size-fits-all** — every game must derive, sandbox-test, and tune its own strategy with the user.

## 1. Exact Multi-Tier Supply Graph BFS (When Rules Use Supply Lines)

When the target game's rulebook defines line-of-supply tracing, avoid sloppy shortcuts like "within N hexes of any friendly city." Implement an exact, rule-faithful supply graph shared by AI supply checks and the one-click Player Supply Check (adapt tiers/edges to match the rulebook):

1. **Tier 1 — Connected Road/Rail Network**:
   - Seed a BFS from every friendly, enemy-unoccupied `SupplySource` hex (including valid port/off-map supply heads if applicable).
   - Traverse only legal supply-capable edges (`ROAD`, `RAIL`, sea lanes) passing through:
     - Friendly-controlled or open uncontested hexes;
     - Blocked by enemy combat units;
     - Blocked by enemy ZOC (unless negated by a **friendly combat unit**, if your rulebook allows ZOC negation — check whether HQs/non-combatants negate ZOC!).
   - Mark all reached hexes as `roadConnected`.
2. **Tier 2 — Active Relay Nodes / HQs / Depots**:
   - Collect friendly active relay units (HQs, depots, corps trains) located on `roadConnected` hexes (plus any special exempt hexes such as fortress/port/capital self-supply).
3. **Tier 3 — Bounded Command/Tracing Distance**:
   - Run a weighted Dijkstra/BFS outward from each active relay node up to `maxSupplyRange` (modified by terrain, river/bridge crossings, weather, and road bonuses per rulebook).
   - Enforce exact EZOC blocking / friendly-unit negation rules during tracing.
   - Track exact distance and nearest relay HQ per hex so diagnostics can print *why* a unit is Out-of-Supply (OOS): e.g., `"OOS: nearest HQ at 0812 (dist 9 > 7)"` instead of an opaque flag.

Design bonus: Run the exact same supply BFS at **Setup / Turn 1** inside `VerifyVmod` to catch misplaced initial HQs immediately (target: `0 unintended OOS` on Turn 1).

## 2. Shared Rule-Faithful `CombatResolver`

Both AI-attacks-Human and Human-attacks-AI must execute through the same deterministic resolver, parameterized strictly by the target game's rulebook:

- **Exact Odds / Differential Table**: Compute attacking/defending effective strengths with every rulebook modifier (supply penalties, disruption, encirclement, step losses, armor/combined-arms bonuses, multi-hex concentric attack bonuses, river/bridge/urban/terrain/weather column shifts or DRMs).
- **Ranged & Pooled Support**:
  - Artillery / HQ / off-map fire support respecting exact range measured from **actual attacker/defender hexes** (not just stack centroids), ammo/point limits, and line-of-fire or terrain caps.
  - Anti-air / defensive flak calculation counting **only actually participating/targetable units** (never idle neighbors).
- **Retreat Priority & Cover-Retreat**:
  - Order legal retreat hexes deterministically by rulebook priority: (1) avoid enemy units & unnegated EZOC, (2) stay in supply / nearer friendly supply source, (3) avoid prohibited/neutral/impassable terrain, (4) prefer cover-retreat onto friendly combat units if the rulebook lets friendly presence negate EZOC retreat attrition.
  - When a retreat is blocked solely by map edge or encirclement, follow exact rulebook fallback (step loss / elimination / capture) — never leave a unit stranded off-grid.
- **Post-Retreat Stacking Overflow**:
  - Always check destination hex stacking capacity (excluding non-stacking leaders/HQs/markers per rules) after retreats and advances. If retreating into a friendly hex creates overflow, recursively displace or apply excess-stacking loss per rulebook.
- **Advance-After-Combat Guards**:
  - Respect unit-type restrictions (e.g., infantry vs mobile breakthrough depth).
  - Enforce **off-map → on-map guards** (e.g., amphibious or airborne staging units cannot erroneously "advance" across prohibited borders or bypass landing rules).
- **Zero Mixed-Faction Hexes Invariant**:
  - When a unit enters an enemy-occupied hex with **no combat units** (e.g., lone enemy HQ, leader, airbase marker, or supply depot) via movement, landing, overrun, or advance, immediately apply the rulebook's displacement/relocation/capture rule (or elimination if no legal escape exists). Never allow opposing factions to end an action stacked together.

## 3. Game-Specialized Strategy Co-Design Loop (Mandatory Before Locking AI)

Do **not** stamp a fixed movement/combat script onto every wargame. A breakthrough-focused operational game, a positional attrition front, a card-driven theater game, and an amphibious island campaign demand completely different AI logic. Run this 4-step loop for every new title:

1. **Rulebook-First Provisional Optimal Baseline**
   - Analyze the target game's rulebook from first principles before writing final heuristics:
     - **Victory & scoring math**: What actually wins (VP hexes, attrition ratios, turn clocks, sudden-death triggers, penalties)?
     - **CRT / combat curve**: Does odds-concentration, soak-off, encirclement, attrition exchange, or avoiding bad rolls dominate?
     - **Tempo & asymmetry**: Who attacks early vs trades space for time? When do reinforcements, weather shifts, or readiness thresholds flip momentum?
     - **Logistics & friction**: How punishing are OOS, ZOC locks, river crossings, terrain bottlenecks, or pool exhaustion?
   - Translate that analysis into a **provisional best-effort initial strategy** (clearly documented as *v0 baseline derived from the rulebook*, not permanent dogma).

2. **User Consultation Gate (Before Locking Strategy)**
   - Before freezing AI behavior or building deep UI around it, ask the user to review and shape the strategy:
     - Summarize each faction's provisional doctrine, key trade-offs, and tunable levers (aggressiveness, reserve retention, objective weighting, retreat threshold, support-pool spending curve, historical vs min-max play style).
     - Explicitly ask whether the user wants a ruthless optimal bot, a historically flavored opponent, a specific campaign plan, or adjustable difficulty/personality presets.
     - Capture every user directive as concrete, testable behavioral rules or configurable weights.

3. **Headless Sandbox Simulation & Inspectable Battle Reports**
   - Build a fast standalone **sandbox test runner** (outside full GUI clicks — pure rules/state loop or headless `BasicModule` batch driver) that runs the game's initial setups across multiple deterministic seeds.
   - Produce **both** aggregate KPI telemetry and human-readable turn-by-turn battle reports covering:
     - Win / draw / sudden-death rates and VP distribution;
     - Key objective capture timing and frontline progression;
     - Step losses, exchange ratios, encirclements, and OOS / supply-collapse frequency;
     - Resource/support-pool spending efficiency and anomalous plays (e.g., idle mobile units, premature retreats, wasted ammo, stalled offensives).
   - Share the sandbox results and concrete example turns with the user so they can critique *actual emergent behavior*, not abstract formulas.

4. **User-Guided Iteration & Benchmark Discipline**
   - Adjust the game-specialized strategy iteratively based on user feedback and observed battle-report flaws, re-running the **same sandbox seed suite** after each change to compare before vs after quantitatively.
   - **Beware the "Smarter Heuristic Performs Worse" trap**: Intuitively clever rules (aggressive retreat, extra terrain-hugging, elaborate pocket evasion, hoarding support pools) often *degrade* win rate, pacing, or realism by conceding initiative, dropping ZOC links, or starving adjacent stacks. Never keep a heuristic edit solely because it sounds smarter — verify it in the sandbox against the user's stated goal.

## 4. Optional Tactical Pattern Toolbox (Pick & Adapt Only What Fits)

Treat the items below as **composable building blocks** to select and customize only when the target game's rulebook and sandbox testing call for them — never as a mandatory template:

- **Potential / Distance Fields**: Multi-source weighted Dijkstra fields over terrain/supply/VP gradients for continuous frontline movement or race-to-objective problems.
- **Unit-Role Separation**: Splitting decisions across unit archetypes (e.g., pinning/anchoring line units vs concentration/exploitation mobile units vs ranged artillery/air support) when the rulebook gives distinct capabilities.
- **Anchor vs Elastic Withdrawal**: Flagging certain high-VP, fortress, or chokepoint hexes as hold-at-all-costs while allowing exposed non-vital stacks to pull back under encirclement threat — only if the game rewards trading space or suffers heavy pocket losses.
- **Path-Checked HQ / Relay Positioning**: Relocating non-combat HQs/depots *after* combat units settle, enforcing legal movement paths, neutrality/terrain borders, enemy adjacency safety, and supply-coverage maximization.
- **Economy / Tempo / Event-Card Evaluation**: Valuing initiative, operational points, replacement pools, naval transport, or dynamic phase-order choices based on remaining turns and threshold breakpoints.
- **Universal Multi-Unit Safety Invariant**: Regardless of which tactical patterns you choose, whenever a combined/companion maneuver or overrun moves multiple units together, mark **every** participating unit in `movedThisPhase` (and deduct MP/combat rights) so no unit can double-move or double-overrun.

## 5. Reinforcements, Replacements & Dead-Pool Rules

When the rulebook includes scheduled reinforcements, replacements, or rebuild pools, keep accounting strictly faithful — common mistakes include confusing *capacity* with *consumption* or using wrong step costs:

- **Capacity vs Consumption**: Clarify whether the dead/eliminated pool *caps* how many units can be rebuilt per turn without consuming extra steps, OR actually *spends* step points from the pool. Separate `computeRebuildCapacity()` from `consumeRebuildCost()`.
- **Damaged vs Full Cost Tiers**: Model full-strength vs reduced/damaged rebuild costs explicitly (e.g., reduced unit costs 1 slot/step, full unit costs 2, or fixed per-unit conversion ratios).
- **Max-Delay Persistence**: If reinforcements may be deferred due to blocked entry hexes, track per-unit delay age in a `GlobalProperty` so max-1-turn (or N-turn) delay rules enforce forced placement/diversion across save/reload.
- **Entry Legality & Disruption**: Validate friendly control, stacking limits, homeland vs forward-city placement rules, and apply required entry disruption/no-move flags.
- **Fallback When Legal Hexes Are Exhausted**: If an exact target hex is blocked or at map edge, search outward by BFS ring distance for the nearest legal friendly hex rather than silently dropping or deleting a unit.

## 6. Autonomous Subsystem Resolvers (Air / Naval / Off-Map Fire)

When a subsystem (like air power, naval bombardment, or theater artillery) involves repetitive dice/table resolution before ground combat:

- Let players place counters and assign tasks using the unit's **built-in property** (e.g., `AirMission` = Intercept / Escort / CAS / Interdict / Reserve).
- Provide a **one-click resolver** (e.g., `AirPhaseResolver`) that iterates every active zone simultaneously:
  1. Reads live unit positions and mission properties from the board;
  2. Resolves contested superiority duels, interceptions, flak/AA (participating units only), and aborts/step losses;
  3. Calculates resulting support points (CAS / interdiction / strike pools) per zone and faction;
  4. Moves spent/aborted/destroyed units to appropriate recovery/dead slots;
  5. Writes final pool totals directly into **physical denomination chips** via `BoardBridge.syncPoolChips(...)` so downstream ground combat reads the exact live state.
- Expose a clean per-zone summary log in Chatter showing inputs, die rolls, modifiers, losses, and final usable pool points.
