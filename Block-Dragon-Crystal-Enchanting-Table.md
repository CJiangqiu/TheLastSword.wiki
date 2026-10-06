# Dragon Crystal Enchanting Table

<p align="center"><img src="the_last_sword__dragon_crystal_enchanting_table.png" alt="Dragon Crystal Enchanting Table" width="96" height="96"></p>

## Use

Right-click to open the table. Place fuel in the red slot on the left and the item to enchant or charge in the green slot on the right.

### Enchanting

Search the enchantment list, adjust levels with the sliders or number fields, and apply your changes. The list includes enchantments applicable to the item and enchantments already on it. Levels range from 0 to 255; setting a level to 0 removes that enchantment.

Each added enchantment level costs **10,240 FE** by default. Each removed level returns **10 experience points**. Increasing an enchantment from level 2 to level 5 costs 30,720 FE. The table must have enough stored energy to apply the selected increases.

### Power Generation and Charging

[Dragon Crystal](Item-Dragon-Crystal) is a default fuel. When Cataclysm is installed, `cataclysm:lava_power_cell` is also accepted. The green slot charges items that support Forge Energy (FE), and the table can exchange energy with adjacent FE blocks.

While storage has room, the table consumes one fuel item per tick and adds its generation time to a stored total. A stack can therefore be consumed quickly while its accumulated time continues powering the table. Fuel consumption and the generation timer pause when storage is full.

| Setting | Default |
| --- | --- |
| Energy Capacity | 1,073,741,824 FE |
| Crystal Power Time | 1,800 ticks per fuel item, or 90 seconds at 20 ticks per second |
| Energy Per Tick | 10,240 FE requested per generation tick |
| Energy Receive Rate | 9,126 FE per receive operation; also limits internal generation |
| Effective generation rate | Up to 9,126 FE per tick with the default receive limit and room in storage |
| Energy Extract Rate | 4,096 FE per extraction operation |
| Item Charge Rate | Up to 5,120 FE per tick offered to the charging item, subject to available energy and the item's capacity |
| Enchant Energy Cost | 10,240 FE per added enchantment level |
| Remove XP Return | 10 experience points per removed enchantment level |

These settings appear under `Block` → `Dragon Crystal Enchanting Table` in `config/TheLastSword-common.toml`. All accepted fuels share the same generation duration and rate settings.

## Lore

> The Perfect Fusion of Magic and Technology

## Obtaining

<p><img src="recipes/dragon_crystal_enchanting_table.png" alt="Dragon Crystal Upgrade Template (level 0) + Enchanting Table (level 0) + Ancient Energy Core → Dragon Crystal Enchanting Table (level 0)" width="720"></p>

[Dragon Crystal Upgrade Template](Item-Dragon-Crystal-Upgrade-Template) (level 0) + Enchanting Table (level 0) + [Ancient Energy Core](Item-Ancient-Energy-Core) → [Dragon Crystal Enchanting Table](Block-Dragon-Crystal-Enchanting-Table) (level 0)

## Custom Fuels

Add fuels through the item tag `the_last_sword:dragon_crystal_enchanting_table_fuel`. Items from this tag are accepted by both the fuel slot and automated insertion.

### Create the Data Pack

Inside the world's `datapacks/` directory, create this structure:

```text
the_last_sword_custom_fuels/
├── pack.mcmeta
└── data/
    └── the_last_sword/
        └── tags/
            └── items/
                └── dragon_crystal_enchanting_table_fuel.json
```

For Minecraft 1.20.1, use this `pack.mcmeta`:

```json
{
  "pack": {
    "pack_format": 15,
    "description": "The Last Sword custom fuels"
  }
}
```

### Add Fuel Items

Save this content in `data/the_last_sword/tags/items/dragon_crystal_enchanting_table_fuel.json`:

```json
{
  "replace": false,
  "values": [
    "minecraft:coal",
    "minecraft:charcoal"
  ]
}
```

This adds Coal and Charcoal while preserving the existing fuels. Use `"replace": true` to replace the fuel list supplied by lower-priority data packs, including the mod's defaults. Include Dragon Crystal explicitly if you want to keep it in a replacement list.

The tag selects accepted items. Generation time and speed come from the shared configuration above; the tag has no per-item energy value.

Run `/reload`, then `/datapack list enabled` to confirm that the pack is enabled. On a multiplayer server, install it in the server world's `datapacks/` directory. Coal and Charcoal should now fit in the red fuel slot and generate power.

---

[Home](Home) · [Blocks](Blocks)
