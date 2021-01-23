
```java
@EventHandler
public void onSneak(PlayerToggleSneakEvent event) {
    Player player = event.getPlayer();

    for (WorldArea area : areaFactory.getAreas()) {
        area.showBarrierTo(player);
    }
}
```

## Demonstration of results:
<img src="https://github.com/xXNurioXx/GrechWorldAreas/blob/master/documentation/images/area-show-barrier.gif" alt="Player joining and leaving from a world area" width="100%"/>