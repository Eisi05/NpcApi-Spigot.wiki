# Migrating NPCs

NpcPlugin can import NPCs from other NPC plugins instead of rebuilding them by hand. The migration reads NPCs through the source plugin's API and creates normal NpcPlugin NPCs that you can edit afterwards.

> **Beta:** Migration is still in beta. Most common NPC data is converted, but plugin-specific features may not exist in NpcPlugin. Always check the migration report and test the result in game.
>
> If a feature you need is not migrated, please [open an issue](https://github.com/Eisi05/NpcApi-Spigot/issues/new?assignees=&labels=enhancement&template=feature_request.md&title=) or reach out via Discord @eisi05.

## Supported sources

- `Citizens`
- `Denizen`
- `FancyNpcs`
- `ZNPCsPlus`
- `all` (every supported source that is installed and enabled)

The source plugin must be installed and enabled. You can keep it installed after the migration; NpcPlugin reads NPCs through the source plugin's API and does not modify the old plugin's files directly. `--delete-source` asks the old plugin to remove each successfully migrated NPC.

Run migration commands in game as a player with `npc.admin` or operator permissions; `/npc migrate` is not available from the console.

## Commands

- `/npc migrate` - shows the supported sources, usage, and options.
- `/npc migrate <source|all> [options]` - starts the migration.
- `/npc migrate report [filter] [page]` - shows the last migration report again.

Report filters:

- `all`
- `problems` (failed + skipped)
- `failed`
- `skipped`
- `migrated`
- `notes` (NPCs with conversion notes)

## Options

- `--dry-run` / `-d` - only show what would be migrated. Nothing is created and nothing is removed.
- `--delete-source` - remove each successfully migrated NPC from the old plugin. This cannot be undone.
- `--force` / `-f` - migrate NPCs again even if they were already migrated. Use carefully, this can create duplicates.
- `--look-distance=<blocks>` - fallback look-at-player distance for sources that have "look at player" without a range. Valid values are `1` to `128` blocks; the default is `8`.

## Recommended workflow

1. **Back up your server.** At minimum, back up the old NPC plugin's data folder and `plugins/NpcPlugin`.
2. **Keep the old plugin installed and enabled.** Migration reads NPCs through the source plugin, so it must be able to load them.
3. **Make sure the worlds are loaded.** NPCs in worlds that are not loaded are skipped.
4. **Run a dry run first:**

   ```
   /npc migrate all --dry-run
   ```

   Or migrate only one source:

   ```
   /npc migrate Citizens --dry-run
   ```

5. **Review the report.** Use the report buttons or `/npc migrate report problems` to inspect skipped, failed, and noted NPCs.
6. **Run the real migration:**

   ```
   /npc migrate all
   ```

7. **Test the migrated NPCs in game.** Check names, skins, equipment, click actions, goals, paths, and visibility.
8. **Only then consider `--delete-source`.** For example:

   ```
   /npc migrate all --delete-source
   ```

   The command asks for confirmation before deleting anything. If you are unsure, run the same command with `--dry-run` first.

## What is migrated

Depending on the source plugin, migration can include:

- Name / display name / hologram text
- World and location
- Entity type
- Skin
- Equipment
- Glow color
- Tab-list visibility
- Collision
- Scale
- Pose
- Visibility
- Look-at-player distance
- Tags and custom data where the source provides them
- Click actions such as commands, messages, server switches, and waits
- Supported goals such as walking paths, wandering, and following entities

The exact result depends on what the old plugin exposes through its API.

## Limitations

Migration is not always one-to-one. The report lists notes for data that could not be converted or was changed.

Common examples:

- **Denizen scripts are not converted.** Denizen NPCs are Citizens NPCs with Denizen assignments. The assignment names are kept as tags like `denizen:assignment:<name>` so you can rebuild the scripts by hand.
- **Unsupported traits/properties are skipped.** For example, unsupported Citizens traits, FancyNpcs attributes/actions, or ZNPCsPlus properties are listed in the report notes.
- **Command limits are not supported.** Cooldowns, costs, and maximum-use limits from the old plugin are not migrated.
- **Interaction cooldowns are not supported.**
- **Some actions cannot be converted.** For example, ZNPCsPlus player-chat actions only migrate if they are commands.
- **Skins may fall back to the default skin** if the old skin cannot be resolved.
- **Waypoint paths may fail** if no valid path can be calculated between the points.
- **Already migrated NPCs are skipped** on later runs unless you use `--force`.

## After migration

- Migrated NPCs are normal NpcPlugin NPCs and are editable.
- If you did **not** use `--delete-source`, the old NPCs still exist in the old plugin. Remove or disable the old plugin only after you are sure the migrated NPCs work.
- Keep your backup until you have tested the server thoroughly.
