# Present World Anchor and World Severance

[Home](Home) / [Other](Other)

Present World Anchor measures a living entity's connection to the present world. It starts at the entity's maximum health and is tracked separately from its current health.

## Losing Anchor

[Absolute Destruction](Absolute-Destruction-Damage) reduces Anchor in addition to dealing health damage. With the default multiplier, every 10 points of Absolute Destruction remove 1 point of Anchor.

When Anchor reaches zero, the target is executed. Having health left does not prevent this outcome.

## World Severance

A survivor of Absolute Destruction enters **World Severance**. During this effect, health cannot rise above the remaining Anchor. Its default duration is 30 seconds, refreshed by another qualifying hit.

For example, a creature with 100 maximum health and 100 Anchor that survives a 40-damage Absolute Destruction hit has 60 health and 96 Anchor. During World Severance, its health ceiling is 96.

The player's health HUD can show lost Anchor as purple hearts. The display can be toggled with `Display World Anchor Damage` in the common configuration.

## Recovery

When World Severance ends, the temporary health ceiling is lifted. Lost Anchor remains until healing restores it. Subsequent healing can restore Anchor by the healing amount, up to maximum health, while the health ceiling is inactive.

[Justified Defence](Justified-Defence) can intercept incoming Absolute Destruction before it damages health and Anchor.

---

[Home](Home) · [Other](Other)
