**English** | [简体中文](配置文件与兼容接口)

# Configuration and integrations

| File below the instance's `config/` directory | Contents |
| --- | --- |
| `kineticcore/banitem.json` | Banned items, merge mappings, and manually added tags |
| `kineticcore/item_properties.json` | Per-item properties and dropped-item protection rules |
| `kineticcore/protection.toml` | Void salvage, global damage-source immunity, and direct-entity immunity |
| `kineticcore/cleaner.toml` | Cleanup schedule, lists, protected areas, and trash settings |
| `kineticcore/creative_tabs.json` | Tab hiding, content removals, and additions |

Trash records are world saved data named `itemcontrol_trashbin`. Protected areas are also world data. The trash-button visibility and position controls are local client preferences, independent of server cleanup rules.

Most cleaner rule changes are immediately usable. After changing the interval or enabling a previously disabled schedule through configuration, use `/kt reload` or reload the world; reopen trash screens after changing their layout. Item and tab reload handlers reload and synchronize their configuration. JSON recipe/data rewrites run during data loading, so `/kt reload` alone should not be treated as a complete recipe rebuild.

With KubeJS installed, scripts can listen for dropped-item hurt, spawn, and removal events through `itemcontrolEvents`, or use the `ItemProtection` binding. These hooks are optional; ordinary item and drop rules are managed in the in-game editors.
