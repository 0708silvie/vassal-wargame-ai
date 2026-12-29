# Architecture & Live VASSAL 3.8.x Bridge (Layers 1–3)

This guide covers building the plugin shell, exporting a single-source-of-truth map/rules manifest, and implementing a rock-solid, undo-safe `BoardBridge` inside any VASSAL 3.8.x module.

## 1. Plugin Entry (`AbstractConfigurable`)

Register a single configurable extension class in `buildFile.xml` (placed near the bottom under `<VASSAL.build.GameModule>`):

```xml
<pkg.SoloAiPlugin/>
```

Design rules:

- **One Toolbar Anchor**: Attach a single `JButton` opening a `JPopupMenu` grouped cleanly by player workflow (Setup/Admin, Subsystem Resolution, AI Turn Phases, Defense Assistant, Diagnostics/Supply Check). Never clutter the toolbar with a dozen top-level buttons.
- **Non-Blocking Startup**: Do not scan maps or open heavy resources during `addTo(Buildable)`. Lazily load `data/ai_map.txt` on first action (or reload cleanly when module state resets).
- **EDT Safety**: Trigger UI menu actions via `SwingUtilities.invokeLater(...)`. Keep dialogs modal against the main VASSAL frame so users cannot accidentally drag counters mid-computation.
- **Headless-Testable Public API**: Expose every user-facing action as a deterministic method accepting `(long seed, boolean interactive)` (or similar) so the `VerifyVmod` harness can execute full turns directly without clicking Swing menus.
- **Compilation & Packaging**:
  - Compile Java sources against `Vengine.jar` using `javac --release 17` (avoid JDK-newer bytecode that fails on players' bundled VASSAL JRE).
  - Package compiled `.class` files (matching package path) plus `data/ai_map.txt` directly inside the `.vmod` zip archive.

```java
public final class SoloAiPlugin extends AbstractConfigurable {
  private JButton menuButton;
  private AiMapData mapData;

  @Override
  public void addTo(Buildable parent) {
    GameModule gm = GameModule.getGameModule();
    menuButton = new JButton("AI / Auto");
    menuButton.addActionListener(e -> showMenu(menuButton));
    gm.getToolBar().add(menuButton);
  }

  // Public deterministic entry point for both GUI menu and VerifyVmod harness
  public AiReport runFactionPhase(Faction side, String phaseId, long seed, boolean interactive) {
    ensureMapDataLoaded();
    BoardBridge bridge = new BoardBridge(GameModule.getGameModule(), mapData);
    return phaseDispatcher.run(bridge, side, phaseId, new Random(seed), interactive);
  }
}
```

## 2. Single-Source-of-Truth Data Manifest (`data/ai_map.txt`)

Export static board topology and rule tables from your module builder script (Python/build pipeline) into a UTF-8 pipe-delimited text file stored at `data/ai_map.txt` inside the `.vmod`. Load it via:

```java
try (InputStream in = gm.getDataArchive().getInputStream("data/ai_map.txt");
     BufferedReader br = new BufferedReader(new InputStreamReader(in, StandardCharsets.UTF_8))) {
  // parse records
}
```

Recommended generic record schema:

```text
META|boardOffsetX|boardOffsetY|hexWidth|hexHeight|maxStacking|...
HEX|hexId|boardX|boardY|terrain|regionTag|ownerInit|vpValue|isCity|isTown|isPort|isFort|isSupplySource|flags
NEIGHBOR|hexIdA|hexIdB|dir|edgeType|costOverride
ROAD|hexIdA|hexIdB|roadClass
SLOT|mapName::slotName|mapX|mapY|capacity|tags
CRT|oddsCol|dieRoll|resultCode
RULE|key|value
```

Coordinate discipline:

- **Board vs Map Coordinates**: Always document whether a file stores raw board coordinates `(bx, by)` or VASSAL map coordinates `(mx, my) = (bx + edgeBufferX, by + edgeBufferY)`. Never mix them implicitly.
- **Zero Snap Drift**: For every on-map `HEX` and placed `.vsav` unit, verify that `mainMap.snapTo(new Point(mx, my))` returns exact `(mx, my)` (`drift == 0`).
- **Keep Dynamic State Out**: Only immutable map geometry, initial owners, VP values, slot anchors, and static rule tables belong in `ai_map.txt`. Live piece locations, control flips, weather, and counters are always read from the live VASSAL module.

## 3. Live Bidirectional `BoardBridge`

### Scanning Maps & Stacks

- Iterate `GameModule.getGameModule().getComponentsOf(Map.class)`.
- For each `map.getPieces()`:
  - If the piece is a `Stack`, iterate its children via `stack.asList()` (or `getPieceIterator()`). Never treat a `Stack` itself as a combat unit, and never assume `map.removePiece(child)` removes a child that lives inside a `Stack` — call `child.getParent().remove(child)` when removing directly (or move cleanly via `Map.placeOrMerge`).
- Resolve positions via `nearestHex(map, x, y)` on the primary playing map and `nearestSlot(mapName, x, y)` on auxiliary maps (dead pool, reinforcement track, air/naval boxes, pool chip trays).
- Identify units and markers using **stable piece properties** (e.g., `Faction`, `UnitType`, `Side`, `MaxSteps`, `AirMission`, `MarkerKind`, `SupplyStatus`, `Disrupted`), **never** by brittle PNG filenames or localized tooltip substrings.

### Atomic `Command` Protocol (`Ctrl+Z` & `.vlog` Safe)

Every live mutation must flow through VASSAL's `Command` chain so Undo (`Ctrl+Z`), replay logs (`.vlog`), and PBEM/online sync stay intact. Separate **already-mutated** state from **unexecuted** commands:

```java
private Command pendingCmd = new NullCommand();

// Pattern A: In-place trait mutation (Embellishment, DynamicProperty, etc.)
public void recordTraitMutation(GamePiece piece, Runnable mutator) {
  ChangeTracker ct = new ChangeTracker(piece);
  mutator.run();
  pendingCmd = pendingCmd.append(ct.getChangeCommand()); // appendCmdOnly: DO NOT re-execute!
}

// Pattern B: Unexecuted VASSAL command (Map.placeOrMerge, MutableProperty, Chatter)
public void appendAndExec(Command cmd) {
  if (cmd == null || cmd.isNull()) return;
  cmd.execute();
  pendingCmd = pendingCmd.append(cmd);
}

// Commit everything to GameModule
public void commitToModule() {
  flushChatterSince(committedLogIdx);
  if (!pendingCmd.isNull()) {
    gm.sendAndLog(pendingCmd);
    pendingCmd = new NullCommand();
  }
}
```

### Chatter Deduplication Cursor

In interactive mode, you often call `commitToModule()` mid-turn so the human sees moved counters before answering a popup dialog. If you keep appending log strings to a `List<String> turnLog` and dump the entire list on every commit, early lines print multiple times. Always maintain:

```java
private int committedLogIdx = 0;

private void flushChatterSince(int fromIdx) {
  for (int i = fromIdx; i < turnLog.size(); i++) {
    Command c = new Chatter.DisplayText(gm.getChatter(), turnLog.get(i));
    c.execute();
    pendingCmd = pendingCmd.append(c);
  }
  committedLogIdx = turnLog.size();
}
```

## 4. Critical VASSAL 3.8.x Engine Traps

### Trap 1: `Embellishment` 0-Based vs 1-Based Index Mismatch

In VASSAL 3.8.x:
- `Embellishment.getValue()` and `Embellishment.setValue(int)` are **0-based** (`0` = Level 1, `1` = Level 2, etc.).
- Expression properties like `MyLayer_Level` exposed to Beanshell/TextLabels are **1-based** (`"1"` = Level 1).
- Passing a 1-based layer number directly into `setValue()` silently shifts every counter state by 1 level (e.g., turning Active into Disrupted or Clear weather into Mud). Always wrap access in named helpers (`setLayerLevel1Based(piece, propName, level1)`) and double-check against `Vengine.jar` using `javap -p VASSAL.counters.Embellishment` when upgrading VASSAL versions.

### Trap 2: Cross-Turn State Must Live in `GlobalProperty`

Never keep cross-turn rules state solely in Java fields (e.g., `boolean cityLostOnce`, `int badWeatherStreak`, `Set<String> delayedReinfIds`, `boolean factionSurrendered`). Reloading a `.vsav`, undoing a command, or handing a `.vlog` to another player wipes Java memory.
- Declare `GlobalProperty` entries in `buildFile.xml`.
- Read via `MutableProperty p = gm.getMutableProperty(name); String v = p.getPropertyValue();`.
- Write via `appendAndExec(p.setPropertyValue(newVal));` so Undo automatically rolls the flag back too.

### Trap 3: Physical Denomination-Chip Writeback

When a game represents abstract resource pools (e.g., CAS points, artillery ammo, command points, supply points) as physical denomination chips (`+1`, `+2`, `+5`, `+10`) placed in an auxiliary-map box:
- Computing remaining points in Java memory without moving physical chips causes **double-spending** if a phase runs in split clicks or if the human later runs a Defense Assistant dialog.
- Always implement a `syncPoolChips(String activeSlotKey, String reserveSlotPrefix, int remainingValue)` helper that removes/returns spent chips to reserve slots using exact minimal-chip decomposition (largest denomination first, breaking down a larger chip into change from reserve when needed).

### Trap 4: `TurnTracker` Double-Advance Guard

If your module includes VASSAL's built-in toolbar `TurnTracker` AND your AI plugin provides a "One-Click Next-Turn Admin" button:
- Players often click the toolbar `TurnTracker` first out of habit, then click "Run Next-Turn Admin", accidentally jumping two turns (e.g., T3 → T5).
- Store a `GlobalProperty` (e.g., `LastAdminCompletedTurn` or `PendingTurnAdvance`) or compare `TurnTracker`'s current turn against `lastProcessedTurn`: if `TurnTracker` is already ahead of `lastProcessedTurn`, run admin for the current turn **without** incrementing `TurnTracker` again.

### Trap 5: Exact `MutableProperty` / Piece Property Lookup

- Note that `Map.placeOrMerge(piece, pt)` accepts **map coordinates** `(mx, my)` and automatically applies stacking/merge rules. Be careful when placing a marker underneath vs on top of units (use `DoesNotStack` / `GamePieceLayer` configured in `buildFile.xml`).
- When moving a unit from a `Stack`, verify whether the destination hex already holds opposing combat units — enforce the **zero mixed-faction hexes** invariant immediately on entry/overrun/landing.
- Test piece cloning/spawning from `PiecePalette` or dedicated pool templates, and check `Decorator.getOutermost(p)` before inserting into a map so traits are never stripped.

## 5. Multi-Version Build Hygiene

- Always separate `src/` (Java AI), `build_scripts/` (Python `.vmod`/`.vsav`/`ai_map.txt` builders), `verify/` (`VerifyVmod.java`), and release artifacts (`<Module>_vX.Y.vmod`).
- Keep `ai_map.txt` deterministic (sorted hex/slot keys) so diffs across map edits stay readable.
- Embed a `data/version.txt` or `BuildInfo` constant matching `buildFile.xml` `version` attribute and display it in the AI menu header/footer.
