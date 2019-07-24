Official installation guide for DKBansV2.

You are able to install option extensions for other cool features, [See here](Link) for more information about extensions.

If you have installation problems or something is not working, contact our [support.](https://github.com/DevKrieger/DKBans/wiki/Support)


***


### Compatibility
DKBans supports minecraft 1.8 and newer and is compatible with this platforms:
* Bukkit/Spigot server
* BungeeCord networks
* CloudNet multi proxy networks (BungeeCord proxy)

If you need another platform, create a suggestion.

***

### Requirements
DKBans required only Java 8.

If you are using a BungeeCord network you will also need a external remote database.

***

### Spigot (Single server)
1. Download DKBans from our [SpigotMc page](https://www.spigotmc.org/resources/dkbans-bansystem-playermanagement-json-mysql-sqlite-mongodb-spigot-bungeecord.52570/).
1. Put the DKBans JAR-File in your plugin folder.
1. Start your server.
1. Select a database (For single server we recommend SQLite).
1. Configurate your reasons, [see here](https://github.com/DevKrieger/DKBans/wiki/Configure-banreasons).
1. Configure other possible options, [see here](https://github.com/DevKrieger/DKBans/wiki/Configure-banreasons).
1. Install optional extension, [see here](https://github.com/DevKrieger/DKBans/wiki/Configure-banreasons).
1. Start your server.

***

### BungeeCord (Network)
1. Download DKBans from our [SpigotMc page](https://www.spigotmc.org/resources/dkbans-bansystem-playermanagement-json-mysql-sqlite-mongodb-spigot-bungeecord.52570/).
1. Put the DKBans JAR-File in your bungeecord plugin folder (If you are using a cloud, select the right plugin folder).
1. Start your server.
1. Select a Database (On Bungeecord ist only MySQL/MariaDB or MongoDB supported), [see here](https://github.com/DevKrieger/DKBans/wiki/Storage-setup).
1. Configurate your reasons, [see here](https://github.com/DevKrieger/DKBans/wiki/Configure-banreasons).
1. Configure other possible options, [see here](https://github.com/DevKrieger/DKBans/wiki/Configure-banreasons).
1. Install optional extension, [see here](https://github.com/DevKrieger/DKBans/wiki/Configure-banreasons).
1. Restart your server (If you are using a cloud do not forget to copy your configuration data in to your template folder).

#### Spigot server on a bungeecord network (Optinal)
1. Follow the steps from the bungeecord installation and connect the plugin to the same database.
1. Set in the config bungeecord to "true" (If you are using CloudNet V1/V2 the plugin will do this automatically).
1. Start your server, the plugin will automatically connect to the bungeecord server and synchronising your network.


