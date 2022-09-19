# Custom events
Currently this plugin has five events. 
* [ZombieApocalypseReloadEvent](#ZombieApocalypseReloadEvent) - called when the configuration of this plugin is reloaded.
* [ZombiePreSpawnEvent](#ZombiePreSpawnEvent) - called before a zombie is spawned through **the apocalypse**, allowing you to cancel it.
* [ZombieSpawnedEvent](#ZombieSpawnedEvent) - called after a zombie has spawned, allowing you to modify this zombie.
* [ApocalypseStartEvent](#ApocalypseStartEvent) - called when an apocalypse is about to start, allowing you to cancel this.
* [ApocalypseEndEvent](#ApocalypseEndEvent) - called when an apocalypse is about to end, allowing you to cancel this.

### ZombieApocalypseReloadEvent
This event is only invoked when the plugin's configuration is reloaded through the `/apocalypse reload` command, **not** when the server itself reloads. It cannot be cancelled and contains information about whether the main configuration file was successfully loaded.

```Java
@EventHandler
public void onReload(ZombieApocalypseReloadEvent event){
    if (!event.isSuccessful()) return;
    // (re)load your own data
}
```

## Zombie events
### ZombiePreSpawnEvent
This event only contains information about the type of zombie and the location, as the zombie itself hasn't yet been created nor loaded. This event is only called for zombies spawned through the ongoing apocalypse replacing a monster with a custom zombie, not for spawn eggs or for those spawned through other means.

Replacing half of the boomers with jumpers and cancelling the other half of them.
```Java
@EventHandler
public void beforeZombieSpawn(ZombiePreSpawnEvent event){
   if (event.getType() != ZombieType.BOOMER) return;
   
   if (ThreadLocaleRandom.current().nextBoolean(){
      event.setType(ZombieType.JUMPER); // my plugin will now spawn a jumper instead.
   } else {
      event.setCancelled(true);
   }
}
```

### ZombieSpawnedEvent
This event is called after the server has already spawned the zombie. It is therefore possible to get this zombie and change its attributes, just like you would normally. As zombies can be spawned in multiple ways, it is possible to also get [the spawn reason](https://github.com/EricLangezaal/ZombieApocalypse/blob/master/src/main/java/com/ericdebouwer/zombieapocalypse/api/ZombieSpawnedEvent.java#L77-L100). 

Make all tank zombies spawned by my plugin have the glowing potion effect.
```Java
@EventHandler
public void beforeZombieSpawn(ZombieSpawnedEvent event){
   // prevent your plugin from changing zombies spawned by other plugins (using the spawn method above)
   if (event.getSpawnReason() == ZombieSpawnedEvent.SpawnReason.API) return; 

   if (event.getType() != ZombieType.TANK) return; 
   PotionEffect glowing = new PotionEffect(PotionEffectType.GLOWING, Integer.MAX_VALUE, 1);
   event.getZombie().addPotionEffect(glowing);
}
```

## Apocalypse Events
### ApocalypseStartEvent
Called when an apocalypse is about to start in a certain world, which **does not have to be loaded** at that time. It is possible to cancel this event, in which case the apocalypse will not start. You can also fetch the [apocalypse object](https://github.com/EricLangezaal/ZombieApocalypse/blob/master/src/main/java/com/ericdebouwer/zombieapocalypse/api/Apocalypse.java) itself for information about the apocalypse which is about to start. Keep in mind that the apocalypse hasn't officially started yet, so no players will have been added to the BossBar and the mob cap cannot be modified for the world yet. For the actual apocalypse to start, please wait until the next tick.

Prevent players from starting the apocalypse during the day and change the mob cap otherwise.
```Java
@EventHandler(ignoreCancelled=true)
public void onApocalypseStart(ApocalypseStartEvent event){
   String worldName = event.getApocalypse().getWorldName();
   World world = Bukkit.getWorld(worldName);
   if (world == null) return; // world is not loaded yet

   if (world.getTime() < 13000) {
      event.setCancelled(true); 
   } else {
      Bukkit.getScheduler().runTask(<plugin>, () -> ApocalypseAPI.getInstance().setMobCap(worldName, 100));
   }
}
```

### ApocalypseEndEvent 
Called when an apocalypse is about to end in a certain world, which **does not have to be loaded** at that time. It is possible to cancel this event, in which case the apocalypse will not end, regardless of duration. Keep in mind that for fixed duration apocalypses, this can mean they are past their end timestamp, meaning their bossbar will not update and my plugin will attempt to cancel them each time it is (re)loaded. You can also fetch the [apocalypse object](https://github.com/EricLangezaal/ZombieApocalypse/blob/master/src/main/java/com/ericdebouwer/zombieapocalypse/api/Apocalypse.java) for information about the apocalypse which is about to end.

Prevent an apocalypse from being terminated prematurely
```Java
@EventHandler
public void onApocalypseEnd(ApocalypseEndEvent event){
   if (event.getApocalypse().getEndEpochSecond() > java.time.Instant.now().getEpochSecond()) {
       event.setCancelled(true);
   }
}
```

