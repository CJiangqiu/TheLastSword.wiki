# Mod Compatibility

[Home](Home) · [Other](Other)

This page describes the optional content available in the 1.20.1 Forge version of The Last Sword 1.1.2. Its default numbers can be changed in the mod configuration.

## ProjectE

With ProjectE installed, the [Dragon Crystal Smithing Table](Block-Dragon-Crystal-Smithing-Table) offers five additional recipes: the [Staff of Universal Transmutation](Item-Staff-of-Universal-Transmutation) and four pieces of [Primal Source Armor](Item-Crown-of-Countless-Stars). The staff combines the Priest Staff and Red Matter Katar; each armor piece combines the corresponding Dragon Cult Priest armor and ProjectE Gem Armor, using a level 0 Dragon Crystal Upgrade Template.

The staff has Staff, Transmutation, and End of All Magic modes. Its charge ranges from 0 to 4. Without Iron's Spells, Staff mode fires a projectile: damage is 200 × (charge + 1) per area-damage tick, and the EMC cost per shot is 128 × 2^charge by default. With Iron's Spells, Staff mode casts the selected spell instead. Transmutation mode can transmute blocks, transmute entities for 384 EMC, or open a portable transmutation table by sneaking and right-clicking. End of All Magic requires a 3-second charge, affects a sphere of radius 16 blocks, consumes 50% of the transmutation table's EMC balance, and deals Absolute Destruction damage equal to 10% of EMC actually spent to each target. It also applies a 30-second item cooldown to targets, removes projectiles in range, and has a 13-second cooldown. With Iron's Spells installed, it also consumes current mana and adds damage equal to mana actually consumed.

ProjectE receives default EMC values for several existing items, including the battery (102,400), Ancient Energy Core (4,194,304), and Zero-Point Engine (16,777,216). An EMC mapper covers active Dragon Crystal Smithing recipes and accounts for item levels, including configuration overrides. These EMC values are separate from FE stored in an item.

## Iron's Spells 'n Spellbooks

With Iron's Spells installed, The Last End becomes a spell school with Dragon Crystal as a focus. Eight spells are registered; scrolls for their enabled levels appear in the creative tab.

| Spell | Effect |
| --- | --- |
| Void Enchanting | Applies Void Enchanting for 30 seconds; effect level matches spell level. |
| Phasing | Applies Phasing for 5 seconds at level 1, plus 1 second per level. |
| Double Strike | Two sweeping hits half a second apart: physical, then magic. Each gains 10 base damage per level. |
| Blink | Teleports to a safe spot on the targeted block; maximum distance is 12 blocks plus 2 per level. |
| Group Protection | Grants nearby allies Justified Defence, removes harmful effects, and clears item cooldowns. |
| Judgment Thunder | Strikes the target's position recorded at cast start; dragon breath damage in a 6×6×6 area. Base damage 20, plus 20 per level. |
| Triple Slash | After a 3-second charge, sends three blades over 32 blocks; contact deals repeated Absolute Destruction damage. |
| End Crystal | Opens a stationary rift that fires crystals at targets within 32 blocks; crystal count rises with spell level, up to 10. |

Existing equipment also grants spell attributes while equipped. Each Dragon Crystal armor piece adds +25% base maximum mana and spell power; each Dragon War Armor piece adds +50% to both. Each Dragon Cult Priest armor piece adds +25% base maximum mana. Priest Staff adds 100 maximum mana and +25% base spell power. Dragon Crystal Sword, Dragon Sword, and The Last Sword give +25%, +50%, and +100% base maximum mana and spell power respectively. Each Primal Source Armor piece adds 1,000 maximum mana and +100% base mana regeneration. Staff of Universal Transmutation adds +100% base spell power, cast-time reduction, and cooldown reduction in the main hand, and can cast spells in its staff mode.

## Other optional integrations

The mod also integrates with JEI, Jade, L_Ender's Cataclysm, and Lucky Block. See the relevant item, block, and structure pages for their specific content.
