# Lost Wraith

<p align="center"><img src="lost_wraith.png" alt="Lost Wraith" height="320"></p>

A sealed warrior found within the Sealed Spire. A Dragon Egg breaks the seal and awakens the Lost Wraith for battle.

## Base Attributes

*Default base values before equipment, named-variant modifiers, and summoning bonuses. Health and damage are measured in points; 2 health points equal one heart.*

| Attribute | Value |
| --- | --- |
| Maximum health | 400 |
| Base attack damage | 10 |
| Base armor | 10 |
| Base armor toughness | 10 |
| Base knockback resistance | 100% |
| Movement speed attribute | 0.3 |
| Follow range | 64 blocks |
| Entity level | 1 |

## Where to Find

Find him on the second floor of the Sealed Spire in the End. Right-click with a Dragon Egg to awaken him; the egg is consumed in Survival mode. Interacting without the egg while he remains sealed advances his dialogue.

## Behavior and Skills

The values below use the default configuration. Damage percentages scale with his current attack damage. Cooldowns describe configured recovery values; animations and skill selection also affect the time between attacks.

### Passive Defences

#### Last End Defence

As a level 1 [Being of The Last End](Beings-of-The-Last-End), he caps ordinary incoming hits at **10 damage**. His configured hurt resistance lasts **0.5 seconds**. [Absolute Destruction damage](Absolute-Destruction-Damage) bypasses the ordinary damage cap.

#### Immunities

He takes no damage while sealed or awakening. Once active, he remains immune to **Dragon Breath** and **fall damage**.

### Active Skills

#### Punch

**Area:** 3 blocks wide × 4 blocks forward × 4 blocks high · **Damage:** 100% attack damage, physical · **Teleport cooldown:** 12 seconds

Punches targets within 4 blocks. When his teleport is ready and the target is farther away, he teleports to a safe position roughly 2 blocks in front of the target before striking. The blow lands 0.75 seconds into the 1.5-second attack animation.

A player facing him with a ready shield can block the damage, though the blow still causes knockback. The 12-second cooldown applies to teleporting; ordinary close-range punches can continue between teleports.

#### Dragon Fireball

**Trigger:** target farther than 4 blocks · **Configured cooldown:** 5 seconds

Fires a Dragon Fireball toward the target 2 seconds into a 3-second animation. It uses the vanilla dragon fireball's lingering breath attack. Move away from the impact area and the resulting cloud.

#### Lightning

**Trigger:** target farther than 4 blocks · **Area:** 6 × 6 × 6 blocks around the marked position · **Damage:** 200% attack damage, lightning · **Configured cooldown:** 4 seconds

Records the target's position 1.25 seconds into the cast and calls down lightning there at 2 seconds. The marked position stays fixed, leaving 0.75 seconds to move before the strike. With his base attack damage of 10, the skill's area hit deals 20 damage before other modifiers.

#### Void Enchanting

**Effect:** [Void Enchanting I](Buff-Void-Enchanting) · **Duration:** 60 seconds

Enchants himself during combat when the effect is absent. At the default effect strength, attacks gain Out of World damage equal to 20% of his attack damage. He can cast again after the effect expires; this skill has no separate configured cooldown.

#### End Strike

**Trigger:** target within 4 blocks · **Capture area:** 5 blocks wide × 4 blocks forward × 4 blocks high · **Damage:** 10% of his missing health, [Absolute Destruction](Absolute-Destruction-Damage) · **Cooldown:** 30 seconds after the animation

A [dangerous skill](Dangerous-Skills) with an audible warning and a red area preview. At 1.5 seconds, he captures enemies in the marked area and pulls them toward him. The strike lands at 3.5 seconds; its damage increases as he loses health.

**Damage = (maximum health − current health) × 10%.**

At 400 maximum health and 100 current health, End Strike deals 30 damage. Leave the marked area before the capture, or face him with a ready shield when the strike lands. A successful block prevents the strike's damage, knocks the player back, and puts the blocking item on a **13-second cooldown**.

### Encounter

After awakening, he can attack players and members of the Dragon Cult faction. Defeating him completes [Liberator](Liberator) and leads you toward the top of the tower.

## Drops

- 1 × [Sword Soul Stone](Item-Sword-Soul-Stone) — guaranteed.
- 16–32 × [Dragon Crystal](Item-Dragon-Crystal) — guaranteed.

## Related Pages

[Heroes of the Past](Heroes-of-the-Past) · [Liberator](Liberator) · [The-Last-End Sword Wraith](Entity-The-Last-End-Sword-Wraith)

---

[Home](Home) · [Entities](Entities)
