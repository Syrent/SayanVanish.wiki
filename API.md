# Event API
## Spigot events
There are 4 available Bukkit events for you to modify or listen to vanish data changes.
Available events:
* PreVanishEvent
  * Event is cancellable
* PostVanishEvent
* PreUnVanishEvent
  * Event is cancellable
* PostUnVanishEvent
## Velocity events
There are 2 available Velocity events for you to listen to vanish data changes.
Available events:
* VelocityVanishEvent
* VelocityUnVanishEvent

# Vanish/Unvanish a player
## Spigot
You can vanish or unvanish a player using VanishManager
```kotlin
VelocityVanishSpigot.instance.vanishManager.vanish(player)
```
All usable methods in VanishManager
```kotlin
VanishManager#vanish(Player)
VanishManager#unVanish(Player)
VanishManager#updateTabState(Player, NativeGameMode)
VanishManager#hidePlayer(Player)
VanishManager#setMeta(Player, Boolean)
VanishManager#addPotionEffects(Player)
VanishManager#removePotionEffects(Player)
VanishManager#denyPush(Player)
VanishManager#allowPush(Player)
```
## Velocity
```kotlin
VelocityVanish.instance.vanishedPlayers
```
Note: VelocityVanish was created with Kotlin language. You can access everything via Java as well.
