
```java
@EventHandler
public void onJoin(PlayerJoinAreaEvent event) {
    Player player = event.getPlayer();
    WorldArea area = event.getWorldArea();

    String message = ChatColor.translateAlternateColorCodes(
        '&', "&aYou joined to &e" + area.getName()
    );
    player.sendTitle("World Areas", message, 1, 20, 1);
}

@EventHandler
public void onLeave(PlayerLeaveAreaEvent event) {
    Player player = event.getPlayer();
    WorldArea area = event.getWorldArea();

    String message = ChatColor.translateAlternateColorCodes(
        '&', "&cYou left to &e" + area.getName()
    );
    player.sendTitle("World Areas", message, 1, 20, 1);
}
```

## Demonstration of results:
<img src="https://github.com/xXNurioXx/GrechWorldAreas/blob/master/documentation/images/area-movement-event.gif" alt="Player joining and leaving from a world area" width="100%"/>