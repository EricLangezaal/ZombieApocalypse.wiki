**Before you start, make sure you have setup the dependency and the [JavaDocs correctly](https://github.com/EricLangezaal/ZombieApocalypse/wiki/Getting-started#loading-the-javadoc).** This page covers every aspect of how use the API to manage apocalypses.

## Interacting with the API
All of this functionality is under the `ApocalypseAPI` class, use it to get an instance of this API.
```Java
ApocalypseAPI apocalypseAPI = ApocalypseAPI.getInstance();
```

## Starting the apocalypse
To start an apocalypse, all you need is the name of the world. This world does **not have to be loaded**, as long as there exists a world folder with that name it will work. All methods return a boolean value indicating whether or not the apocalypse was started successfully. Starting the apocalypse could fail if the world folder does not exist, or there is already an apocalypse ongoing (see below).

Starting the apocalypse **indefinitely** in a world called `myWorld`.
```Java
boolean started = apocalypseAPI.startApocalypse("myWorld");
```

It is also possible to make an apocalypse only last for a certain duration. You can specify the duration **in minutes** the apocalypse will take. When doing so, you can optionally specify the [mob cap](https://minecraft.gamepedia.com/Spawn#Spawn_cycle) of the apocalypse. My plugin replaces all vanilla monsters that spawn, so the vanilla mobcap also influences the amount of apocalypse zombies that will spawn. By default this mobcap is 70, but you can change it as you wish. It is also possible to choose whether or not my plugin will announce the start of the apocalypse to affected players.

Starting the apocalypse "silently" for an hour, with twice as much zombies as normal.
```Java
boolean started = apocalypseAPI.startApocalypse("myWorld", 60, 140, false);
```
## Ending the apocalypse
Ending the apocalypse is analogous to starting it. You only need the name of the world, which does **not have to be loaded**. This will return `true` if the apocalypse did end and `false` if there was no apocalypse for a world with that name. Again it is possible to disable the message announcing the end of the apocalypse, which it will do by default.

Ending the apocalypse in the world named `myWorld` with a player announcement.
```Java
boolean ended = apocalypseAPI.endApocalypse("myWorld");
```

## Interacting with an apocalypse
### Checking for an apocalypse
Before we can interact with the apocalypse in a world, it is a good idea to check if there is an apocalypse in that world.
```Java
boolean isApocalyptic = apocalypseAPI.isApocalypse("myWorld");
```

### Getting information about an apocalypse
It is possible to obtain information from an ongoing apocalypse. This can be used to get the current mob cap, end time or to modify the BossBar! This functionality is wrapped into the custom `Apocalypse` class. 

Getting the duration of the apocalypse in a certain world.
```Java
Apocalypse apocalypse = apocalypseAPI.getApocalypse("myWorld");
if (apocalypse == null) return; // if there is no apocalypse in that world

long endEpochSecond = apocalypse.getEndEpochSecond();
Bukkit.getLogger().info("Apocalypse will go on for " + endEpochSecond - java.time.Instant.now().getEpochSecond() + " seconds");
```

Or change the title of the BossBar.
```Java
Apocalypse apocalypse = apocalypseAPI.getApocalypse("myWorld");
if (apocalypse == null) return; // if there is no apocalypse in that world

apocalypse.getBossBar().setTitle("Hello World");
```

### Changing the mob cap
This too can be done for a world which is not loaded, in which case my plugin will modify the mob cap as soon as the world loads. 
Set the mob cap (maximum amount of zombie spawns per chunk) to 100 for world `myWorld`.
```Java
apocalypseAPI.setMobCap("myWorld", 100);
```

## Next -> [Spawning zombies and Custom Events](https://github.com/EricLangezaal/ZombieApocalypse/wiki/Zombies-and-Events)
