# Cassette Beasts Blind Accessibility Mod Enhanced

![A high-contrast retro-synth banner on a deep midnight-navy background with a subtle glowing blue perspective grid along the bottom. On the left, a sleek angled 1980s cassette tape glows with electric cyan outlines, warm amber-gold reel rings, subtle raised Braille-style dot accents across the tape face, and vibrant cyan and gold sound waves radiating outward from every side. Beside the lower-right corner of the cassette sits a glowing icon of headphones surrounding a golden vertical audio waveform. On the right, large bold text reads "CASSETTE BEASTS" in white, "BLIND ACCESSIBILITY MOD" in warm gold, and "ENHANCED" in bright cyan. Centered along the bottom, a dark navy pill badge outlined in glowing gold reads "SCREEN READER READY - NVDA - JAWS - SAPI" in crisp white letters.](banner.jpg)

**Current Version:** `0.8.0` (Full main story playable start-to-finish — Road to `1.0.0`)  
**Maintained by:** DanialDGaming

## Download the Mod
- **[Click Here to Download the Mod (`cassette_beasts_blind_accessibility_mod_enhanced.pck`)](https://github.com/DanialDGaming/Cassette-Beasts-Blind-Accessibility-Mod-Enhanced-Release/releases/latest/download/cassette_beasts_blind_accessibility_mod_enhanced.pck)** — Direct 1-click download of the mod file (always downloads the latest version).
- **[Click Here to Download the Quick Start & Hotkeys Guide (`QuickStart_and_Hotkeys.txt`)](https://github.com/DanialDGaming/Cassette-Beasts-Blind-Accessibility-Mod-Enhanced-Release/releases/latest/download/QuickStart_and_Hotkeys.txt)** — Optional plain-text guide you can open in Notepad.
- *Tip:* Only download `cassette_beasts_blind_accessibility_mod_enhanced.pck` (plus the optional text guide if you want it). If you visit the [Releases page](https://github.com/DanialDGaming/Cassette-Beasts-Blind-Accessibility-Mod-Enhanced-Release/releases/latest), you can ignore `Source code (zip)` and `Source code (tar.gz)` that GitHub adds automatically at the bottom.

## Jump To
- [Requirements & Installation](#requirements--installation)
- [Features](#features)
- [Hotkeys & Controls Reference](#hotkeys--controls-reference)
- [Troubleshooting](#troubleshooting)
- [Credits & Attribution](#credits--attribution)

> **Note:** This is a download-only release page shared so blind and low-vision players can easily download and play the mod. Pull requests, issue submissions, and community modifications are not being accepted here.

**Cassette Beasts Blind Accessibility Mod Enhanced** is a screen-reader accessibility mod for [Cassette Beasts](https://cassettebeasts.com/) (built and tested for game version 1.8.2 on Windows) designed for blind and low-vision players.

## Project Overview & Evolution

This project builds directly upon the foundational work of the original *Cassette Beasts Access* mod created by **patricus**. The original mod provided the essential starting PCK structure, the Tolk screen-reader bridge, the initial target registry and auto-walk foundation, and early menu and battle narration that made playing Cassette Beasts with a screen reader possible in the first place.

**Cassette Beasts Blind Accessibility Mod Enhanced** expands upon that foundation with major upgrades, bug fixes, and new blind accessibility systems, including:

- A rewritten, ability-aware overworld navigation and pathfinding system that understands unlocked movement abilities (Swim, Glide/Flight, Magnetism, Bulletino Dash, and Vine Climb).
- Player-directed exploration tools, including directional compass auto-explore, a 360-degree surroundings scanner, live exploration radar callouts, and an **Explore** catalog for unvisited map frontiers and high vantage points.
- Quest-giver and rumor-giver NPC status labels (`Has Quest`, `Hear Rumor`, `Reward Ready`, and `Quest Objective`) plus a dedicated **Available Quests** catalog category.
- Expanded battle accessibility, including combatant slot inspection (`1` through `6`), elemental chemistry and effectiveness icon readouts when targeting, and direct Fusion meter and Fusion command shortcuts.
- Repaired and expanded UI narration across the Quest Log, Ranger Noticeboard, Stamp Card, Shop and Exchange menus, Bestiary, Pause Map fast travel pins, cutscenes, illustrations, and conversation choice prompts.
- Environmental and status readouts covering location, sector coordinates, elevation, time of day, and active weather conditions.

This is a third-party community fan mod and is not affiliated with Bytten Studio or Raw Fury.

---

## Credits & Attribution

- **Original Creator:** Warm thanks and full credit go to **patricus**, creator of the original [*Cassette Beasts Access* (`cassette_beast_access`)](https://git.posix.live/patricus/cassette_beast_access) mod. The original base PCK setup, target registry design, terrain/collision reader, and foundational narration architecture were vital to getting this enhanced edition off the ground.
- **Enhanced Edition Maintainer:** **DanialDGaming** — ability-aware navigation rewrite, exploration systems, quest-giver catalog labeling, battle target chemistry readouts, UI menu repairs, and expanded hotkeys.
- **Screen Reader Bridge:** Powered by [Tolk](https://github.com/dkager/tolk) for communicating with NVDA, JAWS, System Access, ZoomText, and Windows SAPI.

---

## Features

### 1. Ability-Aware Pathfinding & Auto-Navigation
- **Multi-Modal Ability Routing:** The overworld pathfinder (`NavProfile`, `NavGraph`, `NavRegion`, `TileMapper`, and `MapNavigator`) checks which movement abilities you have unlocked and routes through them automatically:
  - **Swim (`dive_berg`):** Routes across water bodies and onto shore landings when Swim is unlocked, while treating deep water as impassable before Swim is unlocked.
  - **Climb (`climb`):** Scales climbable vine walls and vertical cliff faces up to 12 meters high when Vine Climb is unlocked.
  - **Glide & Flight (`glide` / `flight`):** Launches across gaps, ledges, and updrafts, factoring in the extra vertical lift when Flight is unlocked.
  - **Magnetism (`magnetism`):** Uses levitator magnets and magnetic pylons to cross vertical and horizontal gaps and auto-activates magnetism along those route segments.
  - **Bulletino Dash (`dash`):** Routes through breakable boulders/crates and opposing wind currents, automatically dashing to smash obstacles or push through wind tunnels.
- **Ability Target Labeling:** Breakable obstacles, magnetic nodes, updrafts, wind currents, and water crossings are listed in the catalog and clearly announce whether you can use them now or which ability they require.
  - **Unlocked Objects Category:** Placed right after **Switches** in the catalog to list newly opened doors, gates, active elevators/moving platforms, unlocked chests, and dungeon entrances after solving puzzles.
- **Distance Tracking, Live Ability Callouts, Fast Travel Hints & Auto-Sprint Toggle:** Movement abilities automatically announce themselves during both auto-navigation and manual play (`"Climbing."`, `"Gliding."`, `"Flying."`, `"Updraft."`, `"Swimming."`, `"Magnet."`, plus `"Landed."`, `"Left water."`, and `"Magnet off."`). Press `V` to hear your active ability and stamina along with remaining walking distance (or current target distance when standing still), press `Ctrl + C` to toggle automatic announcements every 10 meters traveled (on by default), and press `Ctrl + V` to toggle automatic straightaway sprinting/dashing during auto-navigation (off by default—walks at normal speed unless toggled on). Distant overworld targets (`> 200m`) also mention closer unlocked fast travel pins.

### 2. Player-Directed Exploration
- **Directional Compass Cruise (`Alt + Arrow Keys`):** Press `Alt + Up`, `Alt + Down`, `Alt + Left`, or `Alt + Right` to auto-navigate continuously North, South, West, or East along walkable terrain. If your path ends, the mod explains why (such as a cliff up, drop-off, water, or wall ahead).
- **360-Degree Surroundings Scanner (`C`):** Scans North, East, South, and West up to 40 meters and reports how far you can walk in each direction, what terrain or ability feature lies ahead, and the nearest point of interest in each sector.
- **Live Exploration Radars (`Ctrl + R` and `Ctrl + O`):** Both off by default. Press `Ctrl + R` for the **Manual Navigation Radar** (immediate target orientation pulse, turn/opening/approach cues, cliff/drop-off/obstacle warnings with best open side direction, and overworld region crossings while suppressing Magnetism). Press `Ctrl + O` for the **Nearby Object Radar** (calls out nearby doors, chests, switches, items, interactables, destructibles, magnets, and updrafts as you walk past them).
- **Points of Interest, Locations & Explore Categories:**
  - **Points of Interest:** Placed right after **Markers** to list high-frequency buildings, services, and landmarks within your current area (such as Harbourtown shops, café, Town Hall, Noticeboard, or interior services).
  - **Locations:** Lists revealed overworld map regions so you can auto-walk directly to named areas.
  - **Explore:** Identifies the nearest unexplored map frontiers by compass direction as well as nearby high vantage points.

### 3. Quest-Giving NPC Labels & "Available Quests" Category
- **Clear Quest Status Tags:** NPCs and noticeboards are inspected for active overhead markers, quest states, and rumor tips and labeled in plain English:
  - `<Name>, Has Quest` — NPC or noticeboard offering a brand-new unstarted quest.
  - `<Name>, Hear Rumor` — Townsfolk or cafe NPC offering an uncollected rumor tip.
  - `<Name>, Reward Ready` — NPC or noticeboard waiting for you to turn in a completed quest or claim a stamp-card threshold reward.
  - `<Name>, Quest Objective` — Active target for your currently tracked quest.
- **Available Quests Category:** Placed right after **People** in the navigation catalog (`All`, `People`, `Available Quests`, `Items`, `Interactables`, `Doors`, `Switches`, `Encounters`, `Markers`, `Locations`, `Explore`, `Waypoints`), allowing you to filter busy towns down to only the characters and noticeboards with a quest, rumor, or reward waiting for you. Automatically hides itself when empty.

### 4. Battle Accessibility & Elemental Matchup Readouts
- **Elemental Effectiveness & Chemistry Preview:** When selecting a target in battle, the mod reads the on-screen elemental matchup and status preview icons aloud—announcing **Advantage**, **Disadvantage**, **Chemistry buff**, **Elemental debuff**, **Transmutation**, or **Wall break**, along with the exact reaction name (such as *Soaked*, *Burned*, *Conductive*) and any buffs or debuffs the move will inflict or apply.
- **Combatant Inspection Hotkeys (`1`–`6` and `Ctrl + 1`–`6`):** Instantly check the form, elemental type, tape health, backing human health, and active status effects of your player character (`1`), partner (`2`), primary and secondary enemies (`3`, `4`), and extra or summoned combatants (`5`, `6`), or hold `Ctrl` with `1`–`6` to check their Action Points (AP).
- **Fusion Meter & Direct Fusion Shortcut (`F` and `Ctrl + F`):** Press `Ctrl + F` at any time in battle to hear your Fusion meter percentage or readiness, and press `F` on your turn at the order wheel to queue or cancel Fusion (or Unfuse) directly.
- **Wild-Encounter Collected Check (`C` and `Ctrl + C`):** Press `C` during wild encounters to check whether every living wild monster (including both halves of Wild/Rogue Fusions and Bootleg types) is already owned in your party, Tape Storage, or Bestiary. Press `Ctrl + C` in battle to toggle including tape star grades.
- **Full Battle Commentary & Post-Battle EXP:** Reads move costs, power, accuracy, and descriptions; narrates every action, multi-hit damage total, reaction, status change, recording outcome, and knockout; and announces post-battle experience points, level-ups, and tape star upgrades.

### 5. Repaired & Expanded UI Menus, Settings Tab, Map & Credits
- **Built-In Accessibility Mod Settings Tab & Screen Reader Presets:** Opens inside Cassette Beasts' native **Settings** menu (switch tabs with `Ctrl + Left / Right` or `Page Up / Page Down`), offering one-press **Optimal Navigation** (60 FPS, Less Pop-In) and **Battery Saver** (30 FPS, Low CPU) presets with undo support, all 11 auto-saving mod toggles, plain-English `I`-key descriptions, and a safe **Reset to Defaults** button.
- **First-Letter Menu Jump (`Alt + A`–`Z`) & Sticker Filter (`Ctrl + U`):** Jump straight by letter across all Inventory tabs (including Stickers across pages), Tape sticker lists, Battle Move picker, Tape Storage, and Bestiary. Press `Ctrl + U` in the Stickers tab to toggle skipping incompatible stickers.
- **Conversation Choice & Previous Dialogue Review (`I` and `Ctrl + I`):** Press `I` during a conversation choice to re-read the focused choice option, or press `Ctrl + I` to re-read the previous dialogue line and speaker question without moving focus off your current choice.
- **Pause Map Fast Travel (`F` / `Shift + F`) & Fusion Radar (`R` / `Shift + R`):** On the pause menu map, press `F` / `Shift + F` to cycle unlocked fast travel pins (including dynamic pins like Night's Bridge Station) and press `Enter` to fast travel, or press `R` / `Shift + R` to cycle active Rogue Fusions closest-first with remaining timer and nearest fast travel stop.
- **Quest Log, Noticeboard & Stamp Card Narration:** Reads quest titles, tracking status, full descriptions, active progress steps, real Fused Material progress, obtained Archangel song clues, and available button actions. Press `Ctrl + Enter` to trigger secondary quest actions.
- **Shop, Exchange & Buy Box Narration:** Reads item and sticker descriptions, lot quantities, resource costs, owned amounts, and current currency totals.
- **Cutscenes, Illustrations & Accessible Scrolling Credits:** Automatically reads passive cutscene captions, song lyrics, new-game intro text, visually verified audio descriptions for full-screen Illustration cutscenes, and self-paced scrolling credits narration (with `Space` or `P` to mute/resume).
- **Visual Audio Descriptions (`G` and `Ctrl + G`) & Accessible Character Creator:** Visually verified audio descriptions for all 34 named characters and partners, all 24 Archangel boss forms, all 143 Cassette Beasts, all 14 Bootleg elemental palettes, Partner/Rogue/Unstable Fusions, generic townsfolk/merchants, and your customized player character. Inside the Character Creator (new game or home closet mirror), every style and color swatch reads cleanly in plain English, `I` describes what the focused style, accessory, or color looks like, `Ctrl + S` applies changes without closing, pressing **Randomize** announces your full new look, `G` or `Ctrl + G` reads a live preview of your unsaved character, and text boxes (`Your Name`) announce cursor letters, deletions, and `Ctrl + I` spelling.
- **Location, Time & Weather Readout (`L`):** Reports your current region and building name, overworld map sector, 3D coordinates and elevation, current time of day, and active weather or lighting conditions.

---

### 6. Puzzle Accessibility & Kuneko Altar Markers
- **Spoken Switch Labels (`Switches` category):** Levers, wall buttons, floor plates, and switches in a 3x3 switch grid are now listed in **Switches** with their state, behavior, and what device they control, for example `Lever (Off, controls Door)`, `Wall Button (On, Timed, controls Gate)`, `Floor Button (Off, Requires Weight, controls Elevator)`, or `Grid Switch Row 2 Column 3 (On)`. When one is used, the mod announces what it did, which door, gate, chest, or platform it works, and how far away that is.
- **Switch Grid Progress:** After each grid switch press, the mod says which switch you toggled and how many grid switches are on, and announces `Switch grid solved!` when a solution pattern matches (including multi-solution grids).
- **Sign and Arrow Puzzle Guidance (Sequential Buttons):** Floor plates in a sequence are labeled `Sequential Button 1 (Start)`, `Sequential Button 2 (Next in Sequence)`, `Pressed`, `Solved`, or `Decoy`. When you step on a correct plate, the mod announces the arrow's compass direction and the distance to the next plate and automatically selects it in **Switches**, so `Z` or `Shift + Home` auto-walks you straight to it. Stepping on a decoy or an out-of-order plate tells you the sequence reset and selects the start plate again.
- **Auto-Solve Nearby Puzzle (`P`):** Press `P` to solve the puzzles around you. It completes sequential button puzzles, switch grids, floor plates, levers, wall buttons, water wheels, and placement/lift puzzle triggers (everything in the current building or dungeon, or within 55 meters on the overworld). Doors, gates, and chests they work then open through the game's own wiring, the navigation cache and target catalog automatically refresh so you can immediately auto-walk through newly opened paths, and the mod speaks a summary of what was solved. Bare `P` no longer opens the Party screen (use the Pause Menu for that); `Ctrl + P` and `Ctrl + Shift + P` are unchanged.
- **Universal Dungeon Guidance & Morgante's Song Routing (`N` / `Ctrl + N`):** Full spoiler-friendly `Markers` routing, automatic step-change announcements, and puzzle guidance across all 12 dungeons and all 12 Morgante's Song ritual locations (including carry-safe walking and `P` ritual placement assist). Press `N` for quick puzzle status or `Ctrl + N` anytime for full room help.
- **Kuneko "Don't You Want Me" Altar Markers:** While that quest (or one of its Altar rumors) is tracked, the Air, Water, Fire, and Earth Elemental Altars you still need appear in **Markers** with their region, so you can select them and auto-walk to them. They disappear when the quest step is finished or the quest is no longer tracked.

## Hotkeys & Controls Reference

### Overworld Navigation & Exploration Hotkeys
These hotkeys are active while walking in the overworld or inside buildings (and automatically yield when a menu, dialogue box, or battle is open):

| Hotkey | Action |
|---|---|
| `Page Up` / `Page Down` or `Ctrl + Up` / `Ctrl + Down` | Cycle through targets in the current category |
| `Ctrl + Page Up` / `Ctrl + Page Down` or `Ctrl + Left` / `Ctrl + Right` | Cycle target category (`All`, `People`, `Available Quests`, `Items`, `Interactables`, `Doors`, `Switches`, `Unlocked Objects`, `Encounters`, `Markers`, `Locations`, `Explore`, `Waypoints`) |
| `Ctrl + T` | Jump directly to the `Markers` category and announce the first marker |
| `Home` | Announce the selected target and its distance |
| `V` | Announce active ability and stamina (when using Gliding, Flight, Updrafts, Swimming, Climbing, or Magnet) along with remaining walking distance during auto-navigation, or current target distance when standing still |
| `Shift + Home` or `Z` | Start auto-navigation (auto-walk) to the selected target (press `Z` again, move manually, or press `Escape` to cancel) |
| `Shift + End` or `X` | Teleport to the selected target (escape hatch when terrain blocks pathfinding) |
| `Ctrl + End` or `Ctrl + Z` | Return to the nearest open, well-connected ground when stranded on an isolated ledge or pocket |
| `Alt + Up / Down / Left / Right Arrow` | Start or redirect directional compass auto-explore (North, South, West, or East) |
| `C` | Scan surroundings in all four cardinal directions (distance, cliffs, drops, water, ability features, and nearest point of interest) |
| `Ctrl + C` | Toggle automatic 10-meter distance announcements during auto-navigation (on by default; announces "Distance tracking on" / "off") |
| `Ctrl + V` | Toggle automatic straightaway sprinting/dashing during auto-navigation (off by default; announces "Auto sprint on." / "Auto sprint off.") |
| `Ctrl + R` / `Ctrl + O` | Toggle **Manual Navigation Radar** (`Ctrl + R`) or **Nearby Object Radar** (`Ctrl + O`) — both off by default |
| `Ctrl + F` | Toggle Auto-Walk Route Failsafe (on by default) |
| `N` / `Ctrl + N` | Read short / full Puzzle Guidance for the current dungeon or ritual spot |
| `Ctrl + K` | Write a debug snapshot (version, location, nav state, and last 5 spoken lines) to `%APPDATA%\CassetteBeasts\mod_debug.log` |
| `P` | Auto-solve nearby puzzles (sequential buttons, switch grids, plates, levers, wall buttons, water wheels, and puzzle triggers), refresh navigation paths, and speak a summary |
| `Ctrl + P` | Mark your current standing position as a waypoint (up to 8 waypoints) |
| `Ctrl + Shift + P` | Delete the currently selected waypoint |
| `Ctrl + Home` | Run a route-planning check to the selected target without moving |

### Overworld Movement & Ability Controls

| Key | Action |
|---|---|
| `Arrow Keys` or `W / A / S / D` | Move character in the overworld and navigate menus |
| `Space` / `Shift` | Jump, Glide / Flight (in air), and Dash / Swim |
| `R` | Activate Magnetism |
| `Ctrl + Space` | Toggle climbing vines and climbable cliff walls (`Ctrl` stays free for mod shortcuts) |
| `E` or `Enter` | Interact with NPCs and objects, confirm selections, or pick up/put down objects |

### Status, Environment & General Hotkeys

| Hotkey | Action |
|---|---|
| `H` | **In Overworld:** Read player health/form, partner health/form, stamina, current region, and tracked quest. **In Battle:** Read full party, ally, and enemy health and AP summary |
| `L` | **In Overworld:** Read current location name, map sector, coordinates, elevation, time of day, and weather/environmental conditions |
| `T` | **In Overworld:** Read the currently tracked quest (title, active step, and description) |
| `G` | Read visual audio description of the current dialogue speaker (including during choice menus and shop/exchange screens), Illustration cutscene, focused Bestiary/Party/Storage monster or partner, battle target or last inspected combatant (`1`–`6`), selected overworld People/Monsters/Encounters target (or active partner), or live unsaved Character Creator preview |
| `Ctrl + G` | Describe your own customized player character's current hairstyle, outfit, accessories, and colors (live unsaved preview inside the Character Creator) |

### Menu, Dialogue, Quest Log & Map Hotkeys

| Hotkey | Action |
|---|---|
| `I` | Read detailed description of the focused control (item/sticker details, tape stats and stickers, move stats, bestiary bio, quest log details and song clues, stamp card slot, shop cost, battle target elemental preview, or current dialogue/choice option) |
| `Ctrl + I` | Read the previous dialogue line and speaker prompt while a conversation choice list is open, keeping focus on your current choice |
| `Ctrl + Enter` | Trigger the secondary action in the Quest Log or Noticeboard (play Archangel song, inspect Stamp Card, view quest on map, or open an accepted noticeboard quest in the Quest Log) |
| `F` / `Shift + F` | **On the Pause Map:** Cycle forward / backward through unlocked fast travel locations and focus their map square (press `Enter` to fast travel) |
| `Ctrl + P` | **On the Pause Map:** Mark or unmark the currently focused map square as a navigable waypoint |

### Battle Hotkeys

| Hotkey | Action |
|---|---|
| `1` – `6` | Read combatant status, form, elemental type, tape health, backing health, and status effects (`1`: Player, `2`: Partner, `3`: Enemy 1, `4`: Enemy 2, `5`–`6`: Extra/summoned combatants) |
| `Ctrl + 1` – `6` | Read Action Points (AP) for combatant slots `1` through `6` |
| `F` | **At the Battle Order Wheel:** Queue or cancel Fusion (or Unfuse when already fused) |
| `Ctrl + F` | **In Battle:** Announce current Fusion meter percentage or whether Fusion is ready |

---

## Requirements & Installation

### Requirements
- Windows (required for the Tolk native screen-reader bridge).
- A legally owned copy of Cassette Beasts (Steam or GOG/Standalone).
- [NVDA](https://www.nvaccess.org/) (recommended, free) or another Tolk-supported screen reader running before launching the game.

### Installation Steps

1. Download **`cassette_beasts_blind_accessibility_mod_enhanced.pck`** using the [1-Click Mod Download link](https://github.com/DanialDGaming/Cassette-Beasts-Blind-Accessibility-Mod-Enhanced-Release/releases/latest/download/cassette_beasts_blind_accessibility_mod_enhanced.pck) (all required Tolk screen-reader files are bundled inside automatically — no extra DLL downloads needed).
2. Locate your Cassette Beasts installation directory:
   - **Steam:** Right-click *Cassette Beasts* in your Steam Library -> **Manage** -> **Browse local files**.
   - **Standalone / GOG:** Open the folder where Cassette Beasts is installed.
3. Inside the game folder, open the `mods` folder (create a new folder named `mods` if one does not exist) and place `cassette_beasts_blind_accessibility_mod_enhanced.pck` inside it.
   - **Upgrading from the original *Cassette Beasts Access* mod?** Delete any old `cassette_beasts_access.pck` from your `mods` folder first so the two files do not conflict.
4. Enable mod loading via the `-load-mods` launch argument:
   - **Steam:** Right-click *Cassette Beasts* -> **Properties** -> **General** -> **Launch Options** and enter `-load-mods`.
   - **Standalone / GOG:** Create a shortcut to `CassetteBeasts.exe`, open the shortcut's **Properties**, and add ` -load-mods` at the end of the **Target** field.
5. Start your screen reader (such as NVDA), then launch the game.
6. On the very first launch with mods enabled, the game displays a one-time "Enable mods?" confirmation prompt with **Enable** focused by default — press `Enter` once to confirm.
7. Open **Settings**, press `Ctrl + Left` / `Ctrl + Right` (or `Page Up` / `Page Down`) to reach the **Accessibility Mod** tab, and apply either **Optimal Navigation** (60 FPS, Less Pop-In) or **Battery Saver** (30 FPS, Low CPU).

### Troubleshooting
- **Windows Only:** Screen-reader speech relies on the Windows Tolk library (NVDA, JAWS, System Access, ZoomText, or Windows SAPI). Linux / Steam Deck / macOS are not currently supported.
- **No Speech with NVDA:** Ensure NVDA is running before launching Cassette Beasts. On first launch, the mod places helper DLLs next to `CassetteBeasts.exe`; if antivirus or folder permissions block that copy, check `%APPDATA%\CassetteBeasts\mod_debug.log` for a plain-English warning.
