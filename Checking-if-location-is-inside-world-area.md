```java
if(areaFactory.isAnyWorldAreaAt(player.getLocation())){
    player.sendMessage("There is no world area.");
    return;
}

player.sendMessage("You are inside a world area.");
```

```java
WorldArea worldArea = areaFactory.fromLocation(player.getLocation());
if (worldArea == null) {
    player.sendMessage("There is no world area.");
    return;
}

player.sendMessage("You are in the '" + worldArea.getName() + "' world area.");
```