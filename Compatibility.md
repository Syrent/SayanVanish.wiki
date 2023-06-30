# Velocity
## SayanChat
* Prevent players to send private message to vanished players
## ServerListPlus
* Add plugin placeholders like `%velocityvanish_total%` to ServerListPlus. [Click to see all available placeholders](https://github.com/Syrent/VelocityVanish/wiki/Placeholders)
## MiniMOTD
* Add support for just-one-more feature
## EnhancedVelocity
* Hide vanished players from the global list
* Prevent players to use `/find` on vanished players

# Spigot
## Essentials & SunLight
* Plugin will also use EssentialsX vanish API in addition (It causes better compatibility with other plugins)
## PlaceholderAPI
* Access to all placeholders in all plugin messages.
* Add plugin placeholders like `%velocityvanish_online_total%` to PlaceholderAPI. [Click to see all available placeholders](https://github.com/Syrent/VelocityVanish/wiki/Placeholders)
## ProCosmetics
* Unequip player cosmetics when player is vanished
* Equip player cosmetics when player is unvanished
## ProtocolLib
* Change player name type to spectator whenever player vanishes (Applies to tab and player character)
## SayanChat
* Prevent players to send private message to vanished players
* Prevent players from mention vanished players in chat
## SquareMap
* Hide vanished players from map
## DiscordSRV (With configuration)
```yml
  - Trigger: PostUnVanishEvent
    Channel: global
    Embed:
      Color: "#00ff00"
      Author:
        ImageUrl: "https://heads.discordsrv.com/head.png?texture={texture}&uuid=${#event.getPlayer().getUniqueId().toString()}&name=${#event.getPlayer().getName()}&overlay"
        Name: '${#event.getPlayer().getName() + " left the server"}'
  - Trigger: PostVanishEvent
    Channel: global
    Conditions:
      - sendQuitMessage == true
    Embed:
      Color: "#ff0000"
      Author:
        ImageUrl: "https://heads.discordsrv.com/head.png?texture={texture}&uuid=${#event.getPlayer().getUniqueId().toString()}&name=${#event.getPlayer().getName()}&overlay"
        Name: '${#event.getPlayer().getName() + " joined the server"}'
```