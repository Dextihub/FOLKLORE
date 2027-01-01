# FOLKLORE: The Forgotten

Cooperative folkloric horror ARPG on Roblox. This repository is a recovery/handoff snapshot of work originally produced by Claude, with the original place and extracted script sources intact.

## Start here

1. Read [CLAUDE.md](CLAUDE.md), [PROJECT_STATE.md](PROJECT_STATE.md) and [NEXT_TASK.md](NEXT_TASK.md).
2. The complete creative and release requirements are in [FOLKLORE_Master_Prompt.txt](FOLKLORE_Master_Prompt.txt).
3. Open `place/FOLKLORE.rbxl` in Roblox Studio. It is the original user-exported binary place, not a reconstruction. Open a copy for testing; keep this backup unchanged.
4. Existing editable script sources are under `src/`. See `reference/SCRIPT_INVENTORY.json` for their exact Studio paths, original script types and hashes.
5. The 11 Claude documents are in `docs/` (the superseded project-state note is in `reference/`); new review notes distinguish the current snapshot from earlier claims.

## GitHub setup (Italian)

- Estrai lo ZIP. Apri o crea una repository GitHub **privata**.
- Carica il contenuto della cartella FOLKLORE_GitHub, non lo ZIP chiuso. I file README.md e CLAUDE.md devono essere alla radice.
- Puoi usare GitHub Desktop (clona la repository privata, copia i file nella cartella clonata, fai Commit e Push). Non aggiungere credenziali, chiavi o token alla repository.
- In Claude, connetti la repository al progetto se l'integrazione è disponibile, oppure carica i file di stato e il sorgente pertinente. Aggiorna il contesto dopo ogni push.
- Il collegamento a GitHub non modifica automaticamente il gioco in Roblox Studio.

## Source and Rojo

The proposed `default.project.json` maps only the 34 FOLKLORE scripts and their containers. All source was extracted verbatim. It does NOT recreate the scene, service settings, third-party models, or terrain. The 3 unrelated Workspace scripts are kept under `reference/workspace-scripts/` and are intentionally not mapped into Rojo. Their original runtime settings remain in the binary place.

Rojo configuration has been checked for JSON syntax and file references, but has **not** been built or connected in Studio. Do not connect it to the production place until tested against a disposable copy. The script-only mapping is intended to retain unknown instances, but a sync may still replace matching managed scripts. Back up the place first and inspect the synchronization diff. If using Rojo, verify the current installed version and plugin compatibility.

Do not edit Studio and the extracted source tree independently without reconciling changes. Until the Rojo workflow is validated, the Roblox place is the canonical runnable snapshot. Prefer Studio edits and export updated sources, or explicitly apply reviewed source changes to a copy of the place. Once validated, designate the source tree as canonical and keep place exports as milestones.

## Validation

This snapshot has been checked for script extraction fidelity, hierarchy and archive integrity. No Roblox Studio Play session, multiplayer test, Luau execution or Rojo build was performed during this handoff. Previous test results are attributed to Claude's documentation, not new results.
