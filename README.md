# TerraTech Legion Survive Save/Continue v0.7.2

An unofficial Windows mod that adds persistent Save/Continue support to **Survive** mode in TerraTech Legion.

The mod can preserve and reconstruct the player's Tech, elapsed run progression, scheduler and boss history, level and partial XP, score, rerolls, loose inventory, unopened crates, earned reward opportunities, and banned-block state. Press **F8** during supported gameplay to create an immutable checkpoint, then use the in-game Survive Run Menu to continue or revisit saved runs.

## Download

Download `TerraTech-Legion-Survive-Save-Continue-v0.7.2.zip` from the [v0.7.2 release](https://github.com/6k4yn6jnbb-cmyk/TerraTech-Legion-Survive-Save-Continue/releases/tag/v0.7.2). The steps below refer to the files inside that ZIP.

## Important disclaimer

> This is an unofficial hobby mod. It has been tested on one PC and one Steam account. Support for other accounts has only been simulated offline. It may stop working after game updates. Back up your files before installing. Install and use at your own risk. No compatibility guarantees or ongoing support are promised.

The mod is locked to the TerraTech Legion executable from the December 6, 2026 game update (Steam build 26564510), SHA-256:

`F18E98750E15459632510479BAD088736FBC7CA5A14B1575C25984CFCB93AAB5`

The installer refuses other builds instead of attempting an unsafe installation.

## What changed in 0.7.2

Version 0.7.2 fixes F8 saving and Continue on the December 6, 2026 game update, and gives the Run Menu a new look. See [RELEASE-NOTES.md](RELEASE-NOTES.md).

- **F8 saving works again.** v0.7.1 refused every save with "run could not be saved".
- **Continue works again.** The update's new pilot loadout replaced your saved Tech, so v0.7.1 refused to continue. The mod now turns the loadout off only while it continues a saved run.
- **Run tiles in the Run Menu.** Each run and save shows the game's own run card with level, time, threat and planet.
- **Tech picture on each tile.** New F8 saves store a picture of your Tech, shown on the tile. Saves made before 0.7.2 show your pilot instead. This picture has not been tested in the live game yet.

Version 0.7.1 made the mod work with the December 6, 2026 game update. Earlier versions switch themselves off on that update.

**Checkpoints saved before the update** must be converted once before Continue can load them. Close the game and run:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Convert-Checkpoints-To-0.7.1.ps1"
```

It copies your whole checkpoint folder first (next to it, named `LegionSuspendContinue-backup-<date>`). Then it changes only the game-version record in each checkpoint. Without converting, those checkpoints are refused.
## Required dependency: UE4SS

UE4SS is **not included** in this ZIP. Install it separately before installing the mod:

<https://github.com/UE4SS-RE/RE-UE4SS/releases>

This mod was tested with UE4SS reporting `v3.0.1 Beta #0`, Git SHA `f58e8f84`. Other UE4SS versions have not been tested. UE4SS must be installed in TerraTech Legion's `TerraTech_Legion\Binaries\Win64` directory and must provide:

`ue4ss\Mods\mods.txt`

Follow UE4SS's own installation instructions. UE4SS and TerraTech Legion are not redistributed by this package.

## Back up first

Close TerraTech Legion. Back up these locations if they exist:

1. Saved mod runs and checkpoints:

   `%LOCALAPPDATA%\TerraTech_Legion\LegionSuspendContinue`

2. Existing copy of the mod:

   `<TerraTech Legion>\TerraTech_Legion\Binaries\Win64\ue4ss\Mods\LegionSurviveResume`

The installer also creates a transactional backup of any replaced `LegionSurviveResume` mod. It does not delete saved runs.

## Install

1. Install UE4SS and confirm `ue4ss\Mods\mods.txt` exists.
2. Extract this entire ZIP to a normal folder. Do not run scripts from inside the ZIP viewer.
3. Close TerraTech Legion.
4. Open PowerShell in the extracted `TerraTech-Legion-Survive-Save-Continue-v0.7.2` folder.
5. Verify the download:

   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Verify-Package.ps1"
   ```

6. Install:

   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Install-LegionSurviveResume.ps1"
   ```

The installer searches the normal Steam installation and all Steam libraries listed in `libraryfolders.vdf`.

If automatic discovery fails, pass either the TerraTech Legion folder or its binary directory:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Install-LegionSurviveResume.ps1" -GameDirectory "D:\SteamLibrary\steamapps\common\TerraTech Legion"
```

Replace the example drive/path with your own Steam library.

### If another version is already installed

The installer refuses to overwrite an existing `LegionSurviveResume` folder unless explicitly authorized.

- Preferred: use the existing version's uninstaller first.
- Or install with transactional replacement:

  ```powershell
  powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Install-LegionSurviveResume.ps1" -ReplaceExisting
  ```

`-ReplaceExisting` backs up the complete previous mod and `mods.txt` before swapping files. If validation or installation fails, the transaction rolls back.

## Save a Survive run

1. Play Survive normally.
2. Leave shop/modification screens and wait until normal gameplay is active.
3. Press **F8** once.
4. Wait for the **Run Saved** notification.

The save is accepted only when the run is in a supported, coherent state. Saves are refused during boss fights and in the shop, and the message tells you why.

Checkpoints are stored below:

`%LOCALAPPDATA%\TerraTech_Legion\LegionSuspendContinue`

## Continue and manage runs

Start the normal Survive flow and select a Pilot, World, and difficulty. The Run Menu provides:

- **Continue Latest** — load the newest checkpoint for the selected Pilot, World, and difficulty.
- **Load Previous Run** — select an earlier run and checkpoint.
- **Start With Saved Tech** — begin fresh Survive progression using a Tech from a saved checkpoint.
- **Start New Run** — launch ordinary fresh Survive.

Each run and save in the menu has a tile showing its level, time, threat and planet, with a picture of your Tech for saves made with 0.7.2 or later.

**Restart the game before using Continue again** if you have already started a run in this session. The menu tells you when a restart is needed.

For Continue, the saved Tech appears first. Progression and the remaining state are reconstructed shortly afterward; a visible pause can occur during restoration. Do not press F8 while Continue is still restoring. The mod refuses saves until the transaction has fully committed.

Checkpoints are immutable. Saving after Continue appends a new checkpoint to the same run instead of replacing earlier checkpoints.

## Uninstall

Close TerraTech Legion, then run from this extracted folder:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Uninstall-LegionSurviveResume.ps1"
```

The uninstaller validates the installed immutable files and the exact backup before changing anything. It restores the pre-install mod and `mods.txt` state transactionally. Known runtime state such as `inventory-mode.txt` is handled separately. Unexpected modifications to executable or script files cause a safe refusal.

Saved runs and checkpoints are intentionally retained. To remove them, back them up and delete them manually only after you are certain they are no longer needed.

## Known limitations

- Tested on one Windows PC, one Steam account, and one exact TerraTech Legion executable build. Reports from other accounts are welcome.
- Steam only. Other storefront versions have not been tested.
- Tested with one UE4SS v3.0.1-compatible build; other UE4SS builds are unverified.
- Each game update switches the mod off safely until a matching version is released. The mod tells you in game when this happens.
- Runs are scoped to their Pilot, World, and difficulty.
- Continue needs a fresh game launch once a run has started in that session.
- Continue reconstruction can cause a visible pause.
- Natural early crate-type generation may occur before the game's applicable block-selection ban map is initialized.

## Package contents

- `Mod\LegionSurviveResume\` — exact 0.7.2 gameplay payload
- `Install-LegionSurviveResume.ps1` — transactional portable installer
- `Uninstall-LegionSurviveResume.ps1` — transactional rollback/uninstaller
- `Convert-Checkpoints-To-0.7.1.ps1` — one-time conversion of checkpoints saved before the December 2026 update
- `Verify-Package.ps1` — offline payload and checksum verification
- `package-manifest.json` — exact runtime hashes and supported executable hash
- `RELEASE-NOTES.md` — 0.7.2 changes and tested scope
- `THIRD-PARTY-NOTICES.md` — dependency information
- `SHA256SUMS.txt` — hashes of distributable files

## Support expectations

This is shared as a hobby project without compatibility guarantees or promised maintenance. Include the exact game version, UE4SS version, and relevant logs if you report a problem.
