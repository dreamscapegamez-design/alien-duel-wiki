# 🛸 Alien Duel Wiki

> **A fast-paced 2-player local PvP alien brawler playable directly in your browser.**  
> 🎮 **[Play Alien Duel Live](https://netlify.app)**

---

### 📑 Quick Navigation
- [🎮 Gameplay & Controls](#-gameplay--controls)
- [🏠 Lobby, Economy & Cheats](#-lobby-economy--cheats)
- [👽 Skins & Abilities](#-skins--abilities)
- [🗺️ Maps & Arenas](#️-maps--arenas)
- [🛠️ Custom Map Creator](#️-custom-map-creator)

---

## 🎮 Gameplay & Controls

Matches are played in a **First to 5 Kills** format. **8 ranged/special weapons** drop from the sky in parachute crates alongside default **melee**. Environmental deaths (lava, sharks, lasers, drawbridge) award the kill to the opposing player.

### ⚡ Movement Mechanics

| Mechanic | How It Works |
| :--- | :--- |
| **Acceleration** | Smooth, momentum-based horizontal movement. |
| **Coyote Time** | Brief grace window to jump after walking off a ledge. |
| **Jump Buffering** | Pressing jump right before landing triggers an immediate jump on impact. |
| **Drop-Through Platforms** | Press Down (`S` or `↓`) to drop through one-way platforms. |

### 🕹️ Controls

| Action | Player 1 | Player 2 | Touch & Gamepad |
| :--- | :---: | :---: | :--- |
| **Move / Drop** | `W` `A` `S` `D` | `↑` `←` `↓` `→` | On-screen Touch Pads / Gamepad 1 & 2 |
| **Attack / Grab** | `E` | `/` | Touch / Gamepad Face Buttons |
| **Ability 1** | `Q` | `,` | Touch / Gamepad Triggers |
| **Ability 2** | `Z` | `.` | Touch / Gamepad Triggers |
| **Switch Lobby Tab** | `Tab` | `Tab` | Click / Tap |
| **Pause Game** | `Esc` or `P` | `Esc` or `P` | On-screen Pause Button |

> **💡 How to Start a Match:**  
> Open the **Lobby** tab and have **both players** press their Attack key (`E` and `/`) to ready up.

---

## 🏠 Lobby, Economy & Cheats

The lobby features a festive **Christmas theme** with falling snow and a Santa-alien sleigh across five tabs: **`Lobby`**, **`Shop`**, **`Locker`**, **`Settings`**, and **`Advent`**.

### 💰 Coin Rewards & Multipliers
* **Participation:** `+10 Coins` per round
* **Eliminations:** `+25 Coins` per kill
* **Match Victory:** `+50 Coins` for winning
* **Difficulty Bonus:** Total coins are multiplied by **`×1.25` to `×2.0`** based on the map's star rating.

### 🛒 Shop & 🎄 Advent Calendar
* **Daily Shop Rotation:** Features **Rare-or-better** skins at fixed coin prices.
* **Loot Crates:** **5 crate tiers** with varying luck odds (**`0.1%`** chance for a Secret skin in any crate).
* **Advent Calendar:** **24 doors** tied to real-world December dates. Opening **Door 24** unlocks **Krampus Prime**.

### ⚙️ Settings & Cheat Codes
In the **Settings** tab, players can toggle synthesized audio, export/import backup **Save Codes**, or wipe individual save data by typing `Player1` or `Player2`.

<details>
<summary><strong>🔓 Click to Reveal Cheat Codes</strong></summary>

<br>

| Cheat Code | Password | Effect |
| :--- | :--- | :--- |
| `FREESECRET` | `bread` | Unlocks all Secret skins |
| `ALLSKINS` | `cheese` | Unlocks every skin in the game |
| `NEXTDAY` | *(None)* | Advances the Advent Calendar by 1 day |

</details>

---

## 👽 Skins & Abilities

Alien Duel includes ~**32 skins** across five rarity tiers: **Common**, **Rare**, **Epic**, **Legendary**, and **Secret**. Every skin grants a unique ability—**Rare** abilities are limited to **once per round**, while all other tiers recharge on cooldowns.

### 🛡️ Elemental Immunities

| Skin Element | Passive Immunity |
| :--- | :--- |
| **🧪 Acid Skins** | Completely immune to toxic acid pools. |
| **🔥 Lava Skins** | Immune to lava and **heal** when hit by fireballs. |
| **❄️ Ice Skins** | Zero sliding on slippery ice surfaces. |
| **🌊 Ocean Skins** | Survive indefinitely in water hazards. |

### 🌟 Secret Skins

| Skin | Abilities | Special Mechanics |
| :--- | :--- | :--- |
| **⏳ Chronos** | **Time Stop** | If both players trigger Time Stop at the same time, a fists-only **Domain Clash** begins—the first kill ends it with an instant respawn. |
| **🤖 Doctor Doom** | **Telekinesis** & **Sentinel Summon** | Controls opponent positioning and summons an automated Sentinel ally. |
| **👹 Krampus Prime** | **Naughty List** & **Coal Storm** | Unlocked via Door 24 of the Advent Calendar, crates, or cheat codes. |

---

## 🗺️ Maps & Arenas

Maps rotate in a random shuffle or can be selected directly from the lobby's **Map-Select Menu**.

| Map | Difficulty | Key Hazards & Features |
| :--- | :---: | :--- |
| **🌋 Volcano** | Active | Classic molten arena with rising lava hazards. |
| **🧊 Ice Moon** | Active | Low-friction icy terrain where non-Ice skins slide. |
| **☣️ Toxic Swamp** | Active | Corrosive acid pools that punish mistimed jumps. |
| **🚀 Space Station** *(Redesigned)* | Active | Central void gap, moving elevator, airlock wind gusts, and laser gates. |
| **🌴 Unknown Jungle** | ★★★★★ | Maximum 5-star difficulty; aggressive monkeys rapidly hurl boomerang bananas. |
| **🎅 Santa's Factory** | Active | Elves attack any player who stands still for **5 seconds**. |
| **🏰 Outside the Castle** | Active | Working drawbridge with a guard announcing *"Opening!"* and *"Closing!"* via browser speech. |
| **🦈 Deepsea** | *Planned* | Underwater arena with animated seaweed and a **1–10 shark swarm** attacking from the sides. |

---

## 🛠️ Custom Map Creator

Reached through the **Map-Select Menu**, the built-in Map Creator lets players build, playtest, and store up to **7 custom arenas**.

* **🧱 7 Object Categories:** Build using **Blocks**, **Liquids**, **Danger**, **Templates**, **Enemies**, **Background**, and **Weapons**.
* **📐 Transform Handles:** Drag, resize, and rotate objects freely; minimize the draggable bottom toolbar for a clean canvas view.
* **🎨 Custom Asset Painters:** Draw custom **backgrounds**, **weapons**, and **enemies** with pixel-exact hitboxes.
* **🤖 Custom Enemy AI:** Configure enemies as **Turrets**, **Walkers**, or **Hoppers** with custom projectile bullets.
* **▶️ Live Playtesting:** Use the top-right **Play / Stop** menu to test your map under real match rules at any time.
