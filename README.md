![Gilla Open Source banner](docs/gilla-banner.png)

> **⚠️ DISCLAIMER: THIS PROJECT DOES NOT CONTAIN MALWARE.**

# Gilla Unity Project v71
Yo, I'm **Jay** (**@jaylen_58286_alt** on Discord). This Unity project was reconstructed from **Gilla build 481502 (v70)** and is now prepared as **project v71 (build 481503)**. See `CREDIT_AND_USE.txt` for the sharing terms. The original game and any third-party content retain their respective owners.

- **Discord:** `@jaylen_58286_alt` (Jay)
- *Not tested on a headset yet. It should work on Quest, though there might be some issues in VR.*

---

## ⚠️ IMPORTANT: Change My Server IDs!
The public ZIP has the service IDs cleared. Set your own Photon, PlayFab, and Meta/Oculus IDs before using online features or publishing a build. The local working copy may still contain the maintainer's IDs.

| Setting | File Path | Field |
| :--- | :--- | :--- |
| **Photon Fusion App ID** | `Assets/Resources/PhotonAppSettings.asset` | `AppIdFusion` |
| **Photon Voice App ID** | `Assets/Resources/PhotonAppSettings.asset` | `AppIdVoice` |
| **PlayFab Title ID** | `Assets/PlayFabSDK/Shared/Public/Resources/PlayFabSharedSettings.asset` | `TitleId` |
| **LIV Tracking ID** *(optional)* | `Assets/Resources/LckSettings.asset` | `TrackingId` |

---

## What's Inside

### Game Modes & Maps
* **Be The Monster:** Play as a monster and hunt other players across 4 maps (*The Plant, Backrooms, The Caves,* and *Halls*) with 4 modes: 1 Monster, Infection (2+ players), Shapeshifter (3+), and 2 Monsters (4+).
* **Server Panel (Private Rooms Only):** A VIP takes control and picks the map, mode, game length (1 to 30 mins), monsters, and announcer toggle. When nobody is in control, it reverts to voting.
* **Sandbox:**
  * Warehouse packed with dummies, explosives, crates, drums, and a hydraulic press (plus a separate dummy pad room).
  * PvP zone past the red line.
  * **The Shredder:** Throw props, dummies, bodies, or yourself inside and watch the pieces ride out on the conveyor belt.
  * Water balloons from the splash bucket & Don't Splash.

### Monsters
* Grinner, Robot, Pickaxe, Rot, Crush, Mako, Angel, and more — full gore system with torn-off limbs, heads, wounds, and bodies left behind.
* Robot's saw cuts on contact; Crush's fist smashes bodies into chunks.
* Climb walls, crouch (right stick click), and jump (left stick click) as a monster. Pickaxe's pick sticks into walls and can grab/pry apes.
* Unlock monster skins from the daily crate and equip them in the Gilla Lab's `MONSTERS` tab.

### Mining
* Explore the Caves and Deep Mines (via the lift) for copper, silver, gold, cyanite, emerald, and giant ore growths.
* Sell ores in the recycler for **Bolts** and spend them in the Bolt Shop for the **Obsidian Pickaxe**, **Tactical Backpack**, and **Tablet**.

### Shop, Cosmetics & Extras
* Cosmetics, skins, toys, and bundles (Cowboy, Nerd, Boss, VIP) bought with **Coins**. Includes mouth (tongue, teeth, pacifier, etc.) and hand cosmetics.
* Mod menu add-ons: **Size**, **Punch**, **OP**, and **Teleport** menus.
* Doors that slice players in half and tear off arms.
* In-game computer (room codes, color, settings, parties, audio), friends system, following LIV camera, and server-checked staff roles/tags.
* Full desktop controls for testing without VR, tuned to run on Quest.

---

## How to Run It
1. Install **Unity 6000.3.21f1** (include **Android Build Support** if building for Quest).
2. Extract/open the project folder in **Unity Hub** (around 5 GB, so the first import will take a bit).
3. Open `Assets/Scenes/Loading.unity` and hit **Play**.
4. To build for Quest: switch target to **Android** (`File → Build Profiles`), plug in your headset, and use **Build And Run** or `Gilla → Build Quest APK`.

---

## Desktop Controls

| Key | Action |
| :--- | :--- |
| **W A S D** | Walk |
| **Shift** | Sprint |
| **Space** | Jump |
| **Left Ctrl** | Crouch |
| **Hold Right Mouse** | Look around |
| **F** | Fly (`Space` / `Ctrl` to move up/down) |
| **N** | Noclip while flying |
| **Z** | Click mode (left click presses whatever is under your cursor) |
| **Left Mouse** | Grip with both hands |
| **Q / E** | Grip with left / right hand |
| **R** | Light the dynamite you're holding |
| **M** | Open / close the mod menu |

---

## Setting Up Your Own Servers (Photon & PlayFab)
Create one **Photon Fusion** app and one **Photon Voice** app at [photonengine.com](https://www.photonengine.com), and create a title at [playfab.com](https://playfab.com).

### Option A: Standard Setup (Economy Legacy)
1. **Currencies:** Go to `Economy (Legacy) → Currencies` and add:
   * `CO` — **Coins** (Initial deposit: `500`)
   * `BO` — **Bolts** (Initial deposit: `0`)
2. **Catalog:** Go to `Economy (Legacy) → Catalogs`, create a catalog named `Cosmetics`, and upload `PlayFab/GillaCatalog_Cosmetics.json`.
3. **API Features:** Go to `Title settings → API Features`:
   * **Uncheck** *Disable player creation using Client/LoginWithCustomId* (otherwise nobody can log in).
   * **Enable** *Allow client to add virtual currency* and *Allow client to subtract virtual currency*.
4. **CloudScript:**
   * Open `PlayFab/CloudScript/gilla_cloudscript.js` and replace `YOUR_PLAYFAB_ID` inside the `STAFF` block with your own PlayFab ID (found under **Players** after pressing Play once). Optionally add your Discord webhook to `DISCORD_WEBHOOK_URL`.
   * Upload and deploy the script under `Automation → CloudScript (Legacy) → Revisions`.
5. **Owner Menu:** Press Play again and hold **Y** on the left controller (or press **M** in the editor). Grant `CreatorTag`, `BetaTag`, or `VipTag` in a player's inventory for special name tags.

### Option B: PlayFab Titles Created After Nov 1, 2026 (Economy v2)
PlayFab blocks Legacy Economy on newer titles, so the project automatically falls back to **Economy v2**:
1. In Unity, go to `Gilla → PlayFab → Upload Economy v2 Catalog`, enter your **Title ID** and **Secret Key** (`Title settings → Secret Keys`), and hit **Upload** (the key isn't saved). This automatically creates `CO`, `BO`, and all cosmetics/bundles.
2. Still **uncheck** *Disable player creation using Client/LoginWithCustomId* in `API Features` (no need to touch virtual currency toggles).
3. Deploy the **CloudScript** as shown above (it handles starting Coins and earned Coins/Bolts in v2).
4. To grant items manually, go to `Players → [Player] → Inventory (V2)` and add items by Friendly ID (e.g., `PartyHat`, `CO`, or `Cowboy`). *(To force Economy v2 on older titles, set Economy to `V2Only` in `Assets/Resources/GillaEconomySettings.asset`.)*

---

## Notes
* **Bakery** is not included since it's a paid Asset Store tool, but all baked lighting is already in the project and works out of the box.
* Fan-made project — not affiliated with Gilla's original developers.
* Released & decrypted by **Jay** (Discord: `@jaylen_58286_alt`).
