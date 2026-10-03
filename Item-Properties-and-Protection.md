**English** | [简体中文](物品属性与掉落物保护)

# Item properties and dropped-item protection

The **Item Property Editor** is the main visual workspace for changing item behavior. Its category selector filters the left-hand list to relevant items, and the property panel shows the selected item's original values. Unchanged values appear gray; edited values appear green. The Drop Protection category can also target all registered items, item tags, mod namespaces, and item-data variants (NBT on Forge, components on NeoForge).

| Category | Available controls |
| --- | --- |
| Combat | Attack damage and speed, armor, toughness, knockback resistance, and durability |
| Tools | Attack damage and speed, mining speed and level, and durability |
| Food | Nutrition, saturation, eating time, full-hunger eating, and whether eating consumes the item |
| General | Stack size, durability, enchantability, and localized rarity choices |
| Blocks | Hardness and explosion resistance |
| Drop Protection | Fire and explosion immunity, glowing, no gravity, and persistence for dropped items |

Attack damage accepts **-1** for effectively unlimited damage; maximum durability accepts **-1** to make the item unbreakable. A non-consumable food still grants its normal effects. Block hardness and explosion resistance are block-wide settings: changing one item changes every placed instance of its block.

Property rules are saved as plain entries in `config/kineticcore/item_properties.json`. Save changes and fully restart the game to apply them; the current session continues using its active values. Reset clears the pending override and immediately refreshes the editor preview, while the game itself changes after restart.

Drop protection controls only dropped item entities. It does not change a block's explosion resistance or an item's normal fire behavior. Existing per-item entries in `protection.toml` are migrated into the property file on startup. The remaining protection settings include void salvage, global damage-source immunity, and direct-entity immunity. Those immunity checks use saved rules immediately, while initial display and physics flags on already spawned drops are not all retroactively reset.

The old separate protection editor has been retired; maintain per-item drop rules in the **Drop Protection** category here.
