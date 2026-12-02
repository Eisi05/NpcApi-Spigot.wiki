NpcAPI supports:

- Computing a `Path` via A* or Theta* (`PathfindingUtils`)
- Moving an NPC along that `Path` (`NPC#walkTo(...)`)
- Entity-specific navigation capabilities (`NavCapabilities`)

## Compute a path

### Basic Usage

```java
import de.eisi05.npc.api.pathfinding.Path;
import de.eisi05.npc.api.pathfinding.util.PathfindingUtils;

List<Location> waypoints = List.of(start, mid, end);

Path path = PathfindingUtils.findPath(
        waypoints,
        50_000,     // maxIterations
        true,       // allowDiagonalMovement
        null        // progressListener (progress in percent)
);
```

### Async Pathfinding

```java
PathfindingUtils.findPathAsync(waypoints, 50_000, true, (progress) -> {
  // progress updates (0.0 to 1.0)
}).thenAccept(path -> {
  // use the path
});
```

### Advanced Usage with Builder API

For complex configurations, use the Builder API:

```java
import de.eisi05.npc.api.pathfinding.algorithm.AbstractPathfinder;
import de.eisi05.npc.api.pathfinding.movement.NavCapabilities;

// With custom pathfinder factory and entity capabilities
Path path = PathfindingUtils.findPath(
    PathfindingUtils.builder(waypoints)
        .factory(pathfinderFactory)
        .maxIterations(50_000)
        .allowDiagonalMovement(true)
        .entityHeight(1.8)
        .entityWidth(0.6)
        .capabilities(NavCapabilities.of(EntityType.PLAYER))
        .progressListener((progress, iterations) -> {
            // progress updates with iteration count
        })
);

// With abortable search
Path path = PathfindingUtils.findPath(
    PathfindingUtils.builder(waypoints)
        .maxIterations(50_000)
        .allowDiagonalMovement(true)
        .cancelled(() -> shouldCancel)  // BooleanSupplier - polled during search
);

// Async with builder
PathfindingUtils.findPathAsync(
    PathfindingUtils.builder(waypoints)
        .maxIterations(50_000)
        .allowDiagonalMovement(true)
        .capabilities(NavCapabilities.of(EntityType.PLAYER))
        .progressListener((progress, iterations) -> {
            // progress updates
        })
).thenAccept(path -> {
    // use the path
});

// Or use builder's buildAsync() directly
PathfindingUtils.builder(waypoints)
    .maxIterations(50_000)
    .allowDiagonalMovement(true)
    .buildAsync()
    .thenAccept(path -> {
        // use the path
    });
```

### Error Handling

```java
try {
    Path path = PathfindingUtils.findPath(waypoints, 50_000, true, null);
} catch (PathfindingUtils.PathfindingException e) {
    PathingResult reason = e.getReason();
    int iterations = e.getIterations();

    switch (reason) {
        case NO_PATH -> Bukkit.broadcastMessage("No route exists");
        case ITERATIONS_EXCEEDED -> Bukkit.broadcastMessage("Path too complex: " + iterations + " iterations");
        case INVALID_START -> Bukkit.broadcastMessage("Start location invalid");
        case INVALID_END -> Bukkit.broadcastMessage("End location invalid");
        case DIFFERENT_WORLDS -> Bukkit.broadcastMessage("Waypoints in different worlds");
        case CANCELLED -> Bukkit.broadcastMessage("Search was cancelled");
    }
}
```

### Resuming a search that hit the iteration limit

When a search stops with `ITERATIONS_EXCEEDED`, the exception carries a `PathSnapshot` with the full paused state (explored nodes, open heap, goal, waypoints and parameters). Store it and continue later instead of restarting - all explored nodes are kept, nothing is recalculated:

