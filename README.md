# Alien Stranding 🚀🪐

Alien Stranding is a single-file, isometric survival RPG built entirely in HTML5, CSS, and Vanilla JavaScript. You play as a stranded astronaut fighting for survival on a hostile, procedurally generated alien planet — with one goal: **rebuild your rocket and escape!**

## 📜 Backstory

Mission Log: Day 1
Status: CRITICAL

The Icarus-VII research vessel has suffered a catastrophic engine failure while orbiting Sector Xeno-427. I barely made it to the escape pod. The ship is gone, scattered across the atmosphere.

I have crash-landed on an uncharted planet. The terrain is rugged—jagged mountains, twisting rivers, frozen tundras, and strange, glowing flora. My scanner detects life, but none of it is intelligent. It is purely instinctive... and aggressive.

The atmosphere is breathable, but the planet's rotation creates a deadly freeze cycle. When the sun sets, the temperature drops to lethal levels. Darkness is death.

I have my multi-tool and my suit. Debris from my ship is scattered across the landscape. If I can gather enough parts, I might be able to build a new rocket and escape this nightmare. I must gather resources, build defenses, and endure the long nights.

I am the only one left.

## 🎮 Key Features

### Core Gameplay
- **Win Condition:** Build a base, collect ship debris, deposit resources, craft rocket parts, and **ESCAPE!**
- **Procedural World:** Explore a 200x200 tile world with terrain generated using layered Perlin noise
- **Multiple Biomes:** Grasslands, Forests, Mountain Ranges, Beaches, Swamps, Snow/Tundra, Rivers, and Lakes
- **Day/Night Survival Cycle:** The world darkens at night. Without a campfire, you will freeze to death.
- **Dynamic Combat:** Fight off waves of alien creatures using melee attacks or craft high-tech weaponry

### Advanced Features
- **Realistic Character Animation:** Human-like walking gait with proper leg articulation, arm swing, and head bob
- **Boss Battles:** Every 5 days, a devastating Titan boss spawns. Defeat it for massive loot!
- **Base Building:** Build a spaceship base, then construct bridges, plasma barriers, automated turrets, and land mines
- **Inventory System:** Carry up to 30 items at a time. Deposit resources at your base for storage
- **Horde Attacks:** When aliens discover your base, they launch waves of attacks. Defend your base!
- **Save/Load System:** Progress auto-saves on level up. Manual save/load with F5/F9
- **Resource Respawn:** Resources regenerate every 3 days for sustainable gameplay
- **Minimap:** Real-time minimap shows position, structures, debris, and threats
- **Screen Shake:** Visceral feedback on damage and explosions
- **Mobile Friendly:** Fully responsive with touch controls

## 🕹️ Controls

### Desktop

| Key | Action |
| --- | --- |
| W/A/S/D or Arrows | Movement (screen-relative: up=up, right=right, etc.) |
| Shift + Arrows | Single-tile movement (for precise positioning) |
| Space / Left Click | Interact / Attack / Shoot |
| 1-9 | Craft items |
| B | Build Spaceship Base |
| T | Deposit resources at base |
| Y | Withdraw resources from base |
| R | Repair base (costs 5W 5S per 100HP) |
| E | Craft Rocket Engine |
| F | Craft Fuel Cell |
| C | Craft Nav Computer |
| L | Build Launchpad |
| F5 | Save Game |
| F9 | Load Game |

### Mobile

- **Movement:** On-screen virtual D-Pad (Bottom Left)
- **Action:** On-screen Action Button (Bottom Right)
- **Crafting:** Tap the inventory icons to craft/equip items

## 🛠️ Crafting & Equipment

Manage your resources (Wood, Stone, Iron, Crystal, Debris) to craft essential gear.

### Survival Gear

| Slot | Item | Cost | Description |
| --- | --- | --- | --- |
| 1 | Medkit | 10 Wood | Instantly restores 50 HP |
| 2 | Campfire | 10 Wood, 5 Stone | Provides light and warmth at night. Heals over time |
| 3 | Bridge | 5 Wood | Walk over water tiles |
| 4 | Plasma Wall | 5 Iron | High-tech barrier dealing shock damage to enemies |
| 5 | Sentry Turret | 20 Iron, 10 Crystal | Auto-shoots at nearby enemies |
| 6 | Mining Drill | 30 Iron, 10 Crystal | Permanently doubles resource yield |
| 7 | Pulse Rifle | 30 Iron, 15 Crystal | Ranged weapon with energy bolts |
| 8 | Speed Boots | 15 Iron, 5 Crystal | +50% movement speed |
| 9 | Land Mine | 10 Iron, 5 Stone | Trap that explodes on enemy contact |

