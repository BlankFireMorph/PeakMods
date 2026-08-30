# Scout Gem Petrify Config for PEAK
Allows full configuration of petrify build-up when using Scout Gems and Relics.

### Features
- Sliders directly adjustable in r2modman's **Config Editor** or in-game via **BepInEx Configuration Manager**.
- Individual petrify sliders for Ambition, Generosity, Tenacity, Initiative, and Strange Gems.
- Optional percentage multiplier toggle.

### Network compatibility: 
- Works in single-player. 
- For multiplayer, **all players** (or at **minimum the host**) should have the mod installed with **matching config settings** to avoid desyncs.

---

<!-- STREAMING_CHUNK:Explaining r2modman import and configuration steps... -->
## Part 1: Installing into r2modman

### Method A: Local Import
1. Open **r2modman** and select your **PEAK** profile.
2. Go to **Settings** (left sidebar).
3. Scroll to **Import local mod**.
4. Select `ScoutGemPetrifyConfig.zip` (or choose `Select build / DLL` and choose `ScoutGemPetrifyConfig.dll`).
5. Launch the game by clicking **Start Modded**.

### Method B: Online Downloading
1. Search 'ScoutGemPetrify' directly into the search bar in R2modman's **online** tab.
2. Click on the mod containing the name and click 'Download with Dependencies'
3. Check it is download in the **installed** tab
4. Launch `PEAK.exe`.

---

## Part 2: How to Edit the Sliders in r2modman
1. Run the game once so BepInEx generates the configuration file `com.modder.peak.scoutgempetrifyconfig.cfg`.
2. In r2modman, click **Config Editor** on the left menu.
3. Click `com.modder.peak.scoutgempetrifyconfig.cfg` and select **Edit Config**.
4. Adjust each Scout Gem's petrify penalty value slider between `0.0` and `100.0` *or* Global multiplier from '0' to '2' (1 = 100%, 2 = 200%, etc...)
5. Click **Save** and start the game!
```eof