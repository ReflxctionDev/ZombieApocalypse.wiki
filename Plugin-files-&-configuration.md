This page contains information about every file the plugin uses, either for configuring or saving data.

**Page content**
> 1. [Configuration](https://github.com/ReflxctionDev/ZombieApocalypse/wiki/Plugin-files-&-configuration#configuration)
> 2. [Settings](https://github.com/ReflxctionDev/ZombieApocalypse/wiki/Plugin-files-&-configuration#settings)
> 3. [GUIs](https://github.com/ReflxctionDev/ZombieApocalypse/wiki/Plugin-files-&-configuration#guis)
> 4. [Storage](https://github.com/ReflxctionDev/ZombieApocalypse/wiki/Plugin-files-&-configuration#storage)
___
# Configuration
General files for configurations

### config.yml
The main configuration file. Contains general settings for the plugin, which are globalized on everything and not applied per-arena.

### messages.json
The main file which contains (almost) all messages sent by the plugin, either to admins in certain commands/actions or broadcasted to players in arenas.
Messages can be edited through this file, but it's preferred to use the messages in-game editor, which can be opened with: 
```/za messages```

# Settings
These files specialize in a single component in the game

### arena-settings.json
Controls general settings for arenas, such as arena titles, scoreboards, the quit item, potion effects for players, damage immunity, fireworks on rescuing areas, etc.

### spectator-settings.json
Controls general settings for post-death spectating, such as customization for the spectating GUI, titles and action bars on spectating, and potion effects given to spectators

### zombie-settings.json
Controls general settings and attributes for spawned zombies (beside per-arena zombie configuration). Customization includes chances of armor and loot drops, change the movement speed of zombies when attacked, make zombies target entities other than players, give them potion effects, and control vanilla attributes such as daylight burning and damage immunity

# GUIs
Files for controlling how certain GUIs look

### join-gui.json
Controls the appearance of **/za joingui**, and how each arena would display in its certain stage

# Storage
Files dedicated for storing data for customizations that are done through in-game GUI editors

### arenas.json
Stores all data about arenas, including all spawn-points, chest locations, kits and other data

### chests.json
Stores all data for chests, such as their chances, types and a Base64-encoded string of their item content (to ensure consistency)

### /kits/
Stores all data for kits, each kit getting its own file. Each file stores data about the kit such as the key and a Base64-encoded string of the item content of the kit (to ensure consistency)

### /zombie-equipment/
Stores all data for zombies equipment (the items zombies use/hold, and armor they wear), each equipment holder getting its own file, which contains the equipment key, armor content and item content (Base64)