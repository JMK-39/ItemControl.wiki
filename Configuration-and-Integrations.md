**English** | [简体中文](配置文件与兼容接口)

# Configuration and integrations

Version 26.11.24 requires matching KineticCore 26.11.24 or newer. Settings are grouped under `config/kineticcore/itemcontrol/`.

| File below the instance's `config/` directory | Contents |
| --- | --- |
| `kineticcore/itemcontrol/item_rules.json` | Banned items, merge mappings, and manually added tags |
| `kineticcore/itemcontrol/item_rules_backup.json` | Backup of unreadable item rules, when generated |
| `kineticcore/itemcontrol/item_properties.json` | Per-item properties and dropped-item protection rules |
| `kineticcore/itemcontrol/item_property_templates.json` | Client-local reusable property templates |
| `kineticcore/itemcontrol/protection.toml` | Void salvage, global damage-source immunity, and direct-entity immunity |
| `kineticcore/itemcontrol/cleaner.toml` | Cleanup schedule, lists, protected areas, and trash settings |
| `kineticcore/itemcontrol/creative_tabs.json` | Tab hiding, content removals, and additions |

Legacy flat files migrate before loading. `banitem.json` becomes `item_rules.json`, and `banitem.old.json` becomes `item_rules_backup.json`; the other filenames stay the same inside the new directory. An existing destination is used without replacement, and a conflicting legacy file is preserved. Migration changes file locations, not item-data formats or rule values. Property templates migrate on their first load or save.

Trash records are world saved data named `itemcontrol_trashbin`. Protected areas are also world data. The trash-button visibility and position controls are local client preferences, independent of server cleanup rules.

Most cleaner rule changes are immediately usable. After changing the interval or enabling a previously disabled schedule through configuration, use `/kt reload` or reload the world; reopen trash screens after changing their layout. Item and tab reload handlers reload and synchronize their configuration. JSON recipe/data rewrites run during data loading, so `/kt reload` alone should not be treated as a complete recipe rebuild.

With KubeJS installed, scripts can listen for dropped-item hurt, spawn, and removal events through `itemcontrolEvents`, or use the `ItemProtection` binding. These hooks are optional; ordinary item and drop rules are managed in the in-game editors.
