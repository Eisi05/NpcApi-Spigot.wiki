# Path System

Paths are shared and stored in:

- `plugins/NpcPlugin/paths.yml`

## Create a path from points

1. Add points at your current location:

   - `/npc path point add`

    Or add at a specific index:

   - `/npc path point add <index>`

2. List points:

   - `/npc path point list [page]`

3. Visualize / toggle visualization of current points:

   - `/npc path visualize points`

4. Create the path:

   - `/npc path create <name>` (opens GUI with base navigation options)
   - `/npc path create <name> default` (creates with default preset)
   - `/npc path create <name> natural` (creates with natural preset)
   - `/npc path create <name> global` (creates with global preset)
   - `/npc path create <name> gui` (opens GUI with base navigation options)

   You can also add specific navigation options after the preset or gui subcommand:

   - `/npc path create <name> default --option value ...`
   - `/npc path create <name> gui --option value ...`

   After creation you can visualize it:

   - `/npc path visualize <name>`

## Record a path by walking

1. Start recording:

- `/npc path record start [snap-to-grid]`

   The optional `snap-to-grid` parameter snaps recorded points to the nearest block center.

2. Walk the route.

3. Stop recording:

- `/npc path record stop`

4. Create the path:

- `/npc path create <name>`

## Edit an existing path

- `/npc path edit <name>`

This loads the saved path’s waypoints into the point list so you can remove/add points and re-create it.

## Rename a path

- `/npc path rename <from> <to>`

This renames a saved path. The command fails if `<from>` does not exist or `<to>` is already used by another path.

## List / delete / test paths

- `/npc path list [page]`
- `/npc path delete <name>`
- `/npc path test <name> [speed]`
