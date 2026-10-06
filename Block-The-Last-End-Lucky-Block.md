# Last End Lucky Block

## Use

Available when Lucky Block is installed. Break the block to trigger a random event. A redstone signal also activates it, including when it is placed beside an active signal.

Mining it with Silk Touch drops the block and preserves its Luck value. Without Silk Touch, its Luck value influences the event selection.

## Lucky Events

The block draws from **13 events**. Its Luck value ranges from −100 to +100 and defaults to 0. An event enters the draw when Luck falls inside its allowed range and its configured weight is positive.

**Event chance = event weight ÷ total weight of eligible events.** All 13 events have a default weight of 100:

- **Luck −100 to −1:** 9 eligible events, each with a **1/9 chance (about 11.11%)**.
- **Luck 0:** all 13 events, each with a **1/13 chance (about 7.69%)**.
- **Luck +1 to +100:** 7 eligible events, each with a **1/7 chance (about 14.29%)**.

Within each of these ranges, changing the Luck value leaves the default pool and weights unchanged. Event weights can be changed under `Compat Mods` → `Lucky Block` in `config/TheLastSword-common.toml`; setting an event's weight to 0 disables it. These chances describe which event is selected. Player-dependent events need a triggering player to perform all of their actions.

| Event | Eligible block Luck | Default weight |
| --- | --- | --- |
| [Explosion](#explosion) | -100 to 0 | 100 |
| [Trap](#trap) | -100 to 0 | 100 |
| [End Resting Place](#end-resting-place) | 0 to 100 | 100 |
| [The Last Sword](#the-last-sword) | 0 to 100 | 100 |
| [Gem Rain](#gem-rain) | 0 to 100 | 100 |
| [Anvil Apocalypse](#anvil-apocalypse) | -100 to 0 | 100 |
| [Wound of Time](#wound-of-time) | 0 to 100 | 100 |
| [Dragon Crystal Set Bob](#dragon-crystal-set-bob) | -100 to 0 | 100 |
| [Dragon Set Bob](#dragon-set-bob) | -100 to 0 | 100 |
| [Bounty](#bounty) | -100 to 0 | 100 |
| [Random Drop](#random-drop) | -100 to 100 | 100 |
| [Lucky Well](#lucky-well) | -100 to 100 | 100 |
| [Arena](#arena) | -100 to 100 | 100 |

### Explosion

Creates a **strength-6 explosion** at the block. It destroys blocks without starting fires.

### Trap

Replaces the block below the player with lava, surrounds the player with eight Obsidian blocks, and places an End Crystal on each. Requires a triggering player.

### End Resting Place

Places an [End Resting Place](Structure-End-Resting-Place) **16 blocks above** the block, with a random rotation and its normal loot containers.

### The Last Sword

Begins a **10-second ritual** three blocks in front of the player. Crying Obsidian, Obsidian, and four Netherite Blocks form a platform; lightning strikes and a floating [The Last Sword](Item-The-Last-Sword) appears. Requires a triggering player.

### Gem Rain

Drops items across an **8 × 8 area**, 16 blocks overhead, once per second for **12 seconds**. Each wave contains 64 items, for 768 total. Each item has an equal 20% chance to be Redstone Dust, Lapis Lazuli, Emerald, Diamond, or [Dragon Crystal](Item-Dragon-Crystal).

### Anvil Apocalypse

Drops **1–6 falling anvils per second for 13 seconds** from 32 blocks overhead across a 16 × 16 area. Each anvil is randomly intact, chipped, or damaged and can hurt entities below.

### Wound of Time

Places the [Wound of Time](Structure-Wound-of-Time), including the Queen, **64 blocks above** the block. A player receives a five-count countdown, then **Levitation V for 25 seconds** and **Slow Falling for 30 seconds**. Without a triggering player, only the structure is placed.

### Dragon Crystal Set Bob

Spawns a zombie named **Dragon Crystal Bob!** wearing a full set of heavily enchanted **level-5 Dragon Crystal armor** and carrying a **level-5 Dragon Crystal Sword**. His equipped items have their drop chances set to zero.

### Dragon Set Bob

Spawns a zombie named **Dragon Bob!!!** wearing a full set of heavily enchanted **level-12 Dragon War armor** and carrying a **level-12 Dragon Sword**. His equipped items have their drop chances set to zero.

### Bounty

Builds an **11 × 11 iron-bar enclosure with 5-block-high walls** and spawns Saber, Berserker, and Archer guardians inside. The triggering player receives **Weakness V, Slowness V, and Blindness V for 60 seconds**.

### Random Drop

Drops one randomly selected displayed item stack from the mod's main creative tab. The available pool follows the current creative-tab contents. If the pool is empty, drops a [Dragon Crystal](Item-Dragon-Crystal).

### Lucky Well

Places a [Lucky Well](Structure-Lucky-Well) and gives the triggering player one Dragon Crystal renamed **coin**. Activate the special block inside the well to draw another event and leave a Beacon behind.

### Arena

Places the [Last End Arena](Structure-Last-End-Arena), teleports the player onto its starting point, and summons a random eligible mob after 4 seconds. The opponent glows and targets the player. Its death awards the paired player **64 Enchanted Golden Apples** while the match remains active. Installed mods can contribute opponents. Without a triggering player, only the arena is placed.

### Lucky Well Follow-up

Throw the coin onto the wooden pressure plate inside the well to activate its special block. It draws again using its own Luck value, with **Lucky Well excluded**, then replaces itself with a Beacon. A newly generated well contains a **Luck-0 block**, giving each of the 12 remaining events a **1/12 chance (about 8.33%)** at default weights. If that block's Luck is changed, the remaining pools contain 8 events at negative Luck and 6 at positive Luck, with equal weights by default.

When redstone activates the well block, it looks for the nearest living, non-spectator player in a **5 × 5 × 5 area** to supply the event's player. The follow-up is exclusive to the well variant and has no separate weight in the normal event pool.

## Obtaining

<p><img src="recipes/the_last_end_lucky_block_recipe.png" alt="4 × Obsidian, 4 × Dragon Egg, 1 × Lucky Block → 1 × Last End Lucky Block" width="720"></p>

4 × Obsidian, 4 × Dragon Egg, 1 × Lucky Block → 1 × [Last End Lucky Block](Block-The-Last-End-Lucky-Block)

---

[Home](Home) · [Blocks](Blocks)
