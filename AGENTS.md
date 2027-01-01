# FOLKLORE project instructions

Read PROJECT_STATE.md and NEXT_TASK.md first. The full creative specification is FOLKLORE_Master_Prompt.txt; preserve all 14 classes, 42 specializations and all full-release requirements. Read the relevant sections of docs/ before changing a system. Do not repeat planning from scratch.

## Resume protocol

- Inspect the actual current code in src/ and/or the open Roblox Studio place before changes. The exported place is place/FOLKLORE.rbxl, originally "el sibon" (reported online PlaceId 79278594726171). Use a copy for testing and do not overwrite/publish without authorization.
- The latest PROJECT_STATE.md overrides the stale resume text in ServerStorage.PROJECT_STATE and the historical docs. No new tests have been run in the handoff environment.
- Confirm the environment and tools actually available. Do not claim to control Studio or GitHub without access. If Studio is unavailable, work on source with an explicit untested label.
- Preserve the Folklore namespace, existing remotes, module names, class ids, server-authority decision ADR-1 B and service contracts unless an explained change is approved.
- Continue NEXT_TASK.md. Start with combat validation, not creating the game again. Make focused changes, preserve all existing working behavior and use server-side validation.
- Never sync reference/workspace-scripts into the production game. Review the unrelated imported Workspace content and its licensing before shipping; keep all new assets original or properly licensed.
- No paid gameplay advantages; accessibility alternatives for audio/information mechanics.
- No secret tokens, credentials or user data in Git.

## Before ending a session

1. Save all changed source and update the runnable place or document how to integrate it.
2. Update PROJECT_STATE.md, NEXT_TASK.md, docs/CHANGELOG.md, docs/KNOWN_ISSUES.md, docs/TEST_PLAN.md and relevant design documents.
3. Identify actual tests run, results, untested areas, new files, dependencies and next action.
4. Commit the reviewed changes when Git access is available. If not, export a complete updated package. Do not claim a commit or publish happened if it did not.
