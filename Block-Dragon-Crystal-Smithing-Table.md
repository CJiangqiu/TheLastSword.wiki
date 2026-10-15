# Dragon Crystal Smithing Table

<p align="center"><img src="the_last_sword__dragon_crystal_smithing_table.png" alt="Dragon Crystal Smithing Table" width="96" height="96"></p>

## Use

Right-click to open the table. Place the template, base item, and addition into the three input slots from left to right, then take the result. Each operation consumes one item from each input slot.

The table upgrades Dragon Crystal equipment and crafts the [Dragon Crystal Enchanting Table](Block-Dragon-Crystal-Enchanting-Table). Match the base item's level to the recipe; some recipes also require a specific template level. Upgrades preserve the base item's enchantments, armor trim, and custom name. No fuel or experience is required.

See the individual [item pages](Items) for upgrade ingredients and level requirements. With JEI installed, recipes can also be viewed in game.

With ProjectE installed, five further recipes create the [Staff of Universal Transmutation](Item-Staff-of-Universal-Transmutation) and the four Primal Source armor pieces listed in [Items](Items). ProjectE calculates EMC for active Dragon Crystal Smithing recipes using their required item levels, including enabled config overrides.

## Lore

> This is the object of a mortal blacksmith's dreams and desires.

## Obtaining

<p><img src="recipes/dragon_crystal_smithing_table_recipe.png" alt="4 × Dragon Crystal, 4 × Diamond, 1 × Smithing Table → 1 × Dragon Crystal Smithing Table" width="720"></p>

4 × [Dragon Crystal](Item-Dragon-Crystal), 4 × Diamond, 1 × Smithing Table → 1 × [Dragon Crystal Smithing Table](Block-Dragon-Crystal-Smithing-Table)

## Custom Recipes

Create a JSON file in `config/the_last_sword/dragon_crystal_smithing_recipes/` under the game directory. Subfolders are supported. On a multiplayer server, place these files in the server's config directory; loaded recipes are synchronized to players.

### Add a Recipe

Save this example as `custom_sword_upgrade.json`. It combines a level 0 Dragon Crystal Upgrade Template, a level 0 Dragon Crystal Sword, and a Diamond to produce a level 1 Dragon Crystal Sword.

```json
{
  "type": "the_last_sword:dragon_crystal_smithing",
  "template": {
    "item": "the_last_sword:dragon_crystal_upgrade_template",
    "inputLevel": 0
  },
  "input": {
    "item": "the_last_sword:dragon_crystal_sword",
    "inputLevel": 0
  },
  "addition": {
    "item": "minecraft:diamond"
  },
  "output": {
    "item": "the_last_sword:dragon_crystal_sword",
    "outputLevel": 1
  }
}
```

| Field | Meaning |
| --- | --- |
| `type` | Use `the_last_sword:dragon_crystal_smithing`. |
| `template` | Ingredient for the left slot. Its optional `inputLevel` requires an exact template level; omitting it allows any template level. |
| `input` | Base ingredient for the middle slot. `inputLevel` requires an exact level and defaults to `0`. |
| `addition` | Ingredient for the right slot. |
| `output` | Result item. `outputLevel` sets its level and defaults to `0`. |

Input ingredients accept item IDs or item tags. For example, `"addition": { "tag": "forge:gems/diamond" }` accepts items in that tag. Keep `output.item` as a specific item ID.

### Override or Disable a Recipe

Built-in recipes are stored in `data/the_last_sword/dragon_crystal_smithing_recipes/` inside the mod JAR.

- **Override:** copy the current built-in JSON into the config recipe directory, keep its original filename, and edit its ingredients or levels. Retain `template.inputLevel` in the copied recipe. Old-format copies of built-in recipes may be ignored by the loader.
- **Add:** use a new filename for an additional recipe.
- **Disable:** rename the recipe to end in `.disabled.json`, `.json.disabled`, or `.json.disable`. A matching disabled filename in the config directory also disables its built-in counterpart. For example, `dragon_crystal_smithing_sword_level_1.disabled.json` disables that built-in upgrade.

Run `/reload` or restart the server after saving. If a recipe fails to appear, check the server log, item IDs, and the levels of both input items.

---

[Home](Home) · [Blocks](Blocks)
