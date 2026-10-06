# The Past Shadow of the Queen

<p align="center"><img src="the_past_shadow_of_the_queen.png" alt="The Past Shadow of the Queen" height="320"></p>

The Empress's lingering presence awaits in the Wound of Time. Her trial concludes the main adventure and rewards the victorious player with The Giver's Pain.

## Base Attributes

*Default base values before equipment, named-variant modifiers, and summoning bonuses. Health and damage are measured in points; 2 health points equal one heart.*

| Attribute | Value |
| --- | --- |
| Maximum health | 20000 |
| Base attack damage | 200 |
| Base armor | 0 |
| Base armor toughness | 0 |
| Base knockback resistance | 100% |
| Movement speed attribute | 0.2 |
| Follow range | 64 blocks |
| Entity level | 6 |

## Where to Find

Find her in the Wound of Time in the End. Follow the magenta beacon beam described in [The Empress's Whereabouts](The-Empresss-Whereabouts), then approach her to begin the encounter.

## Behavior and Skills

The values below use the default configuration. She selects skills automatically during combat. Cooldowns and attack animations determine when each skill becomes available again.

### Passive Defences

#### Last End Defence

Her entity level is fixed at **6**. Ordinary incoming hits above her damage limit are rejected. The limit is the lower of **5% of her maximum health** and **2,048 damage**, giving a default limit of **1,000 damage per hit** at 20,000 maximum health.

[Absolute Destruction damage](Absolute-Destruction-Damage) bypasses this ordinary damage limit. See [Beings of The Last End](Beings-of-The-Last-End) for the shared level-based defences.

### Active Skills

#### Triple Slash

**Blade travel:** 32 blocks · **Damage:** 5 per contact tick, [Absolute Destruction](Absolute-Destruction-Damage) · **Cooldown:** 24 seconds

Holds her position and facing, then releases three large travelling blades: two diagonal cuts followed by a vertical cut. They launch at 2.25, 3.25, and 4 seconds into the attack.

Each blade can damage a target again on successive ticks while they overlap. The listed damage applies to each contact tick. Solid blocks stop the blades; move out of their paths before the sequence reaches you.

#### Blink

**Blade travel:** 16 blocks · **Damage:** 5 per contact tick, Dragon Breath · **Cooldown:** 12 seconds

Records a destination roughly 1 block in front of her target at 1 second, then teleports to a safe position near that point at 2.25 seconds. At 3.25 seconds, she turns toward the target and releases a vertical blade.

The default blade is 1 block wide, 8 blocks high, and 3 blocks deep. It can hit on successive contact ticks and stops at solid blocks. Moving after the destination is recorded helps create distance before the slash.

#### Summoned Projectiles

**Volley:** 6 projectiles, one per second · **Damage area:** 5 × 5 × 5 blocks around each projectile · **Damage per hit:** 5% attack damage, [Absolute Destruction](Absolute-Destruction-Damage) · **Cooldown:** 30 seconds

Opens a rift and fires from it between 2 and 7 seconds into the cast. Each shot aims at the target's position when released and damages nearby enemies as it travels. At her base attack damage of 200, each successful hit deals 10 Absolute Destruction damage before other modifiers. Keep moving throughout the volley and stay clear of the projectiles' surrounding damage areas.

#### Lightning Spear

**Travel range:** 32 blocks · **Burst area:** 3 × 3 × 3 blocks · **Damage:** 100, lightning · **Cooldown:** 12 seconds

Rises 3 blocks into the air, hovers, and throws a lightning spear toward her target 1.5 seconds into the skill. The spear bursts on impact and applies **Slowness III for 3 seconds** to enemies in its area.

The burst uses the same damage, range, and slowing settings as the [Lightning Spear](Item-Lightning-Spear) item. Her skill has its own cooldown.

#### Void Enchanting

**Effect:** [Void Enchanting VI](Buff-Void-Enchanting) · **Duration:** 30 seconds · **Cooldown:** 30 seconds

Casts while she has a target and the enchantment is absent. At 1.85 seconds, she gains **2 temporary points of [Justified Defence](Justified-Defence)**. At 5.25 seconds, she receives Void Enchanting VI, adding Out of World damage equal to **120% of attack damage** under the default effect settings.

#### Execution

**Capture area:** 1 block wide × 3 blocks forward × 4 blocks high · **Windup:** 1.5 seconds · **Cooldown:** 30 seconds after the sequence

Teleports near her target and begins a [dangerous skill](Dangerous-Skills), marking a narrow area in front of her. At the end of the windup, she seizes one enemy inside it. Leaving the marked area before the capture causes the skill to fail if no other target remains.

The successful sequence locks the victim in place and deals two [Absolute Destruction](Absolute-Destruction-Damage) hits:

- **First hit:** 50% of the victim's maximum health, 1.15 seconds after capture. It also clears the victim's Justified Defence shield.
- **Second hit:** 30% of the victim's maximum health, 4.6 seconds after capture.

Against players, each hit is capped at their current health minus 1, so the execution's own damage leaves at least **1 health point**. Non-player targets do not receive this damage cap. The victim is released about 6.5 seconds after capture.

### After the Trial

Let the concluding sequence finish. The credited player receives [The Giver's Pain](Item-The-Givers-Pain) and completes [Proof of Sovereignty](Proof-of-Sovereignty). She then remains as a non-hostile character who can be spoken to. Ask about The Giver's Pain to receive [The Blacksmith's Pain](Item-Blacksmiths-Pain-Note).

## Drops

The credited player's concluding sequence grants **[The Giver's Pain](Item-The-Givers-Pain)** directly. With mob loot enabled, her loot also includes:

- 1 × [Lightning Spear](Item-Lightning-Spear).
- 32–64 × [Dragon Crystal](Item-Dragon-Crystal).
- A random selection of Enchanted Golden Apples, Dragon Eggs, Nether Stars, [Dragon Crystal Upgrade Templates](Item-Dragon-Crystal-Upgrade-Template), Netherite Blocks, and Emerald Blocks.

The random vanilla-material pool makes two to three base selections, with additional rolls affected by Luck. A selection awards 8–16 Enchanted Golden Apples, 1–2 Dragon Eggs, 1–2 Nether Stars, 4–25 upgrade templates, 1–2 Netherite Blocks, or 1–2 Emerald Blocks. The same entry can be selected more than once.

Additional loot pools support Cataclysm materials, [Last End Lucky Blocks](Block-The-Last-End-Lucky-Block), and Iron's Spells 'n Spellbooks materials when their item tags contain the corresponding items. These compatibility rewards depend on the installed mods and data packs.

## Related Pages

[Beyond Time](Beyond-Time) · [Proof of Sovereignty](Proof-of-Sovereignty)

---

[Home](Home) · [Entities](Entities)
