**Before you start, make sure you have setup the dependency and the [JavaDocs correctly](https://github.com/EricLangezaal/ZombieApocalypse/wiki/Getting-started#loading-the-javadoc).** This page explains how to control the flow of zombies and how to spawn them yourself.

## Spawning a custom zombie
Make sure you have read [Interacting with the API](https://github.com/EricLangezaal/ZombieApocalypse/wiki/Using-the-Apocalypse-API#interacting-with-the-api). If you have a location and a [zombie type](https://github.com/EricLangezaal/ZombieApocalypse/blob/master/src/main/java/com/ericdebouwer/zombieapocalypse/zombie/ZombieType.java), you can spawn a zombie! This method will return the newly spawned zombie, allowing you to change it like you would normally if you want.

Spawn a boomer zombie and call it `creeper`.
```Java
Location loc = ...
Zombie boomer = ApocalypseAPI.spawnZombie(loc, ZombieType.BOOMER);
boomer.setCustomName("creeper");
boomer.setCustomNameVisible(true);
```

It is also possible to spawn a zombie with its type chosen randomly from those enabled in the configuration:
```Java
Location loc = ...
Zombie random = ApocalypseAPI.spawnZombie(loc);
```

## Finding out the type of a zombie
Using the `ZombieType` class, you can fetch the type of a potentially custom zombie. This will return null if it is not custom.
```Java
ZombieType type = ZombieType.getType(boomer); // where boomer is the zombie we spawned above
```

## Making ZombieApocalypse ignore your entities
By default this plugin will replace all Minecraft monster spawns during an apocalypse. It will ignore all entities spawned with the spawn reason `CUSTOM` (default reason if spawned through a plugin), so in most cases entities you spawn will already be ignored by this plugin. If you want to spawn your monster under another spawn reason however, you can explicitly make ZombieApocalypse ignore it.
```Java
Location loc = ...
loc.getWorld().spawn(loc, Skeleton.class, CreatureSpawnEvent.SpawnReason.DEFAULT, (zombie) -> {
                    zombie.setMetadata("ignoreZombie", new FixedMetadataValue(yourPluginInstance, null));
                });
```



# Custom Events
Currently this plugin has two events. 
* ZombiePreSpawnEvent - called before a zombie is spawned through **the apocalypse**, allowing you to cancel it.
* ZombieSpawnedEvent - called after a zombie has spawned, allowing you to modify this zombie.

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
This event is called after the server has already spawned the zombie. It is therefore possible to get this zombie and change its attributes, just like you would normally. As zombies can be spawned in multiple ways, it is possible to also get [the spawn reason](https://github.com/EricLangezaal/ZombieApocalypse/blob/394c31477f1ae93c9ad135eb41399b50e9e9a8e0/src/main/java/com/ericdebouwer/zombieapocalypse/api/ZombieSpawnedEvent.java#L74-L97). 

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


