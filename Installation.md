## Bukkit/Spigot
Installation on Bukkit/Spigot/Paper is as simple as it can be. Just put the plugin into `plugins` folder and restart the server. Dynamic (re)loads at runtime such as `/plugman load VelocityVanish` to load the plugin are supported.   
**Warning:** Dynamic (re)loads at runtime may break plugin functionality when `velocity_support` is enabled
    
**Additional information:**
* You can change fake join/leave messages from the language file.
* Plugin doesn't need Velocity to work, it can work on a spigot server independently like any other plugin

## Proxy installation
1. Put the plugin into the `plugins` folder of your both Velocity and backend servers and restart them.
2. Set `velocity_support` in `settings.yml` to `true` on backend servers.
4. That's it! 🎉