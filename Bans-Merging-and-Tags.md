**English** | [简体中文](物品封禁合并与标签)

# Item bans, merging, and tags

The item module contains separate visual editors for banned items, merged items, item tags, and protection rules.

Item previews use the shared checkerboard slot background, with complete icons and at least two pixels between slots. Dense grids show fewer rows or columns inside the existing panels. The merge rule list keeps full-size icons, and long names scroll within their own text column.

| Rule input | Meaning | Example |
| --- | --- | --- |
| Item ID | Match one registered item | `minecraft:rotten_flesh` |
| `@modid` | Match a mod namespace | `@examplemod` |
| `#namespace:tag` | Match an item tag | `#forge:ingots/copper` |
| Item ID plus data | Forge: specified NBT; NeoForge: native components | Forge: `minecraft:diamond_sword{Damage:10}`; NeoForge: `minecraft:diamond_sword[damage=10]` |

Forge NBT matching checks the specified data rather than requiring the entire stack tag to be identical. NeoForge component rules check specified component values, with NBT subset matching inside `custom_data`; use the version's NBT or component editor to distinguish item variants. NeoForge rejects and does not convert old item-NBT syntax.

- **Ban items:** select individual items or create mod/tag rules. A group ban must be removed at the group-rule level to release its members.
- **Merge items:** choose a canonical target and add source items that should become that target. This is useful for duplicate materials from several mods.
- Merging participates in stack creation/data updates and item/tag checks; replacement IDs without item-data constraints also participate in JSON data reload processing.
- **Item tags:** add tags manually, or select a target and copy tags from a source item. Duplicate tags are removed automatically.
- The tag editor distinguishes native tags, tags inherited through merging, and manual tags. Only manual tags can be removed there; change the merge rule to remove inherited tags.

Old saves can contain `itemcontrol:void_placeholder`, an internal marker with a barrier icon. On the server, this marker becomes an empty stack when read, is cleared from old chest slots when opened, and is filtered out of generated loot. This cleanup also runs with an empty ban list. Ordinary `minecraft:barrier` items follow the configured item rules.

Example workflow: choose the ingot your pack should keep, add the other ingots as merge sources, save, then inspect recipes and newly obtained stacks. Creative-tab hiding is a separate presentation setting; it does not itself impose an item ban.

The merge page keeps two pixels above and below complete item rows. Empty padding cannot select an item.