```java
import de.eisi05.npc.api.pathfinding.PathSnapshot;
import de.eisi05.npc.api.pathfinding.PathingResult;
import de.eisi05.npc.api.pathfinding.util.PathfindingUtils;

PathSnapshot stored = null;

try {
    Path path = PathfindingUtils.findPath(waypoints, 50_000, true, null);
} catch (PathfindingUtils.PathfindingException e) {
    if (e.getReason() == PathingResult.ITERATIONS_EXCEEDED && e.getSnapshot() != null) {
        stored = e.getSnapshot(); // keep it, continue whenever you want
    }
}

// later - synchronously:
Path path = PathfindingUtils.continuePath(stored, 50_000, null);

// or asynchronously (cancellable like findPathAsync):
PathfindingUtils.continuePathAsync(stored, 50_000, null)
    .thenAccept(path -> { /* use the path */ });
```

- `additionalIterations` is the extra budget for the paused segment; remaining waypoint segments use the snapshot's stored parameters.
- If the continuation exceeds the limit again, the new exception carries an updated `PathSnapshot` - chain `continuePath` calls until it succeeds or fails for another reason.
- The snapshot also works with the lower-level API: `AbstractPathfinder#getLastSnapshot()` / `#continueSearch(...)` resume a single segment search directly.


## Walk the NPC

```java
import de.eisi05.npc.api.enums.WalkingResult;

npc.walkTo(
  path,
  0.3,     // walkSpeed (clamped 0.1 .. 1)
  true,    // changeRealLocation
  (WalkingResult result) -> {
    // SUCCESS or CANCELLED
  }
  // optionally: viewers...
);
```

Notes:

- Calling `walkTo(...)` cancels any current walking task.
- Walking is tracked per viewer. Use `npc.isWalking(viewer)`.
- Stop walking via `npc.cancelWalking(viewer)`.

## Navigation Capabilities

`NavCapabilities` defines what an entity can physically do while moving (climb ladders, swim, jump height, doors, etc.). The system includes built-in capabilities for all vanilla entity types.

### Get Capabilities

```java
import de.eisi05.npc.api.pathfinding.movement.NavCapabilities;
import org.bukkit.entity.EntityType;

// Get capabilities for an entity type
NavCapabilities caps = NavCapabilities.of(EntityType.PLAYER);
NavCapabilities cowCaps = NavCapabilities.of(EntityType.COW);

// Unknown types return DEFAULT (permissive)
NavCapabilities unknown = NavCapabilities.of(null); // = DEFAULT
```

### Check Capabilities

```java
NavCapabilities caps = NavCapabilities.of(EntityType.SPIDER);

boolean canClimb = caps.canClimb();           // Can use ladders/vines
boolean canClimbWalls = caps.canClimbWalls(); // Can climb any wall (spider)
boolean canSwim = caps.canSwim();             // Can swim in water
boolean canGapJump = caps.canGapJump();       // Can jump over gaps
boolean canOpenDoors = caps.canOpenDoors();   // Can open doors
boolean avoidWater = caps.avoidWater();       // Avoids water (enderman)
double maxJumpHeight = caps.maxJumpHeight();  // Jump apex in blocks
double maxFallDistance = caps.maxFallDistance(); // Max safe drop
MovementMode mode = caps.movement();           // GROUND, AQUATIC, or FLYING
```

### Register Custom Capabilities

```java
// Override capabilities for an entity type
NavCapabilities custom = NavCapabilities.DEFAULT
    .maxJumpHeight(3.0)           // Super jumper
    .canClimbWalls(true)          // Wall climber
    .movement(MovementMode.FLYING); // Flyer

NavCapabilities.register(EntityType.VILLAGER, custom);

// Register by string name (for version-specific entities)
NavCapabilities.register("HAPPY_GHAST", custom);

// Remove registration (reverts to DEFAULT)
NavCapabilities.unregister(EntityType.VILLAGER);

// Reset all to built-in defaults
NavCapabilities.resetToDefaults();
```

### Create Modified Capabilities

```java
// Start from existing capabilities and modify
NavCapabilities base = NavCapabilities.of(EntityType.PLAYER);

NavCapabilities modified = base
    .maxJumpHeight(2.5)           // Higher jump
    .canClimbWalls(true)          // Add wall climbing
    .swimSpeedFactor(1.5)         // Faster swimming
    .flySpeedFactor(2.0);         // Faster flying
```

