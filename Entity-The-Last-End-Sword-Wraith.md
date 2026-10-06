# The-Last-End Sword Wraith

<p align="center"><img src="the_last_end_sword_wraith.png" alt="The-Last-End Sword Wraith" height="320"></p>

A summoned swordsman bound to the Sword Soul Stone. He follows his owner, fights hostile creatures, and builds End of All Things marks through his skills.

## Base Attributes

*Default base values before equipment, named-variant modifiers, and summoning bonuses. Health and damage are measured in points; 2 health points equal one heart.*

| Attribute | Value |
| --- | --- |
| Maximum health | 200 |
| Base attack damage | 20 |
| Base armor | 20 |
| Base knockback resistance | 100% |
| Movement speed attribute | 0.3 |
| Follow range | 64 blocks |

The summoning item's level adds health and attack damage. With default settings, levels 0–5 add **100 health and 5 attack damage per level**; level 6 and above adds **200 health and 10 attack damage per level**. These are bonuses on top of the stored entity's attributes. His own entity level can also affect his attributes and unlocked abilities.

## Summoning

1. Defeat the [Lost Wraith](Entity-Lost-Wraith) to obtain a [Sword Soul Stone](Item-Sword-Soul-Stone).
2. Press **Z** to open the Sword Wraith Summoning screen and place the stone inside.
3. Right-click with a [Dragon Soul Lantern](Item-Dragon-Soul-Lantern), or a [Dragon Sword](Item-Dragon-Sword) / [The Last Sword](Item-The-Last-Sword) in Sword Wraith Summoning Mode.
4. Use the same summoning item again to recall him.

Right-click the Sword Soul Stone itself to choose his appearance.

## Behavior and Skills

He chooses his skills automatically in combat. The values below use the default configuration. Damage percentages scale with his current attack damage, including summoning bonuses.

### Passive Skills

#### Path to Ruin

He accepts only [Void Enchanting](Buff-Void-Enchanting) as a status effect and cannot be healed through normal healing. Other beneficial and harmful status effects cannot be applied to him.

#### Sever All Things

Each successful damaging skill hit grants **one End of All Things mark**. End of All Things itself consumes marks instead. Marks belong to the sword wraith and contribute bonus damage against any target he strikes with these skills.

**Damage = skill base damage + target maximum health × current marks ÷ 100.**

For example, five marks add 50 damage against a target with 1,000 maximum health. Each successful hit of a multi-hit skill can build another mark, increasing the bonus on later hits.

At **entity level 13 or higher**, accumulating **at least 13 marks** unlocks End of All Things.

### Active Skills

#### Swift Thrust

**Range:** 4 blocks ahead · **Damage:** 50% attack damage, physical · **Cooldown:** 10 seconds

Dashes toward a distant target and finishes with a strike against enemies in front of him. If the target remains distant after the dash, he can follow with Cross Slash.

#### Double Slash

**Range:** 4 blocks ahead · **Damage:** 100% attack damage per hit · **Cooldown:** 5 seconds

Delivers two slashes. The first deals physical damage; the second deals magic damage. Each successful hit gains a mark and receives the current Sever All Things damage bonus.

#### Cross Slash

**Range:** 6 blocks ahead · **Damage:** 150% attack damage per slash, [Absolute Destruction](Absolute-Destruction-Damage) · **Cooldown:** 10 seconds for normal activation

Charges, teleports close to his target, and slashes twice. Each slash hits the main target and other enemies in front of him. Both slashes benefit from Sever All Things and gain marks on successful hits.

#### Block

**Range:** 5 blocks · **Damage:** 50% attack damage, physical · **Cooldown:** 10 seconds

Becomes immune to damage while blocking, deflects projectiles arriving from the front, and delivers a counterattack that damages and knocks back nearby enemies.

#### Moonlit Strike

**Radius:** 6 blocks · **Damage:** 300% attack damage, physical · **Cooldown:** 10 seconds

Leaps and lands with an area attack, damaging nearby enemies and launching them upward. Successful hits receive the Sever All Things bonus and build marks.

#### Void Enchanting

**Duration:** 30 seconds · **Cooldown:** 30 seconds

Applies [Void Enchanting](Buff-Void-Enchanting) to himself during combat when the effect is absent. The effect level equals his entity level, with a minimum of level I. An entity-level-6 sword wraith therefore receives Void Enchanting VI.

By default, each effect level adds Out of World damage equal to 20% of attack damage. Void Enchanting VI adds 120%.

#### End of All Things

**Requirement:** entity level 13 or higher and at least 13 marks · **Radius:** 32 blocks · **Active duration:** 13 seconds

After the casting sequence, creates an area centered on the activation point. Once per second, enemies within it take [Absolute Destruction damage](Absolute-Destruction-Damage):

**Damage per hit = 100% attack damage + target maximum health × current marks ÷ 100.**

Each successful hit removes the target's positive status effects and consumes one mark. Marks are spent separately for each enemy hit, so striking several enemies drains them faster. The area continues dealing its base damage after the marks run out.

At the end of the effect, enemies in the area whose remaining health is **above 50% of their maximum health** receive an execution strike. All remaining marks are then cleared. Another cast requires rebuilding at least 13 marks.

### Following and Commands

He responds to threats against his owner and attacks hostile monsters. Outside combat, he follows his owner and teleports back when more than 16 blocks away. Use the summoning item again to recall him.

Hold **Shift** over the [Sword Soul Stone](Item-Sword-Soul-Stone) to read active skills, or **Ctrl** for passives. Skill damage, ranges, cooldowns, the enchantment duration, and the execution threshold can be adjusted in `config/TheLastSword-common.toml`.

## Drops

This companion has no dedicated item loot table.

## Related Pages

[Sword Soul Stone](Item-Sword-Soul-Stone) · [Dragon Soul Lantern](Item-Dragon-Soul-Lantern)

---

[Home](Home) · [Entities](Entities)
