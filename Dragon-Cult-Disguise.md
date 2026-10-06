# Dragon Cult Disguise

[Home](Home) / [Other](Other)

Wearing Dragon Cult clothing can keep cult members from choosing you as a new target.

## Wearing a Disguise

All four armor slots—head, chest, legs, and feet—must contain items in the `the_last_sword:dragon_cult_disguise` tag. The default tag includes the Cultist, Paladin, and Priest armor sets. Pieces from these sets can be mixed.

The disguise affects proactive player targeting by [Cultists](Entity-Dragon-Cultist), [Paladins](Entity-Dragon-Cult-Paladin), and [Priests](Entity-Dragon-Cult-Priest). Attacking them can still provoke retaliation.

## Custom Disguise Equipment

Create `the_last_sword_custom_disguise` inside the world's `datapacks/` directory. Add a `pack.mcmeta` file:

```json
{
  "pack": {
    "pack_format": 15,
    "description": "The Last Sword custom disguise equipment"
  }
}
```

Create `data/the_last_sword/tags/items/dragon_cult_disguise.json` inside that pack. This example adds Leather Armor:

```json
{
  "replace": false,
  "values": [
    "minecraft:leather_helmet",
    "minecraft:leather_chestplate",
    "minecraft:leather_leggings",
    "minecraft:leather_boots"
  ]
}
```

`replace: false` keeps the existing entries and adds these items. `replace: true` replaces lower-priority tag contents. Item IDs from other mods are also supported.

Run `/reload`, then use `/datapack list enabled` to check that the pack is active. In multiplayer, install it in the server world's `datapacks/` directory.

---

[Home](Home) · [Other](Other)
