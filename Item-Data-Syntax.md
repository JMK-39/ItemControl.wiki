**English** | [简体中文](物品数据语法)

# Version-specific item data

Use `id[components]` for NeoForge item rules; Forge uses `id{NBT}`. Component values preserve case, explicit defaults (such as `damage=0`), and removal constraints (such as `!custom_data`). `custom_data` uses NBT subset matching; other specified components compare their values. The NeoForge component editor validates native syntax. Old item-NBT text and the old creative-tab schema are rejected rather than upgraded.

A NeoForge creative-tab addition uses `{"id":"minecraft:diamond_sword","components":"[damage=5,custom_data={CaseKey:1}]","matchComponents":true}`. Forge uses its existing `nbt` / `matchNbt` fields. Do not reuse the Forge item-data configuration unchanged on NeoForge. World trash and protected-area persistence still use their native saved-data format.
