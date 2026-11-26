**English** | [简体中文](物品属性与掉落物保护)

# Item properties and dropped-item protection

The **Item and Accessory Properties** is the main visual workspace for changing item behavior. Its category selector filters the left-hand list to relevant items, and the property panel shows the selected item's original values. Unchanged values appear gray; edited values appear green. The Drop Protection category can also target all registered items, item tags, mod namespaces, and item-data variants (NBT on Forge, components on NeoForge).

### Give an iron helmet 10 armor

Select the iron helmet, change its armor from 2 to 10, and save. Its inventory tooltip now shows +10 armor. Equipping it in the recorded modpack raised the player’s total armor from 6 to 16.

![Continuous gameplay showing the iron helmet armor rule, Save, the inventory tooltip, and equipping the helmet](https://raw.githubusercontent.com/wiki/JMK-39/ItemControl/media/bilingual-editors/ItemControl/en.gif)

[Watch with English narration](https://raw.githubusercontent.com/wiki/JMK-39/ItemControl/media/bilingual-editors/ItemControl/en.mp4) · [Download English subtitles](https://raw.githubusercontent.com/wiki/JMK-39/ItemControl/media/bilingual-editors/ItemControl/en.srt)

| Category | Available controls |
| --- | --- |
| Combat | Attack damage and speed, armor, toughness, knockback resistance, and durability |
| Tools | Attack damage and speed, mining speed and level, and durability |
| Food | Nutrition, saturation, eating time, full-hunger eating, and whether eating consumes the item |
| General | Stack size, durability, enchantability, and localized rarity choices |
| Blocks | Hardness and explosion resistance |
| Drop Protection | Fire and explosion immunity, glowing, no gravity, and persistence for dropped items |
| Accessories (Curios) | Conversion, multiple or any slots, removal lock, and add/replace/remove attribute rules |

Attack damage accepts **-1** for effectively unlimited damage; maximum durability accepts **-1** to make the item unbreakable. A non-consumable food still grants its normal effects. Block hardness and explosion resistance are block-wide settings: changing one item changes every placed instance of its block.

Property rules are saved as plain entries in `config/kineticcore/itemcontrol/item_properties.json`. Save applies the rules and refreshes held and equipped attributes, including currently worn accessories. Reset/delete changes apply when saved. On **26.1.2 only**, enchantability requires a game restart; food and eating-time changes apply on save. Input changes remain drafts until you save.

Saving one item preserves unrelated legacy rules, including invalid accessory or food fields retained for later repair. New or changed registered-item rules still require valid fields, numeric bounds and unique canonical item IDs. Repairing or deleting an old invalid row is supported; a rejected edit leaves the saved document and active rules unchanged. Unknown or currently uninstalled item rows remain available for later repair.

In the attribute, effect and slot-rule child editors, **Save** includes the current valid input without a separate Apply click. Invalid input keeps that page open. Then save the parent item editor to persist and apply the complete item rule.

Drop protection controls only dropped item entities. It does not change a block's explosion resistance or an item's normal fire behavior. Existing per-item entries in `protection.toml` are migrated into the property file on startup. The remaining protection settings include void salvage, global damage-source immunity, and direct-entity immunity. Those immunity checks use saved rules immediately, while initial display and physics flags on already spawned drops are not all retroactively reset.

The old separate protection editor has been retired; maintain per-item drop rules in the **Drop Protection** category here.

## Curios accessories

Curios is optional and must match the Minecraft/loader version. Without it, accessory controls are grey and their tooltip explains the requirement. ItemControl uses existing Curios slot types; it does not create extra player slots. Your modpack must expose the desired slots to players through Curios configuration/data.

1. Select an item in the **Accessories** category. **Existing Accessories** fills the search with `#curios:` to filter by existing accessory tags; clear it to show ordinary items again. Existing accessories have their native slots preselected. Turn on **Accessory Overrides** to convert ordinary items or edit an existing accessory. Editing slots or saving visual attribute rules enables the override draft automatically.
2. Click **Select Slots** to expand a multi-selection list. English shows only white slot IDs; other languages add the localized name in gold when available. Selection changes only the border color. Plain text rows alternate in shade and keep 2 px between them. Click several rows without leaving the page; Escape or an outside click collapses the list. Add, remove or replace an existing accessory's slots. Selecting `curio` permits every existing slot type, including slots added later by other mods. Its tooltip explains this any-slot behavior. An empty selection permits none.
3. Set **Allow Unequipping**. Turning it off locks a worn converted accessory; an administrator can turn the rule on again. Original third-party restrictions remain in effect when conversion is disabled.
4. Open **Edit Attribute Rules**, choose an attribute by name and ID, then choose **Add Bonus**, **Replace Original** or **Remove Original**. Original accessory modifiers are displayed for comparison. Add/replace supports value addition, base multiplication and total multiplication. Remove only needs the attribute ID. Save that page, then save the item editor.
5. **Delete Rule** restores that attribute's native accessory behavior. Other attributes and the mod's item callbacks remain intact. Ordinary hand/armor bonuses and accessory bonuses are separate settings.

Advanced JSON uses a `curio` object alongside the ordinary item properties:

```json
{
  "minecraft:stick": {
    "curio": {
      "enabled": true,
      "slots": ["ring", "necklace"],
      "can_unequip": true,
      "attributes": [
        {"attribute": "minecraft:generic.armor", "mode": "replace", "operation": "ADDITION", "amount": 3},
        {"attribute": "minecraft:generic.attack_speed", "mode": "remove"}
      ]
    }
  }
}
```

`mode` defaults to `add`. Use `["curio"]` for any slot. 26.1.2 also recognizes the older prefixed vanilla attribute IDs, or use native IDs such as `minecraft:armor`.

Omitting `slots` retains the accessory's native slot restrictions; an explicit empty array blocks every slot. Omitting `can_unequip` retains its native removal rule. Editing attributes alone preserves both rules.
