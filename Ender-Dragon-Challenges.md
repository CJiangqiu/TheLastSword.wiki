# Ender Dragon Challenges

[Home](Home) / [Other](Other)

Defeating the Ender Dragon in the End advances the world's challenge count. Returning dragons become stronger and can receive names with special abilities.

## Challenge Levels

The next dragon's level follows the completed challenge count, up to **13** by default. Its level adds these attributes before named-variant modifiers:

| Challenge level L | Additional health | Additional armor | Additional attack damage |
| --- | --- | --- | --- |
| 1–5 | 200 × L | 2 × L | 6 × L |
| 6–13 | 1,024 × L | 4 × L | 12 × L |

These settings appear under `Stronger Ender Dragon` in `config/TheLastSword-common.toml`. Challenge level belongs to this dragon progression system; see [Beings of The Last End](Beings-of-The-Last-End) for that separate entity category.

## Dragon Egg Rewards

Players credited with damaging the dragon can receive an extra Dragon Egg on its defeat. Defaults allow one egg per participating player, including repeat kills. Players within 64 blocks are checked first; the default multiplayer settings also allow participating players who are elsewhere but still online to receive their egg.

Reward amount, range, multiplayer distribution, and absent-player eligibility can be configured under `Ender Dragon Egg`.

## Named Dragons

- **Akatosh, the Dragon God of Time:** doubles maximum health, attack damage, armor, and armor toughness. Starts with two temporary Justified Defence points and has a 10% chance to cancel an incoming attack. Every 30 seconds, a recovery check has a 1% chance to restore full health. Successful recovery starts a 60-second cooldown.
- **Dragonlord Placidusax:** doubles those four attributes and has a 1% chance to cancel incoming attacks. Crossing 50%, 25%, or 5% health triggers six seconds of Phasing and a thunderstorm. Each threshold triggers once. During the storm, lightning targets an eligible creature within 64 blocks every second.
- **Alduin, the World-Eater:** doubles those four attributes and starts with two temporary Justified Defence points. Calls down 16 fireballs every 30 seconds. Each kill adds another 100% attack-damage stack, up to 1,000 stacks; the stacks add together.
- **Paarthurnax:** gains 50% maximum health, attack damage, armor, armor toughness, and flying speed.
- **Odahviing:** calls down 16 fireballs every 60 seconds.
- **Durnehviir:** applies Weakness V and Poison V to other living entities within 16 blocks every second. Each application lasts three seconds.
- **Bayle the Dread:** has half maximum health and gains 300% attack damage. Contact attacks ignite targets for 60 seconds.
- **Elder Dragon Greyoll:** gains 300% maximum health; attack damage, armor, armor toughness, and flying speed are reduced by 50%.

Fireball volleys favor occupied areas within 64 blocks. Placidusax's health-threshold triggers do not stack their duration when several thresholds are crossed at once.

The temporary [Justified Defence](Justified-Defence) points granted to Akatosh and Alduin do not add capacity or recover automatically. If base armor toughness is zero, a +100% name bonus grants 4 toughness, +50% grants 2, and −50% leaves it at zero.

The [Dragon Cult Priest](Entity-Dragon-Cult-Priest#named-priests) page covers the cult's named variants.

---

[Home](Home) · [Other](Other)
