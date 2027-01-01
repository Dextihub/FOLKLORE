# NEXT TASK — Milestone 2: combat verification and completion

Do not start a new project or implement the class system yet.

## A. Validate recovered snapshot
1. Open a test copy of place/FOLKLORE.rbxl, or the user's live test place only with authorization. Verify scripts/hierarchy against reference/SCRIPT_INVENTORY.json. If source or live place is newer, reconcile before edits.
2. Enter Play mode with a server and run `require(game.ServerStorage.UnitTest.RunUnitTest)()`; record actual results. Current source has 22 explicit cases; previous reported 18/18 predates defense.
3. Verify movement/sprint, light/heavy timings, stamina costs/regen, enemy damage/poise, dummy respawn and rate limits. SpawnAttacker is in the developer panel.
4. Facing the attacker, test normal F guard, correctly timed perfect guard, Q dodge, failed late dodge, rear attack, insufficient stamina, cooldown, counterattack and stagger interruption.
5. Confirm the local shield visual disappears when changing from guard to attack or dodge. Source currently clears the state but does not update the replicated Blocking attribute in those two transitions.
6. Confirm UI clicks do not fire combat and remote clients see appropriate effects. Test respawn, touch/gamepad and 2-player replication; explicitly record any tests not possible.

## B. Resolve confirmed regressions
- Synchronize Blocking state and visuals on all state transitions.
- Review dash displacement validation and hitbox reach, lag tolerance, cancellation, and duplicate-hit records.
- Add targeted tests for protection and state transitions where feasible. Preserve the existing remote schema and modular design.
- Review third-party Workspace content/rights before shipping; do not make those placeholder models dependencies.
- Do not silently change numerical balance.

## C. Continue M2 after A/B
Implement 2.7 runtime status framework, using StatusDefinitions and DamagePipeline, with explicit stack/refresh/expiry rules and source ownership; then 2.8 animation layer and 2.9 lock-on/aim assist, followed by hit feedback polish, controller and device/latency tests. Do not declare the milestone complete until the gate in docs/ROADMAP.md is met.

## Acceptance and handoff
Focused fixes and status system must integrate with existing code, preserve light/heavy and defense behavior, enforce server authority, avoid leaked connections/unbounded state, and document actual tests and pending issues. Update the handoff docs and export/commit before ending.