### Built-in Entity Behavior

The system includes pre-configured capabilities for vanilla entities:

- **Humanoids** (zombies, skeletons, villagers): Can climb, swim with pose, open doors
- **Players**: Can crouch to fit through low gaps
- **Livestock** (cows, pigs, sheep): No ladders, no doors
- **Horses/Goats**: Strong jumpers (2.0 blocks)
- **Golems**: Cannot swim, cannot open doors
- **Snow Golems/Endermen**: Avoid water
- **Spiders**: Can climb any wall
- **Aquatic** (fish, dolphins, guardians): Swimming only, no ladders/jumps/doors
- **Semi-aquatic** (axolotl, turtle): Walk but swim well
- **Fliers** (bats, bees, parrots, ghasts): Free 3D movement, no ground movement

## Movement Recording & Replay

NpcAPI provides a system to record player movements and replay them on NPCs with precise timing.

### Record Movements

```java
import de.eisi05.npc.api.movement.MovementRecorder;
import de.eisi05.npc.api.movement.MovementRecording;

// Start recording a player's movements
long sessionId = MovementRecorder.startRecording(player, 1); // 1 tick = 50ms interval

// ... player moves around ...

// Stop recording and get the data
MovementRecording recording = MovementRecorder.stopRecording(player);
```

### Save & Load Recordings

```java
import java.io.File;

File file = new File("plugins/NpcApi/recordings/my_recording.dat");

// Save recording to file
recording.saveToFile(file);

// Load recording from file
MovementRecording loaded = MovementRecording.loadFromFile(file);
```

### Replay Movements on NPC

```java
import de.eisi05.npc.api.movement.MovementReplayer;
import de.eisi05.npc.api.objects.NPC;

long replayId = MovementReplayer.startReplay(
    npc -> npc, // NPC supplier (can customize NPC before replay)
    recording,
    1.0,       // speedMultiplier (1.0 = normal speed, 2.0 = 2x speed)
    true,      // changeRealLocation
    result -> {
        // ReplayResult.COMPLETED, CANCELLED, or ERROR
    },
    viewer1, viewer2 // viewers who will see the replay
);
```

### Stop Replay

```java
// Stop by NPC
MovementReplayer.stopReplay(npc);

// Stop by session ID
MovementReplayer.stopReplay(replayId);

// Check if replaying
boolean isReplaying = MovementReplayer.isReplaying(npc);
```

### Recording Session Info

```java
MovementRecorder.RecordingSession session = MovementRecorder.getActiveSession(player);

if (session != null) {
    long sessionId = session.getSessionId();
    int intervalTicks = session.getIntervalTicks();
    long startTime = session.getStartTime();
    long duration = session.getDuration();
    int movementCount = session.getMovementCount();
    List<MovementData> movements = session.getMovements();
}
```

### Movement Recording Info

```java
long duration = recording.getDuration();
int movementCount = recording.getMovementCount();
MovementData first = recording.getFirstMovement();
MovementData last = recording.getLastMovement();
UUID playerUUID = recording.playerUUID();
```

### Movement Data

```java
MovementData data = recording.movements().get(0);

Location location = data.toLocation(world);
long timestamp = data.getTimestamp();
double x = data.getX();
double y = data.getY();
double z = data.getZ();
float yaw = data.getYaw();
float pitch = data.getPitch();
UUID worldUUID = data.getWorldUUID();

// Time difference between movements
long diff = data.getTimeDifference(otherMovement);
```

Notes:

- Recording uses scheduler-based approach for precise timing (better than PlayerMoveEvent)
- Minimum recording interval is 1 tick (50ms)
- Replay speed multiplier minimum is 0.1x
- NPC is automatically created and deleted after replay completes (unless custom data "movement-replayer" is set to something other than "delete")
- Movements over 10 blocks are teleported, shorter movements use smooth transitions
- Recording and replay are thread-safe
