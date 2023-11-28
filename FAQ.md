## How can I disable Vanish on join?
Set `velocityvanish.action.vanish.onjoin` permission to `false` on your account or group using a permission manager plugin like LuckPerms (`/lp user <user> permission set velocityvanish.action.vanish.onjoin false`)

## Dependency initialization doesn't work on Purpur 1.19.4
The plugin is not compatible with Purpur 1.19.4 due to the absence of the latest Paper plugin system. To resolve this issue, you can follow these steps:
1. Open the plugin JAR file using a ZIP archive application like WinRAR.
2. Locate and remove the `paper-plugin.yml` file within the JAR.
This should allow the plugin to function correctly on Purpur 1.19.4.

## Plugin Doesn't work on 1.16 and 1.17
This is because the plugin doesn't support legacy MiniMessage versions, and therefore, it cannot be used on these versions. Consider upgrading your server to the latest Paper version.

## Plugin Doesn't Work on Java Versions Older Than 17
The plugin makes use of the latest Paper features and APIs, so you must use the latest version of Java. Otherwise, the plugin will not function correctly.