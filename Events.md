## NPC interaction

NpcAPI fires `NpcInteractEvent` when a player interacts with an NPC.

- `NpcInteractListener` calls `npc.getClickEvent().call(event)` automatically.
- You can either set a click action on the NPC or listen to the Bukkit event.

### Option A: per-NPC click handler

```java
npc.setClickEvent(event -> {
  event.getPlayer().sendMessage("Clicked: " + event.getNpc().getUUID());
});
```

### Option B: global listener

```java
@EventHandler
public void onNpcInteract(NpcInteractEvent event) {
  // event.getPlayer(), event.getNpc(), event.getAction()
}
```

## Walking events

When walking starts:

- `NpcStartWalkingEvent` (cancellable)
  - you can modify speed and the `changeRealLocation` flag

When walking stops:

- `NpcStopWalkingEvent`
  - provides a `WalkingResult` (`SUCCESS`/`CANCELLED`)
  - you can decide whether the NPC’s real location should be updated
