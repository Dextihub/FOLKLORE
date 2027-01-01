# PROJECT STATE — FOLKLORE: The Forgotten

Snapshot date: 2027-01-01. Source: binary place exported by the user plus Claude's earlier documentation and the user's playtest report. Milestone 1 is implemented according to sources and earlier Claude tests. Milestone 2 is in progress and further along than the previous docs suggest.

## Environment and authority

- Original reported cloud place: `el sibon`, PlaceId `79278594726171`. The online place was not accessed by this handoff.
- Preserved local copy: `place/FOLKLORE.rbxl`. It includes 576 serialized instances, with 37 scripts extracted: 34 FOLKLORE scripts (including tests and one resume-note module) plus 3 unrelated Workspace rig scripts.
- `src/` contains byte-for-byte script sources with original Studio paths reflected as folders. See `reference/SCRIPT_INVENTORY.json`.
- Existing environment's Studio integration was reported by Claude. It was not available to the handoff environment. No new runtime tests performed here.
- Master prompt is the creative/design authority. This file is the current progress authority. The historical note in ServerStorage.PROJECT_STATE is intentionally preserved unmodified, but its "Next" list is obsolete.
- Network model ADR-1 B: traditional remotes with server validation. Character movement still uses Humanoid.WalkSpeed (interim).
- Rojo script-only mapping is provided as a proposed integration, not validated or installed.

## Current functionality

| Task | Status / evidence |
|---|---|
| M1 project architecture, shared data, networking, controllers, developer panel, tests | Present in source; earlier Claude docs report 15/15 at one stage. |
| M2.1 damage pipeline | Present; damage mitigation, conversion, crit, absorption, recursion eligibility; not a full ARPG implementation. |
| M2.2 stamina / poise | Meter module, server stamina state, stat HUD, enemy poise and stagger. |
| M2.3 attack timing | Light/heavy, windup and recovery, stamina costs, busy state. |
| M2.4 server hitboxes | Tagged enemy box overlap, one hit per model per attack. |
| M2.5 dodge | Implemented in source: Q/B, server cooldown and 0.25 s i-frames, local directional dash. Runtime validation pending. |
| M2.6 block / perfect guard / parry | Implemented in source: F/L1 hold, 0.18 s base perfect window + capped latency grace, facing check, normal guard stamina cost, attacker stagger, next attack counter bonus. User reports parry. Full regression pending. |
| M2.7 statuses | Definitions only, no StatusService runtime. |
| M2.8 animation layer | Placeholder swing/shield/dash visuals, no authored combat animations verified. |
| M2.9 lock-on/aim assist | Not identified in source. |
| M2.10 hit feedback | Basic damage numbers, stamina HUD, defense popups, training telegraph; polish not done. |
| M2.11 training dummy | Passive and aggressive variants, health bar, damage numbers, respawn, attack telegraphs and interruption. |
| M3 class framework | ClassDefinitions contains 14 classes and 42 specialization names, but no playable class framework/resources/abilities. |
| M4–M12 | Planned, not implemented in the inspected FOLKLORE scripts. |

## Current controls (source)
Left Shift/L3 sprint; mouse left/R1 light attack; R/R2 heavy; Q/B dodge; F/L1 block. Touch controls exist in source; real mobile/gamepad behavior is not verified.

## Test status

Earlier Claude docs report 18/18 before the defense update. The recovered snapshot has eight test modules with 22 explicitly defined test cases, including four Defense_Test cases. Their latest execution status is unknown. Run in Studio Play, server command context:
`require(game.ServerStorage.UnitTest.RunUnitTest)()`

Check the actual count and log results. Do not claim 22/22 without running the harness.

## Next action
See NEXT_TASK.md. Validate defense on the aggressive dummy first. Address regression issues, then implement the status framework and continue M2.