### Base & Rocket Parts (Win Condition)

| Key | Part | Cost | Requirement |
| --- | --- | --- | --- |
| B | Spaceship Base | 10 Wood, 10 Stone, 5 Iron | Required for rocket parts |
| - | Hull Schematic | - | Collect 10 Ship Debris |
| E | Rocket Engine | 50 Iron, 20 Crystal | Base + Hull required |
| F | Fuel Cell | 30 Iron, 30 Crystal | Base + Hull required |
| C | Nav Computer | 20 Iron, 40 Crystal | Base + Hull required |
| L | Launchpad | Free | All parts required |

**Note:** Rocket parts are crafted using resources stored in your base, not your inventory!

## 👾 Alien Fauna (Enemies)

The local wildlife is hostile. Tread carefully.

| Enemy | Appearance | Behavior |
| --- | --- | --- |
| **Slime** | Purple Blob | Common, slow-moving. Low threat |
| **Swarmer** | Yellow, Tiny | Very fast. Low health but hard to hit |
| **Spitter** | Orange/Green | Ranged attacker. Spits acid from distance |
| **Stalker** | Cyan, Spiky | Fast hunter. High damage |
| **Exploder** | Orange Glow | Explodes on death! Area damage. Use ranged attacks! |
| **Goliath** | Dark Purple | Massive armored brute. Very high HP. Avoid melee |
| **TITAN** | Boss | Spawns every 5 days. 500 HP. Drops 10 Crystal, 20 Iron, 200 XP |

## 🌍 Biomes & Resources

### Biomes

| Biome | Description | Special |
| --- | --- | --- |
| **Grassland** | Temperate plains | Trees, Rocks, Iron, Crystals |
| **Forest** | Dense vegetation clusters | Abundant Wood |
| **Mountain** | High elevation, impassable | Rich in Iron and Stone |
| **Beach/Sand** | Coastal transition zones | Near water |
| **Swamp** | Wet lowlands | Trees and rare Crystals |
| **Snow/Tundra** | Cold regions at map edges | Rocks and rare Crystals |
| **Water** | Oceans, rivers, lakes | Build bridges to cross |

### Resources

| Resource | Icon | Found In | Used For |
| --- | --- | --- | --- |
| Wood | 🪵 | Trees (all biomes) | Basic crafting, bridges |
| Stone | 🪨 | Rocks, Mountains | Campfires, mines |
| Iron | 🔩 | Mountains, grasslands | Advanced structures, rocket |
| Crystal | 💎 | Rare, all biomes | High-tech items, rocket |
| Ship Debris | 🛸 | Crash site area | Rocket hull schematic |

## 🎯 How to Win

1. **Survive the first night** - Build a campfire immediately!
2. **Gather initial resources** - Collect wood, stone, and iron (max 30 items at a time)
3. **Build your base** - Press B to construct a spaceship base (10 Wood, 10 Stone, 5 Iron)
4. **Deposit resources** - Stand near base and press T to transfer items to base storage
5. **Explore and gather debris** - Find the crash site and collect 10 debris pieces
6. **Defend against hordes** - When aliens spot your base, waves of enemies attack!
7. **Build defenses** - Turrets and plasma walls protect your base
8. **Craft rocket parts** - Engine (50I, 20C), Fuel (30I, 30C), Computer (20I, 40C) - uses base storage
9. **Build the launchpad** - Place it anywhere safe
10. **ESCAPE!** - Walk onto the launchpad to trigger launch sequence

## 🚀 How to Run

1. Download the `index.html` file
2. Open it in any modern web browser (Chrome, Firefox, Safari, Edge)
3. No installation or internet connection required
4. Works offline!

## 📊 Tips & Strategies

- **Build your base early** - You need it to craft rocket parts!
- **Watch your inventory** - You can only carry 30 items. Deposit often at your base
- **Base shows on minimap** - Look for the pulsing orange marker
- **Defend your base** - Hordes attack when aliens discover it. Build turrets!
- **Debris glows blue** on the minimap - use it to find crash sites
- **Titans drop massive loot** - worth the risk to fight them
- **Exploders can chain-react** - use this against enemy groups!
- **Mountains block movement** but are rich in iron
- **Swamps slow you down slightly** but have rare crystals
- **Speed boots are essential** for late-game exploration

---

Created by Chaitanya with assistance from AI
