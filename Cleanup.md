**English** | [简体中文](自动与手动清理)

# Automatic and manual cleanup

The cleaner checks loaded entities across server dimensions. Item drops are the main target; experience orbs and a configured entity-ID list can also be enabled.

- The generated configuration enables automatic cleaning every **600 seconds**. Experience-orb and additional entity cleaning are disabled by default.
- An item whitelist accepts IDs, `@mods`, and `#tags`. Configure it before relying on cleanup around valuable drops.
- Protected areas exclude item drops inside their selected volume. The trash-bin blacklist is also respected when selecting item drops for cleanup.
- The **Delete** key requests manual cleanup. Ordinary players may use it only when the server allows manual cleaning; a hard disable stops both manual and automatic cleanup.
- A countdown precedes cleanup, and large cleanup jobs are processed across ticks.
- The trash bin keeps recoverable item stacks and a limited number of history records; it does not restore experience or other deleted entities.

Trash history is shared server-wide and stored with the world, not separately per player. The generated defaults retain **3 records** with **28 rows** per record. Open the inventory trash button or use a command to retrieve items before their history record expires.
