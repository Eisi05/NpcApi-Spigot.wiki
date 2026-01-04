NpcAPI supports static and dynamic skins.

## Static skin from an online player

```java
import de.eisi05.npc.api.objects.NpcOption;
import de.eisi05.npc.api.objects.NpcSkin;
import de.eisi05.npc.api.objects.Skin;

Skin skin = Skin.fromPlayer(player);
if (skin != null) {
  npc.setOption(NpcOption.SKIN, NpcSkin.of(skin));
  npc.reload();
}
```

## Fetch skin from Mojang (by name or UUID)

These calls may return `Optional.empty()` on failure.

```java
Skin.fetchSkin("Notch").ifPresent(skin -> {
  npc.setOption(NpcOption.SKIN, NpcSkin.of(skin));
  npc.reload();
});
```

Async:

```java
Skin.fetchSkinAsync("Notch").thenAccept(opt -> opt.ifPresent(skin -> {
  npc.setOption(NpcOption.SKIN, NpcSkin.of(skin));
  npc.reload();
}));
```

## Use the viewing player’s skin

```java
npc.setOption(NpcOption.USE_PLAYER_SKIN, true);
npc.reload();
```

## Placeholder-based dynamic skins

NpcAPI has placeholder update logic (it checks if the `PlaceholderAPI` plugin is enabled).
If you want per-viewer dynamic skins, you can use a dynamic `NpcSkin`:

```java
npc.setOption(NpcOption.SKIN, NpcSkin.of((viewer, npc, input) -> {
  // return a Skin based on viewer + npc
  Skin computed = null;
  return computed != null ? computed : Skin.fromPlayer(viewer);
}, new Skin(null, null, null)));
```

Note: with the current implementation, if your function returns `null` then the resolved skin is `null` as well.
If you want a fallback, return it explicitly from the function.
