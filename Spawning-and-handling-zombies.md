**Before you start, make sure you have setup the dependency and the [JavaDocs correctly](https://github.com/EricLangezaal/ZombieApocalypse/wiki/Getting-started#loading-the-javadoc).** This page explains how to control the flow of zombies and how to spawn them yourself.

## Spawning a custom zombie
Make sure you have read [Interacting with the API](https://github.com/EricLangezaal/ZombieApocalypse/wiki/Using-the-Apocalypse-API#interacting-with-the-api). If you have a location and a [zombie type](https://github.com/EricLangezaal/ZombieApocalypse/blob/master/src/main/java/com/ericdebouwer/zombieapocalypse/zombie/ZombieType.java), you can spawn a zombie! This method will return the newly spawned zombie, allowing you to change it like you would normally if you want.

Spawn a boomer zombie and call it `creeper`.
```Java
Location loc = ...
Zombie boomer = apocalypseAPI.spawnZombie(loc, ZombieType.BOOMER);
boomer.setCustomName("creeper");
boomer.setCustomNameVisible(true);
```

It is also possible to spawn a zombie with its type chosen randomly from those enabled in the configuration:
```Java
Location loc = ...
Zombie random = apocalypseAPI.spawnZombie(loc);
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

## Next -> [Custom events](https://github.com/EricLangezaal/ZombieApocalypse/wiki/Custom-events/)